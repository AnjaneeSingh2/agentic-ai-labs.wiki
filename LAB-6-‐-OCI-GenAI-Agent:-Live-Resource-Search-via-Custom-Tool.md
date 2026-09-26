# OCI Generative AI Agent – Resource Search via Custom Tool

This page explains how an OCI Generative AI Agent was extended to answer questions about OCI resources (for example *"What compute instances exist in compartment X?"*). It works by calling an OCI Function through API Gateway, and that function runs **OCI Resource Search**.

📦 **Source code:** [OCI GenAI Agent: Live Resource Search via Custom Tool.zip]

---

## 1. Architecture

```
User ──► OCI Generative AI Agent
              │  (custom tool: API endpoint call)
              ▼
         API Gateway deployment  ──►  route: /resource-search
              │
              ▼
         OCI Function (resource-search)
              │  (Resource Principal auth)
              ▼
         OCI Resource Search API  ──►  results returned to the Agent
```

**Flow**
1. The user asks the agent a question about OCI resources.
2. The agent decides to use the custom tool and calls the API Gateway deployment URL.
3. API Gateway forwards the request to the OCI Function.
4. The function runs a Resource Search query and returns JSON.
5. The agent uses that JSON to write its answer.

## 2. Prerequisites

| Item | Details |
|---|---|
| Compartment | `Hub_Compute_And_Storage_Compartment` |
| Functions application | `agent-func` (existing) |
| API Gateway | `<your-api-gateway>` (existing) |
| Generative AI Agent | `Web_Gateway` (existing) |
| VCN / Subnet | Subnet reachable by API Gateway and Functions |

---

## 3. Step 1 – Create the OCI Function

A separate function was created inside the existing Functions application to run the resource search.

- **Function name:** `Agent_Application`

<img width="1582" height="747" alt="image" src="https://github.com/user-attachments/assets/83bed871-e35d-412e-b8be-134fde447332" />

---

## 4. Step 2 – IAM (Dynamic Group + Policies)

**Dynamic group** (matches the function):
```
ALL {resource.type = 'fnfunc', resource.compartment.id = '<compartment-ocid>'}
```

**Policies:**
```
Allow dynamic-group <fn-dynamic-group> to inspect all-resources in tenancy
Allow any-user to use functions-family in compartment <compartment> where ALL {request.principal.type = 'ApiGateway', request.resource.compartment.id = '<compartment-ocid>'}
```

## 5. Step 3 – Add a Route in the API Gateway Deployment

A new route was added to the existing deployment.

| Setting | Value |
|---|---|
| Path | `/resource-search` |
| Methods | `POST` (and/or `GET`) |
| Backend type | Oracle Functions |
| Function | `agent-func` |

<img width="1495" height="612" alt="image" src="https://github.com/user-attachments/assets/53d7d13e-8487-4be3-b9fe-9a271340ac2d" />
<img width="1082" height="422" alt="image" src="https://github.com/user-attachments/assets/512de3c9-60d4-4fc8-ac06-54b76d697b05" />
<img width="1416" height="55" alt="image" src="https://github.com/user-attachments/assets/f6300601-0806-46ba-9bb1-f024341d5daa" />

Add another route

<img width="1511" height="612" alt="image" src="https://github.com/user-attachments/assets/008f101e-6a53-4951-be02-601478c8397d" />
<img width="1161" height="185" alt="image" src="https://github.com/user-attachments/assets/b85f0d06-34a6-4c16-9480-a39b4e27a5c2" />
<img width="1387" height="160" alt="image" src="https://github.com/user-attachments/assets/86c98ac7-7272-4b6b-87af-7fa7974b020d" />

---

## 6. Step 4 – Add a Custom Tool in the Generative AI Agent

In **OCI Generative AI → Agents → `<agent>` → Tools**, a custom tool was added that calls the API Gateway URL directly.

| Setting | Value |
|---|---|
| Tool type | `<Custom tool / API endpoint calling>` |
| Tool name | `<tool-name>` |
| Description | Searches OCI resources (instances, buckets, VCNs, etc.) using OCI Resource Search. |
| Endpoint | `https://<gateway-hostname>/<prefix>/resource-search` |
| Method | `POST` |

