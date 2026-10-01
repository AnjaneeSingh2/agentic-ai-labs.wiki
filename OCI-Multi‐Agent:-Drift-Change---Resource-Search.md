This lab builds a **multi-agent (supervisor) setup** on OCI Generative AI Agents that answers, from one chat page:

- **Live inventory questions** (via OCI Resource Search) – "list my buckets", "show subnets in Hub_Network with CIDRs", "any overlapping CIDRs?"
- **Change / drift questions** (via an Object Storage knowledge base) – "boot volume size of amazon_server", "which instances have no backup policy?"

`Web Page URL` - https://ah6udb34yvlhckbw7uyxsbcxk4.apigateway.us-ashburn-1.oci.customer-oci.com/chat/

> Region: `us-ashburn-1` · Compartment: `Hub_Compute_And_Storage_Compartment`
> Hostnames and OCIDs are shortened/redacted in this page. Replace `<gateway-host>` with your own API Gateway hostname.

---

## 1. Architecture

### Overview diagram

```mermaid
flowchart TB
    U["👤 User<br/>Browser chat page /chat/"]

    subgraph GW["API Gateway · Web_Gateway / Web_Deployment (prefix /chat)"]
        R1["POST /api/chat"]
        R2["POST /resource-search"]
    end

    subgraph FN["OCI Functions"]
        F1["flask-func<br/>(Flask_Application)<br/>config: AGENT_ENDPOINT_ID<br/>timeout 300 s"]
        F2["agent-func<br/>(Agent_Application)<br/>Resource Principals"]
    end

    subgraph GA["OCI Generative AI Agents"]
        M["🧠 OCI_MULTI_AGENT<br/>supervisor"]
        RS["🔎 OCI_RESOURCE_SEARCH_AGENT<br/>HTTP endpoint tool<br/>guardrails: Inform"]
        DR["📄 OCI_DRIFT_CHANGE_AGENT<br/>RAG tool"]
    end

    KB[("Knowledge base<br/>Object Storage bucket<br/>oci-change-tracker")]
    API[["OCI Resource Search API<br/>+ Virtual Network API"]]

    U -->|"message + session_id"| R1
    R1 --> F1
    F1 -->|"chat (endpoint)"| M
    M -->|"Agent tool: live inventory"| RS
    M -->|"Agent tool: drift / history"| DR
    RS -->|"OpenAPI call (private subnet)"| R2
    R2 --> F2
    F2 --> API
    DR --> KB
    M -. "merged answer" .-> F1
    F1 -. "reply + citations + session_id" .-> U
```

### Request flow (example: combined question)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Page as Chat page
    participant GW as API Gateway
    participant Flask as flask-func
    participant Multi as OCI_MULTI_AGENT
    participant RS as RESOURCE_SEARCH_AGENT
    participant Fn as agent-func
    participant Drift as DRIFT_CHANGE_AGENT

    User->>Page: "List stopped instances and their boot volume sizes"
    Page->>GW: POST /chat/api/chat {message, session_id}
    GW->>Flask: invoke
    Flask->>Multi: chat(endpoint = AGENT_ENDPOINT_ID)
    Multi->>RS: which instances are STOPPED?
    RS->>GW: POST /chat/resource-search {query instance resources ...}
    GW->>Fn: invoke
    Fn-->>RS: 6 instances (JSON)
    RS-->>Multi: instance list
    Multi->>Drift: boot volume sizes for these 6 instances
    Drift-->>Multi: sizes from knowledge base
    Multi-->>Flask: merged answer
    Flask-->>Page: {reply, citations, session_id}
    Page-->>User: table of instances + sizes
```

ASCII version:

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

## ✅ Step-by-step: rebuild this from scratch

Use this checklist when you build the same setup again. Sections 2–7 below have the exact field values, instructions and screenshots for each step.

> Placeholders: `<region>` = e.g. `us-ashburn-1` (OCIR key `iad`) · `<comp>` = compartment OCID · `<ns>` = Object Storage namespace · `<subnet>` = subnet OCID · `<gateway-host>` = API Gateway hostname

### Phase 0 – Prerequisites (one time)
1. **Compartment** for the lab (here: `Hub_Compute_And_Storage_Compartment`).
2. **VCN** with:
   - a **public subnet** for the API Gateway (security list ingress **TCP 443** from `0.0.0.0/0`),
   - a **private subnet** for Functions and the agent HTTP tool, with a **NAT gateway** (to reach the public gateway URL) and a **Service gateway** (OCI services).
3. **OCIR repositories** (e.g. `agent_image/agent-func`, `flask_image/flask-func`) and an **Auth token** for your user (Profile → Auth tokens).
4. **Cloud Shell** (has `fn`, `docker` and `oci` preinstalled) – or Fn CLI + Docker locally.
5. Region must support **Generative AI Agents** (us-ashburn-1 works).

### Phase 1 – IAM (dynamic group + policies)
Create a **dynamic group** `fn-dg`:
```text
ALL {resource.type = 'fnfunc', resource.compartment.id = '<comp>'}
```
Typical policy statements (adjust names/compartments to your tenancy and verify against current OCI docs):
```text
Allow any-user to use functions-family in compartment <comp-name> where ALL {request.principal.type = 'ApiGateway'}
Allow dynamic-group fn-dg to read all-resources in tenancy                       # Resource Search sees what the caller can read
Allow dynamic-group fn-dg to read virtual-network-family in tenancy              # VCN/subnet CIDRs + cidr_check
Allow dynamic-group fn-dg to manage genai-agent-family in compartment <comp-name> # flask-func chats with the agent endpoint
Allow any-user to read object-family in compartment <comp-name> where ALL {request.principal.type = 'genaiagent'}  # knowledge base ingestion
```

### Phase 2 – Drift knowledge base + drift agent
1. **Object Storage → Create bucket** `oci-change-tracker` and upload the drift/change data (e.g. `instance_narratives.txt`; add change snapshots, backup-policy records, IAM changes for richer answers).
2. **Generative AI Agents → Knowledge bases → Create** → data store = **Object Storage**, select the bucket → create → open the data source → **Create ingestion job** → wait for *Succeeded*.
3. **Agents → Create agent** `OCI_DRIFT_CHANGE_AGENT` → **Add tool → RAG** → select the knowledge base → keep *Automatically create an endpoint* ON → **Create**.
4. Test in **Launch chat**: *"What is the boot volume size of amazon_server?"*

### Phase 3 – Resource Search function (`agent-func`)
In Cloud Shell:
```bash
fn list context ; fn use context <region>
fn update context oracle.compartment-id <comp>
fn update context registry <region-key>.ocir.io/<ns>/agent_image
docker login -u '<ns>/<username>' <region-key>.ocir.io        # password = Auth token

