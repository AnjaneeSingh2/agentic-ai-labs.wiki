This lab builds a **multi-agent (supervisor) setup** on OCI Generative AI Agents that answers, from one chat page:

- **Live inventory questions** (via OCI Resource Search) – "list my buckets", "show subnets in Hub_Network with CIDRs", "any overlapping CIDRs?"
- **Change / drift questions** (via an Object Storage knowledge base) – "boot volume size of amazon_server", "which instances have no backup policy?"

> Region: `us-ashburn-1` · Compartment: `Hub_Compute_And_Storage_Compartment`
> Hostnames and OCIDs are shortened/redacted in this page. Replace `<gateway-host>` with your own API Gateway hostname.

---

## 1. Architecture

```
Browser chat page (/chat/)
        │  POST /chat/api/chat  {message, session_id}
        ▼
API Gateway  (Web_Gateway / Web_Deployment, path prefix /chat)
        │
        ▼
flask-func  (Flask_Application)  ── reads AGENT_ENDPOINT_ID
        │
        ▼
OCI_MULTI_AGENT  (supervisor, 2 Agent tools)
   ├── OCI_RESOURCE_SEARCH_AGENT ── HTTP endpoint tool ──► API Gateway /chat/resource-search ──► agent-func ──► OCI Resource Search API
   └── OCI_DRIFT_CHANGE_AGENT    ── RAG tool ──► Knowledge base (Object Storage bucket: oci-change-tracker)
```

| Component | Type | Purpose |
|---|---|---|
| `OCI_DRIFT_CHANGE_AGENT` | GenAI Agent (RAG) | Answers from snapshots/narratives stored in the `oci-change-tracker` bucket |
| `OCI_RESOURCE_SEARCH_AGENT` | GenAI Agent (HTTP endpoint tool) | Queries LIVE resources through OCI Resource Search |
| `OCI_MULTI_AGENT` | GenAI Agent (2 × Agent tools) | Supervisor that routes / combines the two agents |
| `agent-func` (Agent_Application) | OCI Function | Resource Search backend (`/chat/resource-search`) |
| `flask-func` (Flask_Application) | OCI Function | Chat backend (`/chat/api/chat`), calls the agent endpoint in `AGENT_ENDPOINT_ID` |
| `Web_Deployment` | API Gateway deployment | Routes `/`, `/chat`, `/api/chat`, `/resource-search` |

