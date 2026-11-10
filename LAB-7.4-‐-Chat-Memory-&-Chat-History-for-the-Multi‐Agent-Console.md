## Goal

Add memory to the Multi‐Agent Console (`/multi-agent/`):

1. **Conversation memory.** The agent remembers earlier messages in the same chat, through OCI Generative AI Agent **sessions**.
2. **Chat history.** A sidebar with **+ New chat** and a list of past chats. Click one to reopen it and keep talking in the same session.

## Architecture

```
Browser (Agent Console page, index.html)
   │  POST /multi-agent/chat  { message, session_id }
   ▼
API Gateway  multi-agent-public-gw  (/multi-agent)
   ▼
OCI Function  WEB-APP / web-func  (serves index.html + /chat, stateless)
   │  create_session (first message only) → chat(session_id)
   ▼
GenAI Agent endpoint (Enable session = true)
   ▼
OCI_MULTI_AGENT (supervisor)
   ├─ OCI_RESOURCE_SEARCH_AGENT
   └─ OCI_DRIFT_CHANGE_AGENT
```

The Function keeps no state between calls, so **the browser holds the `session_id`**. Each chat in the sidebar stores its own `session_id` together with its messages in `localStorage`.

## Prerequisites

- Everything from LAB 7.1–7.3 is working: the console is reachable through the custom domain and the API Gateway.
- Region **US East (Ashburn)**. The agents and functions are in **Hub_Compute_And_Storage_Compartment**, and the gateway is in **Hub_Network_Compartment**.
- An OCI **auth token**, for logging Cloud Shell in to OCIR.