fn create app Agent_Application --annotation oracle.com/oci/subnetIds='["<private-subnet>"]'
fn init --runtime python agent-func     # then replace func.py / requirements.txt with the lab files
cd agent-func
# func.yaml: memory 256, timeout 120   requirements.txt: fdk>=0.1.60, oci>=2.120.0
fn -v deploy --app Agent_Application
echo '{"output":"summary","query":"query all resources"}' | fn invoke Agent_Application agent-func
```

### Phase 4 – Chat function (`flask-func`)
```bash
fn update context registry <region-key>.ocir.io/<ns>/flask_image
fn create app Flask_Application --annotation oracle.com/oci/subnetIds='["<private-subnet>"]'
cd ../flask-func && fn -v deploy --app Flask_Application
fn update function Flask_Application flask-func --timeout 300
# AGENT_ENDPOINT_ID is set in Phase 7 (after the multi-agent exists)
```
flask-func must: read `AGENT_ENDPOINT_ID` from config, create a session when `session_id` is null, return `{reply, citations, session_id}`, serve the chat HTML on `GET /`, and **start a new session + retry once if the session is invalid** (avoids troubleshooting #5).

### Phase 5 – API Gateway
1. **Developer Services → API Gateway → Create gateway** `Web_Gateway` – type **Public**, the public subnet.
2. **Deployments → Create deployment** `Web_Deployment`, path prefix **`/chat`**, add CORS if the page is hosted elsewhere.
3. Routes (all backend type **Oracle functions**):

| Path | Methods | Function |
|---|---|---|
| `/` | GET | flask-func (serves the chat page) |
| `/api/chat` | POST, OPTIONS | flask-func |
| `/chat` | POST, OPTIONS | flask-func |
| `/resource-search` | POST | agent-func |

4. Test: `curl -s -X POST https://<gateway-host>/chat/resource-search -H 'Content-Type: application/json' -d '{"output":"summary","query":"query all resources"}'` → JSON with `total` and `by_resource_type`.

### Phase 6 – Agents
1. **Create `OCI_RESOURCE_SEARCH_AGENT`** (section 2): basic info + routing instructions → **Custom tool → API endpoint calling** with the OpenAPI schema (server URL `https://<gateway-host>/chat`), auth **None**, VCN/subnet = private subnet → auto endpoint ON → Create.
2. Edit its **endpoint guardrails → Inform** (section 5).
3. **Create `OCI_MULTI_AGENT`** (section 3): supervisor routing instructions → **Add tool → Agent tool** ×2 (Resource Search endpoint, Drift endpoint) → auto endpoint ON → Create → accept Llama 3 license → wait for *Active*.
4. Copy the **OCI_MULTI_AGENT endpoint OCID** (Endpoints tab → endpoint → OCID → Copy).

### Phase 7 – Wire the chat page to the multi-agent
```bash
fn config function Flask_Application flask-func AGENT_ENDPOINT_ID <multi-agent-endpoint-ocid>
```
(or Console → flask-func → Configuration → Manage configuration). No redeploy needed.

### Phase 8 – Test
1. Open `https://<gateway-host>/chat/` in a **fresh tab** (or run `sessionStorage.removeItem('agentSessionId')` in the console) – old sessions from a previous endpoint return 502.
2. Ask the questions in **section 6** – at least one inventory, one drift and one combined question.
3. If anything fails, check in this order: browser console status code (502 = stale session, 504 = function timeout) → flask-func logs → `citations` in the reply (which agent answered) → endpoint guardrails → see **section 7 Troubleshooting**.

### Phase 9 – Hardening (recommended)
- Add an **API Gateway authorizer** (JWT/IDCS) – the routes are otherwise public.
- Enable **Functions logs** and **API Gateway execution logs**.
- Re-run the knowledge base **ingestion job** whenever you add files to `oci-change-tracker`.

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