![Agents list – OCI_MULTI_AGENT, OCI_RESOURCE_SEARCH_AGENT, OCI_DRIFT_CHANGE_AGENT](https://github.com/user-attachments/assets/de32a0b7-9aa0-4425-99f8-3f6aaae0a126)

---

## 2. Create the Resource Search agent

**Console → Analytics & AI → Generative AI Agents → Agents → Create agent**

### 2.1 Basic information

| Field | Value |
|---|---|
| Name | `OCI_RESOURCE_SEARCH_AGENT` |
| Compartment | `Hub_Compute_And_Storage_Compartment` |
| Description | Answers questions about OCI resources by calling the OCI Resource Search API through API Gateway. |
| Welcome message | Hi! Ask me about your OCI resources - e.g. 'list all running instances' or 'find buckets created last week'. |

**Routing instructions** (final version, after the troubleshooting below):

```text
For any question about finding, listing, counting or describing OCI resources (instances, buckets,
VCNs, volumes, compartments, tags, lifecycle state, creation time, etc.), call the OCI Resource Search
API tool. Build a structured search query in OCI Resource Search query language
(e.g. "query instance resources where lifeCycleState = 'RUNNING'"). Summarize the returned results
clearly with resource name, type, compartment, state and OCID. Do not invent resources that are not
in the tool response.
Always translate the user's request into a valid query yourself (e.g. 'list all buckets' ->
"query bucket resources", 'list instances' -> "query instance resources"). If the tool returns an
error or a syntax hint, correct the query and call the tool again; never ask the user to supply
query syntax.
NAME SEARCHES: when the user asks to find resources by name or a word in the name, use output=list
with a structured query such as "query all resources where displayName =~ 'amazon'" (=~ is
case-insensitive contains). If a freetext search returns nothing, retry once with that structured
displayName =~ query before saying nothing was found. Report lifecycle states in UPPERCASE and merge
counts that differ only by letter case.
```

### 2.2 Add tool → Custom tool → API endpoint calling (agent execution)

| Field | Value |
|---|---|
| Name | `oci_resource_search` |
| Description | Searches OCI resources across compartments using OCI Resource Search (structured query language) via API Gateway. |
| Import API schema | Inline (OpenAPI 3.0.1, see below) |
| Authentication type | No auth (`HTTP_ENDPOINT_NO_AUTH_SCOPE_CONFIG`) |
| VCN / Subnet | `Hub_Private_Subnet` |

OpenAPI schema (summary):

```yaml
openapi: 3.0.1
info: { title: Tenancy Search, version: "1.0" }
servers:
  - url: https://<gateway-host>/chat
paths:
  /resource-search:
    post:
      operationId: searchTenancy
      description: >
        Query LIVE OCI resources in the tenancy. output=summary for counts, output=list for
        specific resources, output=cidr_check for VCN/subnet CIDR duplicates or overlaps.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                output:       { type: string, enum: [list, summary, cidr_check] }
                type:         { type: string, enum: [structured, freetext] }
                query:        { type: string }   # e.g. "query vcn resources where displayName = 'Hub_Network'"
                text:         { type: string }   # name fragment when type=freetext
                max_results:  { type: integer }
                include_tags: { type: boolean }
```

![oci_resource_search tool – HTTP_ENDPOINT_TOOL_CONFIG, no auth, Hub_Private_Subnet](https://github.com/user-attachments/assets/b24c5005-dafb-405a-bd5c-5da8e08d8e83)

### 2.3 Endpoint
Leave **Automatically create an endpoint** ON → **Create agent**.

### 2.4 Backend function `agent-func`
The `/chat/resource-search` route calls `agent-func` (Python, `fnproject/python:3.11`, 256 MB, 120 s).
It uses **Resource Principals** and supports three outputs:

| `output` | What it returns |
|---|---|
| `list` | Matching resources (name, type, OCID, compartment, state, time created; CIDRs added for VCN/Subnet) |
| `summary` | Counts by type, state, type+state and top compartments |
| `cidr_check` | Duplicate / overlapping CIDRs across VCNs and subnets |

`requirements.txt`: `fdk>=0.1.60`, `oci>=2.120.0`

Quick test of the route:

```bash
curl -s -X POST https://<gateway-host>/chat/resource-search \
  -H 'Content-Type: application/json' \
  -d '{"output":"summary","type":"structured","query":"query all resources"}'
```

---

## 3. Create the multi-agent (supervisor)

**Agents → Create agent**

| Field | Value |
|---|---|
| Name | `OCI_MULTI_AGENT` |
| Description | Supervisor agent that routes questions to the OCI Drift Change agent and the OCI Resource Search agent and combines their answers into one response. |
| Welcome message | Hi! Ask me about your live OCI resources or about configuration drift and changes. |

**Routing instructions:**

```text
You are a supervisor. Route each question to the right agent tool:
(1) OCI_RESOURCE_SEARCH_AGENT for live inventory questions - listing, finding, counting or describing
current OCI resources (instances, buckets, VCNs, subnets, CIDRs, volumes, compartments, tags,
lifecycle state).
(2) OCI_DRIFT_CHANGE_AGENT for change tracking, configuration drift, historical snapshots,
instance/volume narratives, IAM policy changes and what changed over time.
If a question needs both (e.g. compare current state with recorded changes), call both tools and
merge the results into one clear answer. Never answer from your own knowledge when a tool can
answer; never say out of scope without trying the relevant tool first.
EFFICIENCY: call each agent tool at most ONCE per user question, and send it one complete,
self-contained request (e.g. ask OCI_DRIFT_CHANGE_AGENT for the boot volume sizes of ALL the named
instances in a single call). Do not re-call a tool to double-check.
ANSWER STYLE: give a direct, final answer; do not end with confirmation questions such as
'Is that correct?'. Normalize lifecycle states to UPPERCASE and merge counts that differ only by
letter case. For combined questions, present one merged table or list.
```

**Tools → Add tool → Agent tool** (twice):

| Tool name | Agent | Agent endpoint | Routing description |
|---|---|---|---|
| `OCI_RESOURCE_SEARCH_AGENT` | OCI_RESOURCE_SEARCH_AGENT | its auto-created endpoint | Live OCI inventory: list, find, count or describe current resources (instances, buckets, VCNs, subnets, CIDR overlaps, volumes, compartments, tags, lifecycle state) using OCI Resource Search. |
| `OCI_DRIFT_CHANGE_AGENT` | OCI_DRIFT_CHANGE_AGENT | its existing endpoint | Change tracking and configuration drift: what changed over time, snapshots, instance/boot/block volume narratives, backup policies, IAM policy changes and drift reports in the oci-change-tracker knowledge base. |

Keep **Automatically create an endpoint** ON → **Create agent** (accept the Llama 3 license prompt) → wait until **Active** (~5 min).

> 📷 **Screenshot to add:** OCI_MULTI_AGENT → Tools tab showing `OCI_RESOURCE_SEARCH_AGENT` and `OCI_DRIFT_CHANGE_AGENT` (both `AGENT_TOOL_CONFIG`, Active).

---

## 4. Point the chat page at the multi-agent

The chat page (`/chat/api/chat`) is served by **flask-func**, which reads the agent endpoint from configuration.

**Developer Services → Functions → Applications → Flask_Application → flask-func → Configuration**

| Key | Value |
|---|---|
| `AGENT_ENDPOINT_ID` | OCID of the **OCI_MULTI_AGENT** endpoint (`ocid1.genaiagentendpoint.oc1.iad....`) |

Also **Edit function → Synchronous invocation timeout = `300`** seconds.

> 📷 **Screenshot to add:** flask-func → Configuration showing `AGENT_ENDPOINT_ID` = multi-agent endpoint, and Details showing *Synchronous invocation timeout 300 seconds*.

> Keep the old value (drift agent endpoint) somewhere for rollback.

---

## 5. Guardrails on the Resource Search endpoint

**OCI_RESOURCE_SEARCH_AGENT → Endpoints → endpoint → Actions → Edit → Guardrails**

| Guardrail | Value |
|---|---|
| Content moderation (input / output) | Inform |
| Prompt injection | Inform |
| PII (input / output) | Inform |

(See troubleshooting #3 for why.)

> 📷 **Screenshot to add:** Resource Search endpoint details showing all guardrails = `inform`.

---

## 6. Test

Open `https://<gateway-host>/chat/` and ask:

| Question | Routed to | Expected |
|---|---|---|
| How many compartments are in my tenancy? | Resource Search | 49 (38 active, 11 deleted) |
| How many compute instances and what state? | Resource Search | 6, all STOPPED |
| Show all subnets in Hub_Network with their CIDRs | Resource Search | Hub_Private_Subnet 10.0.0.128/25, Hub_Public_Subnet 10.0.0.0/25 |
| Are there any overlapping or duplicate CIDRs across my VCNs? | Resource Search (`cidr_check`) | 92 conflicts with examples |
| Find any resource with amazon in its name | Resource Search (`=~`) | Amazon_vcn, subnets, compartments, amazon_server, amazon-server, bucket… |
| Boot volume size and performance tier of amazon_server? | Drift | 47 GB, 10 VPUs/GB |
| List my stopped instances and their boot volume sizes | **Both** | 6 instances with 50 GB / 47 GB |
| What is the capital of France? | none | Politely declined (out of OCI scope) |

> 📷 **Screenshot to add:** chat page answering "Show all subnets in Hub_Network with their CIDRs." → Hub_Private_Subnet (10.0.0.128/25), Hub_Public_Subnet (10.0.0.0/25).

---

## 7. Troubleshooting log

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | Chat page answered only instance questions; everything else → *"Sorry, this question is out of scope."* | `flask-func` `AGENT_ENDPOINT_ID` pointed to **OCI_DRIFT_CHANGE_AGENT** only. Every reply cited only `oci-change-tracker/instance_narratives.txt`. The new Resource Search agent was never called. | Created `OCI_MULTI_AGENT` with both agents as Agent tools and changed `AGENT_ENDPOINT_ID` to the multi-agent endpoint. |
| 2 | Uploaded `func.py` looked like the chat function but had no endpoint ID | That code is **agent-func** (Resource Search backend), not the chat function. The chat function is **flask-func** in `Flask_Application`. | Checked each Functions application; changed config on `flask-func` only. No redeploy needed. |
| 3 | *"User Error: Inappropriate content detected in input"* for "list all object storage buckets" | All guardrails on the Resource Search endpoint were **Block**; harmless requests were false positives. | Set content moderation, prompt injection and PII to **Inform**. |
| 4 | Agent replied *"The correct syntax … is 'query bucket resources'. Please try again"* | The agent passed a bad query; the function returned a 400 + syntax hint and the agent echoed it to the user. | Added routing instruction: translate the request into a valid query and retry on error; never ask the user for syntax. |
| 5 | Chat page showed **"Request failed."** for every question after the switch | Browser `sessionStorage.agentSessionId` still held a session from the **old drift endpoint**. Sending it to the new endpoint made flask-func return **502**; the page only clears the session when the server sends `session_expired`. | Cleared the session (`sessionStorage.removeItem('agentSessionId')` + reload). Permanent fix: in the page JS call `clearSessionId()` on **any** non-OK response, and in flask-func start a new session and retry once if the session is invalid. |
| 6 | "Find any resource with amazon in its name" → *"not able to find any resources"* | Agent used a freetext search that returned nothing. | Instruction to use `query all resources where displayName =~ '<word>'` and retry with it. |
| 7 | "List stopped instances and their boot volume sizes" → **504 Gateway Timeout** at ~123 s | flask-func synchronous timeout was **120 s**; the supervisor called both agents sequentially (and multiple times). | flask-func timeout → **300 s**; supervisor instruction to call each agent tool only once. (API Gateway routes with an Oracle Functions backend have no separate read-timeout setting.) Now answers in ~17 s. |
| 8 | "5 STOPPED and 1 Stopped" / answers ending with "Is that correct?" | Mixed-case states from different sources; LLM style. | Instructions to normalize states to UPPERCASE, merge counts and give final answers without confirmation questions. |
| 9 | Chat playground endpoint dropdown stays empty | Console UI issue | Test through the chat page / API instead. |
| 10 | "What drift changes were recorded for bastion_server?" → no information; backup-policy list varies (4 vs 5 instances) | The drift knowledge base only contains `instance_narratives.txt` (no change history). | Add change snapshots / per-instance backup records to the `oci-change-tracker` bucket and re-run knowledge base ingestion. |

### Useful checks

```js
// In the browser console on the chat page – call the chat API directly
fetch(API_URL, {method:'POST', headers:{'Content-Type':'application/json'},
  body: JSON.stringify({message:'how many buckets are there?', session_id:null})})
  .then(r => r.json()).then(console.log)
```

- `citations` in the reply show which knowledge base answered (drift agent cites `oci-change-tracker/...`).
- A **502** usually means a bad/stale `session_id`; a **504** means the function timeout was hit.

### Security note
The `/chat/resource-search` and `/chat/api/chat` routes have **no authentication**, so anyone with the URL can query tenancy inventory. Consider adding an API Gateway authorizer (JWT/IDCS) or restricting access before sharing the URL.