**Tool description tip:** Write the description clearly (what it does, when to use it, what input it takes). The agent relies on it to decide when to call the tool.

<img width="1497" height="636" alt="image" src="https://github.com/user-attachments/assets/02b8b85b-9fd3-4200-88ea-fbb8137b335b" />
<img width="1362" height="725" alt="image" src="https://github.com/user-attachments/assets/46f3a20d-8a3e-4e9e-9fc0-7068398f5d0b" />
<img width="1567" height="647" alt="image" src="https://github.com/user-attachments/assets/77236e91-bdbb-46fe-b8e8-a0a112f96e78" />


* OpenAPI schema (if the tool asks for one):**

```
openapi: 3.0.1
info:
  title: Tenancy Search
  version: "1.0"
servers:
  - url: https://ah6udb34yvlhckbw7uyxsbcxk4.apigateway.us-ashburn-1.oci.customer-oci.com/chat
paths:
  /resource-search:
    post:
      operationId: searchTenancy
      description: >
        Query LIVE OCI resources in the tenancy. output=summary for counts,
        output=list for specific resources, output=cidr_check for VCN/subnet
        CIDR duplicates or overlaps.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                output:
                  type: string
                  enum: [list, summary, cidr_check]
                type:
                  type: string
                  enum: [structured, freetext]
                query:
                  type: string
                  description: >
                    e.g. "query instance resources where lifecycleState = 'RUNNING'",
                    "query vcn resources where displayName = 'Hub_Network'",
                    "query all resources"
                text:
                  type: string
                  description: Name fragment when type=freetext
                max_results:
                  type: integer
                include_tags:
                  type: boolean
                include_details:
                  type: boolean
      responses:
        "200":
          description: Search result JSON
```
---

## 7. Result

The agent can now answer questions about live OCI resources.

<img width="1037" height="776" alt="image" src="https://github.com/user-attachments/assets/ba3d88af-18db-47ea-9e40-7db53e6b87fb" />
<img width="962" height="707" alt="image" src="https://github.com/user-attachments/assets/30053617-c01e-48b2-9138-d248dcd3986c" />


---

## 8. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `404` from gateway | Route path or deployment prefix is wrong |
| `500` / function timeout | Check function logs; raise the function timeout/memory |
| Empty results | Dynamic group or policy scope too narrow |
| Gateway can't invoke function | Missing `use functions-family` policy for API Gateway |
| Agent doesn't call the tool | Make the tool description more specific |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, Helvetica, Arial','fontSize':'15px'}}}%%
flowchart LR
    U(["👤 <b>User</b>"]):::user
    subgraph OCI["☁️ Oracle Cloud Infrastructure"]
        direction LR
        A{{"🤖 <b>GenAI Agent</b><br/>Web_Gateway"}}:::agent
        G["🌐 <b>API Gateway</b><br/>/resource-search"]:::gw
        F["⚡ <b>Function</b><br/>Agent_Application"]:::fn
        S[("🔍 <b>Resource<br/>Search</b>")]:::rs
    end
    U ==>|Ask| A ==>|Tool call| G ==>|Invoke| F ==>|Query| S
    A -.->|Answer| U

    classDef user  fill:#312D2A,stroke:#312D2A,color:#fff,stroke-width:2px
    classDef agent fill:#C74634,stroke:#8f2f22,color:#fff,stroke-width:2px
    classDef gw    fill:#1565C0,stroke:#0D47A1,color:#fff,stroke-width:2px
    classDef fn    fill:#EF6C00,stroke:#B44F00,color:#fff,stroke-width:2px
    classDef rs    fill:#2E7D32,stroke:#1B5E20,color:#fff,stroke-width:2px
    style OCI fill:#FDF6F4,stroke:#C74634,stroke-width:2px,stroke-dasharray:6 4,color:#C74634
    linkStyle 0,1,2,3 stroke:#C74634,stroke-width:2.5px
    linkStyle 4 stroke:#2E7D32,stroke-width:2px
```