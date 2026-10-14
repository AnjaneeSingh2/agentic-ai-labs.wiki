# Troubleshooting: Multi-Agent Console not answering (custom domain + API Gateway)

**Date:** 14 Oct 2026  
**URL:** https://ociagent.anjaneesinghpro.website/multi-agent/  
**Symptom:** The domain would not open at first. Once it opened, every question returned *"Sorry, I'm having trouble retrieving …"*.  
**Root cause:** The `oci_resource_search` HTTP endpoint tool on `OCI_RESOURCE_SEARCH_AGENT` called the **public** API Gateway hostname. The tool runs inside `Hub_Private_Subnet` and could not complete that call. A private gateway in the same subnet already exposed the same route.  
**Fix:** Changed the tool's OpenAPI `servers.url` to the **private** API Gateway (`agents-private-gw`).

---

## Architecture (as found)

```
Browser
  └─ https://ociagent.anjaneesinghpro.website  (GoDaddy A record → 129.158.203.203)
       └─ multi-agent-public-gw  (Public API GW, Hub_Network_Compartment)
            └─ multi-agent-deployment  (prefix /multi-agent)
                 ├─ /, /index.html  → Oracle Function (UI)
                 ├─ /chat           → Oracle Function → OCI_MULTI_AGENT
                 ├─ /resource-search → Oracle Function
                 └─ /drift-change    → Oracle Function

OCI_MULTI_AGENT (Hub_Compute_And_Storage_Compartment)
  ├─ tool: OCI_RESOURCE_SEARCH_AGENT (agent-as-tool)
  │     └─ tool: oci_resource_search (HTTP_ENDPOINT_TOOL_CONFIG, subnet Hub_Private_Subnet)
  │            └─ agents-private-gw (Private API GW, 10.0.0.245)
  │                 └─ agents-private-deployment (prefix /agents)
  │                      ├─ /resource-search → Oracle Function
  │                      └─ /drift-change    → Oracle Function
  └─ tool: OCI_DRIFT_CHANGE_AGENT (agent-as-tool, RAG tool only)
```

---

## Step 1: Validate DNS

Check public resolution from a browser with Google DNS-over-HTTPS:

- `https://dns.google/resolve?name=ociagent.anjaneesinghpro.website&type=A` → `129.158.203.203` ✅
- `https://dns.google/resolve?name=anjaneesinghpro.website&type=NS` → `ns71/ns72.domaincontrol.com` (GoDaddy) ✅

GoDaddy DNS records (DNS → DNS Records):

| Type | Name | Value | Status |
|---|---|---|---|
| A | ociagent | 129.158.203.203 | ✅ correct |
| A | @ | Parked | not related |
| CNAME | www | anjaneesinghpro.website | ok |
| CNAME | snowtool | itsmtool.anjaneesinghpro.website | ⚠️ dangling: `itsmtool` has no record |
| TXT | _dmarc | DMARC policy | ok |

**Result:** DNS was not the problem.

## Step 2: Identify what owns the IP

In the OCI Console search bar, search for `129.158.203.203`. The result was "publicip for API Gateway", which is **`multi-agent-public-gw`** (Hub_Network_Compartment). The gateway banner also says to add an A record for this IP at the DNS provider, and that was already done.

## Step 3: HTTP vs HTTPS and certificate

- OCI API Gateway listens on **HTTPS (443) only**. Always use `https://`; `http://ociagent…` will not work.
- Opening the domain over HTTPS failed at first with a certificate warning page. The gateway was serving OCI's default `*.apigateway.us-ashburn-1.oci.customer-oci.com` certificate, which does not match the custom domain.
- To fix this, a certificate for `ociagent.anjaneesinghpro.website` was attached to the gateway (gateway updated 14 Oct 2026 14:32 UTC). After that, `https://ociagent.anjaneesinghpro.website/multi-agent/` loaded the Agent Console.