**Code for this lab:** [`LAB-7.4-chat-memory-history/`](https://github.com/AnjaneeSingh2/agentic-ai-labs/tree/main/LAB-7.4-chat-memory-history): `index.html`, `deploy-web-func.sh`, `cleanup-cloudshell-images.sh`, `rollback-web-func.sh` and a README.

---

## Step 1 – Open the supervisor agent

Go to **Analytics & AI → Generative AI Agents → Agents** and select the **Hub_Compute_And_Storage_Compartment** compartment. Open **OCI_MULTI_AGENT**.

The compartment matters. The root compartment only lists old *Deleted* agents.

<img width="800" height="500" alt="01-oci-multi-agent" src="https://github.com/user-attachments/assets/ac98e5a5-d506-43a4-a2ce-58255c35cf02" />

## Step 2 – Check the sub‐agent tools

Open the **Tools** tab. You should see two `AGENT_TOOL_CONFIG` tools, both **Active**: `OCI_RESOURCE_SEARCH_AGENT` and `OCI_DRIFT_CHANGE_AGENT`. The supervisor passes questions to them, so you manage the session in one place only, on the supervisor's endpoint.

<img width="800" height="500" alt="02-agent-tools" src="https://github.com/user-attachments/assets/fbf66547-1413-4f19-b81c-0a1e41f56994" />

## Step 3 – Confirm sessions are enabled on the endpoint

Open **Endpoints → genaiagentendpoint…** and scroll down. **Enable session** must be **true**. This setting is what gives the agent conversation memory.

<img width="800" height="500" alt="03-endpoint-session-enabled" src="https://github.com/user-attachments/assets/865dc47c-f117-41ed-8bd7-12ef9b19c922" />

> If it is `false`, edit the endpoint and turn sessions on. The idle timeout controls how long a session lives without any messages.

## Step 4 – Open the API Gateway deployment

Go to **Developer Services → API Gateway → multi-agent-public-gw → Deployments**. The `multi-agent-deployment` uses the path prefix **`/multi-agent`**.

<img width="800" height="500" alt="04-api-gateway" src="https://github.com/user-attachments/assets/a6b7b382-bfaf-4ee6-8f3b-f7d9d102d1e6" />

## Step 5 – See which backend serves the page

Open **multi-agent-deployment → Edit → Routes**. Only look, then click **Cancel**. Every route uses **Oracle functions**:

| Route | Path | Methods |
|---|---|---|
| 1 | `/` | GET (serves the page) |
| 2 | `/index.html` | GET (serves the page) |
| 3 | `/chat` | POST, OPTIONS (chat API) |
| 4 | `/resource-search` | POST |
| 5 | `/drift-change` | POST |

<img width="800" height="600" alt="11-gateway-routes" src="https://github.com/user-attachments/assets/cccbbbd7-e5ec-4f6f-962f-5e65f71da88f" />

## Step 6 – Find the function

Go to **Developer Services → Functions → Applications** and select the **Hub_Compute_And_Storage_Compartment** compartment. Open **WEB-APP → Functions**. The function is **`web-func`**, currently on image `web-func:0.0.12`.

`web_func.py` returns `index.html` from the function package for `GET /` and `GET /index.html`, and handles `POST /chat`. It calls `create_session` only when `session_id` is empty, then `chat(session_id)`. **The backend already supports sessions. Only `index.html` needs to change, and the function has to be redeployed.**

<img width="800" height="600" alt="12-web-func-before" src="https://github.com/user-attachments/assets/95e13a10-f687-4911-9cf3-5412e5788103" />

## Step 7 – Look at the current page

The current page already sends `session_id`, but it keeps it in `sessionStorage`. Closing or reloading the tab loses the conversation, and there is no list of past chats.

<img width="680" height="445" alt="05-old-chat-page" src="https://github.com/user-attachments/assets/322e58be-78c5-43c2-9bd8-1b17a6733a79" />

## Step 8 – Prepare the new `index.html`

Keep `API_URL = "/multi-agent/chat"`. The request is still `{ message, session_id }`, so `web_func.py` does not change.

| Area | Change |
|---|---|
| Storage | `sessionStorage` → `localStorage` (keys `agentChats` and `agentActiveChat`), up to 50 chats |
| Data per chat | `{ id, title, sessionId, updated, messages[] }`. The title is the first message |
| UI | Left sidebar with **+ New chat**, a **recent** list, and **×** to delete. On phones it opens from a **chats** button |
| Session expiry | If the server returns `session_expired`, the visible history stays and the next message starts a new session |
| Replies | A reply is saved to the chat it was sent from, even if you switch chats while waiting |

Core logic:

```js
// one OCI session per chat, saved with the chat's messages
let chat = getChat(activeId);
if (!chat) { chat = { id: newId(), title: makeTitle(text), sessionId: null, messages: [] }; chats.unshift(chat); }

const res  = await fetch(API_URL, { method: 'POST', headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({ message: text, session_id: chat.sessionId }) });
const data = await res.json();
if (res.ok && data.session_id) chat.sessionId = data.session_id;   // reuse on the next message
if (data.session_expired)      chat.sessionId = null;              // start fresh next time
localStorage.setItem('agentChats', JSON.stringify(chats));
```

## Step 9 – Swap `index.html` in Cloud Shell

> Shortcut: upload `index.html` and the scripts from [`LAB-7.4-chat-memory-history/`](https://github.com/AnjaneeSingh2/agentic-ai-labs/tree/main/LAB-7.4-chat-memory-history) to Cloud Shell and run `bash deploy-web-func.sh ~/index.html`. It does Steps 9–13 for you. The manual commands are below.

Open **Cloud Shell** from the console's Developer tools menu. The function source is in `~/WEB-FUNC` (`func.yaml`, `web_func.py`, `index.html`, `requirements.txt`).

```bash
cd ~/WEB-FUNC
cp index.html index.html.bak-$(date +%Y%m%d%H%M)   # back up the live page
# upload or paste the new index.html here
sha256sum index.html                               # compare with your local copy
```

## Step 10 – Make sure Cloud Shell has disk space

Cloud Shell's home disk is only **5 GB**, and every `fn deploy` leaves local container images in `~/.local/share/containers`. Once it is full, the build fails with `no space left on device`.

```bash
df -h ~                                  # check free space
docker images                            # list local images
docker image prune -f                    # remove untagged build leftovers
docker rmi <old-local-tag>               # remove local copies of old versions (they stay in OCIR)
```

> If the disk is at 100%, even `docker rmi` can fail, because Podman needs room to write its index files. First move a small folder off the disk (for example `mv ~/.cache /tmp/`), clean up, then move it back.

## Step 11 – Log in to OCIR

Cloud Shell clears the registry login when a session restarts. A push without it fails with **403**.

```bash
docker login iad.ocir.io -u '<namespace>/<your-oci-username>'   # password = your OCI auth token
```

Wait for `Login Succeeded`.

## Step 12 – Deploy the function

```bash
cd ~/WEB-FUNC
fn -v deploy --app WEB-APP
```

The deploy bumps the version in `func.yaml`, builds, pushes to OCIR and updates the function. Wait for `Work request ... SUCCEEDED`.

<img width="800" height="789" alt="13-cloudshell-deploy-success" src="https://github.com/user-attachments/assets/094bcc15-2475-4a9b-8674-7327ecb9a897" />

## Step 13 – Confirm the new version in the console

Back in **WEB-APP → Functions**, `web-func` now shows the new image, `web-func:0.0.16`.

<img width="800" height="600" alt="14-web-func-after" src="https://github.com/user-attachments/assets/c662bdce-4912-4d47-8877-6462c6f727c4" />

## Step 14 – Open the console and check the sidebar

Open `https://ociagent.anjaneesinghpro.website/multi-agent/` and hard refresh (**Ctrl+F5**). The left sidebar shows **+ New chat** and your **recent** chats.

<img width="680" height="445" alt="06-history-sidebar" src="https://github.com/user-attachments/assets/24d0ce9a-d522-4715-b1a4-7816a3b59041" />

## Step 15 – Start a new chat

Click **+ New chat**. The conversation area clears. The chat is added to the list once you send its first message.

<img width="680" height="445" alt="07-new-chat" src="https://github.com/user-attachments/assets/291cd997-31b6-47fd-9357-3f23dfaa46dc" />

## Step 16 – Tell the agent something

Send: `My project code name is Falcon. Please remember it.`

The chat appears at the top of **recent**, titled with that first message. The backend creates an OCI session and returns its `session_id`.

<img width="680" height="445" alt="08-first-message" src="https://github.com/user-attachments/assets/0c3a19df-a6ff-4ce0-9c3f-ea9c0ec78d89" />

## Step 17 – Test the memory

Send: `What is my project code name?`

The agent answers **"Your project code name is Falcon."** This works because the same `session_id` was sent again.

<img width="680" height="445" alt="09-memory-recall" src="https://github.com/user-attachments/assets/e082abb1-de08-4686-96a4-2e788890a431" />

## Step 18 – Switch between chats

Click another chat in **recent**, for example *List my API gateways*. Its messages come back and it continues with **its own** session. Each chat keeps a separate memory. Hover over a chat to show **×** for deleting it.

<img width="680" height="445" alt="10-switch-chat" src="https://github.com/user-attachments/assets/23713fb3-8417-409d-bbf2-7e32f01589b4" />

## Step 19 – Reload and confirm the history is kept

Reload the page (F5). All chats are still listed in **recent**, because they are saved in `localStorage`.

<img width="680" height="445" alt="15-live-history-after-reload" src="https://github.com/user-attachments/assets/fd3d0ae4-151a-4ac4-9191-dfd05eb50304" />

## Step 20 – Reopen a chat and continue

Open the Falcon chat again and ask a follow-up, for example `Do you still remember my project code name?`. The agent answers *"Yes, your project code name is still Falcon."* The chat kept its own OCI session.

<img width="680" height="445" alt="16-live-memory-after-deploy" src="https://github.com/user-attachments/assets/f2b8e486-f39f-4949-8c5a-72a5b84523db" />

---

## Rollback

```bash
cd ~/WEB-FUNC
cp index.html.bak-<timestamp> index.html
fn -v deploy --app WEB-APP
```

Or point `web-func` back to the previous image in the console.

## Where the history is saved

In the browser, not in OCI:

- **F12 → Application → Local Storage → `https://ociagent.anjaneesinghpro.website`**
  - `agentChats`: every chat, with its title, messages and OCI `sessionId`
  - `agentActiveChat`: the chat that was open last

## Limits

- History stays in one browser. It does not follow you to another device.
- OCI ends a session after its idle timeout. The history is still visible, but the agent starts again from nothing.
- For memory across devices or users, store history or summaries per user in a database (Autonomous DB or NoSQL) from the Function. Then send a summary with the first message of each new session.

## Troubleshooting

| Symptom | Fix |
|---|---|
| No agents listed in the console | Switch the compartment to **Hub_Compute_And_Storage_Compartment** (Step 1) |
| `fn deploy`: `no space left on device` | Cloud Shell's 5 GB home disk is full. See Step 10 |
| `fn deploy`: push fails with `StatusCode: 403` | Not logged in to OCIR. See Step 11 |
| No sidebar after deploying | The browser is showing the cached old page. Press Ctrl+F5 |
| The agent says it "can't remember" but still gives the right answer | Memory is working. Update OCI_MULTI_AGENT's instructions to say it can use the conversation history |
| "Session expired" message | The idle timeout passed. Send the message again to start a new session in the same chat |