To issue a free certificate (Let's Encrypt, DNS challenge):

```bash
certbot certonly --manual --preferred-challenges dns -d ociagent.anjaneesinghpro.website
# Add TXT record _acme-challenge.ociagent in GoDaddy when certbot asks
```

Then import it in **Identity & Security → Certificates → Import** (cert.pem, chain.pem, privkey.pem) and attach it in **API Gateway → gateway → Edit → Certificate**. Renew every 90 days.

## Step 4: Page loads but the agent doesn't answer

Call the chat API directly from the browser DevTools console on the site:

```js
const r = await fetch('/multi-agent/chat', {method:'POST', headers:{'Content-Type':'application/json'},
  body: JSON.stringify({message:'List all compartments'})});
console.log(r.status, await r.text());
```

The response was `200` with:

> "... The **OCI_RESOURCE_SEARCH_AGENT tool returned an error** ..."

So UI → gateway → function → `OCI_MULTI_AGENT` all worked. The failure was inside the sub-agent's tool.

## Step 5: Test the backend directly

```js
const r = await fetch('/multi-agent/resource-search', {method:'POST', headers:{'Content-Type':'application/json'},
  body: JSON.stringify({query:'query compartment resources'})});
console.log(r.status, await r.text());
```

This returned `200` with 49 compartments, so the function and its IAM permissions work. The problem was the **path from the agent tool to the endpoint**.

Query syntax hint from the function: `query <type> resources [where displayName = 'X'] [sorted by timeCreated desc]`. Use type `all` for everything. Do not filter on `resourceType`.

## Step 6: Inspect the agent tool

Go to **Generative AI Agents → Agents** (compartment `Hub_Compute_And_Storage_Compartment`) → `OCI_RESOURCE_SEARCH_AGENT` → **Tools** → `oci_resource_search`.

- Type: `HTTP_ENDPOINT_TOOL_CONFIG`, Auth: none, **Subnet: Hub_Private_Subnet**
- API schema `servers.url` was:
  `https://lf5u2t5fc7wimakkyzctq63kme.apigateway.us-ashburn-1.oci.customer-oci.com/multi-agent` (the **public** gateway)

## Step 7: Check networking

- `Hub_Private_Subnet` (10.0.0.128/25) → route table `Hub_Private_Route_Table`:
  - `0.0.0.0/0` → NAT Gateway `Hub_NGW`
  - All IAD Services → Service Gateway `Hub_SGW`
- Routing looked fine, but calls to the public gateway from the private subnet still failed. The gateway's execution logs were empty for those calls, and logging on `multi-agent-deployment` is disabled.
- A **private** gateway, `agents-private-gw` (10.0.0.245, inside Hub_Private_Subnet), already exists. Its deployment `agents-private-deployment` (prefix `/agents`) exposes `/resource-search` and `/drift-change`.

## Step 8: Fix

Edit the tool (**Actions → Edit**) and change only the server URL in the API schema:

```yaml
servers:
  - url: https://jbk5vrnkb45u6xqbfzxchczbhm.apigateway.us-ashburn-1.oci.customer-oci.com/agents
```

Click **Update** and wait for the tool status to go from *Updating* back to *Active* (about 1–2 minutes).

> Note: changing the URL to the custom domain (`https://ociagent.anjaneesinghpro.website/multi-agent`) did **not** fix it. The tool must use the private gateway.

## Step 9: Verify

- `/multi-agent/chat` with "List all compartments" returned the compartment list ✅
- In the UI, "List all buckets and whether they are public" returned 9 buckets, all Not Public ✅
- Other agents checked: `OCI_MULTI_AGENT` only has agent-as-tool entries, and `OCI_DRIFT_CHANGE_AGENT`'s only active tool is a RAG tool. No other tools needed changes.

---

## Quick checklist for next time

1. `dns.google/resolve` shows the A record pointing at the gateway IP.
2. Use `https://`, not `http://`. API Gateway serves 443 only.
3. The gateway has a certificate that matches the custom domain.
4. POST `/multi-agent/chat` directly and read the raw `reply` for the failing tool name.
5. POST the backend route (`/resource-search`) directly to confirm the function works.
6. Check the agent tool's `servers.url`. Tools that run in **Hub_Private_Subnet** must call **agents-private-gw** (`…jbk5vrnkb…/agents`).
7. After editing a tool, wait for **Active** before retesting.

## Follow-ups / cleanup

- Enable **Execution** and **Access** logs on `multi-agent-deployment` to make the next diagnosis faster.
- Fix or delete the dangling `snowtool` CNAME in GoDaddy.
- If the custom-domain certificate is from Let's Encrypt, set a reminder to renew and re-import it every 90 days.
