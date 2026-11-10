## Goal

Give the Multi‐Agent Console (`/multi-agent/`) two kinds of memory:

1. **Conversation memory.** The agent remembers earlier messages in the same chat, through OCI Generative AI Agent **sessions**.
2. **Chat history.** A sidebar with **+ New chat** and a list of past chats. Click one to reopen it and keep talking in the same session.

## Architecture

```
Browser (Agent Console page)
   │  POST /multi-agent/chat  { message, session_id }
   ▼
API Gateway  multi-agent-public-gw  (/multi-agent)
   ▼
OCI Function (stateless)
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
- Region **US East (Ashburn)**, compartment **Hub_Compute_And_Storage_Compartment**.

---

## Step 1 – Check the supervisor agent

Go to **Analytics & AI → Generative AI Agents → Agents** and select the **Hub_Compute_And_Storage_Compartment** compartment. Open **OCI_MULTI_AGENT**.

The compartment matters. The root compartment only lists old *Deleted* agents.

<img width="800" height="500" alt="01-oci-multi-agent" src="https://github.com/user-attachments/assets/ac98e5a5-d506-43a4-a2ce-58255c35cf02" />

## Step 2 – Check the sub‐agent tools

Open the **Tools** tab. You should see two `AGENT_TOOL_CONFIG` tools, both **Active**:

- `OCI_RESOURCE_SEARCH_AGENT`
- `OCI_DRIFT_CHANGE_AGENT`

The supervisor passes questions to these agents. You manage the session in one place only, on the supervisor's endpoint.

<img width="800" height="500" alt="02-agent-tools" src="https://github.com/user-attachments/assets/fbf66547-1413-4f19-b81c-0a1e41f56994" />

## Step 3 – Confirm sessions are enabled on the endpoint

Open **Endpoints → genaiagentendpoint…** and scroll down. **Enable session** must be **true**. This setting is what gives the agent conversation memory.

<img width="800" height="500" alt="03-endpoint-session-enabled" src="https://github.com/user-attachments/assets/865dc47c-f117-41ed-8bd7-12ef9b19c922" />

> If it is `false`, edit the endpoint and turn sessions on. The idle timeout controls how long a session lives without any messages.

## Step 4 – Check the API Gateway route

Go to **Developer Services → API Gateway → multi-agent-public-gw → Deployments**. The `multi-agent-deployment` uses the path prefix **`/multi-agent`**. The page calls `/multi-agent/chat` through this route.

<img width="800" height="500" alt="04-api-gateway" src="https://github.com/user-attachments/assets/a6b7b382-bfaf-4ee6-8f3b-f7d9d102d1e6" />

## Step 5 – The old page (before)

The original page already sent `session_id`, but it kept it in `sessionStorage`. Closing or reloading the tab lost the conversation, and there was no list of past chats.

<img width="680" height="445" alt="05-old-chat-page" src="https://github.com/user-attachments/assets/322e58be-78c5-43c2-9bd8-1b17a6733a79" />

## Step 6 – Deploy the new page with chat history

Replace the page served at `/multi-agent/` with the new `index.html`. Keep `API_URL = "/multi-agent/chat"`. **No backend or Function changes are needed.** The request is still `{ message, session_id }`.

What changed in `index.html`:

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

After deploying, do a hard refresh (**Ctrl+F5**). Saved chats appear in the sidebar.

<img width="680" height="445" alt="06-history-sidebar" src="https://github.com/user-attachments/assets/24d0ce9a-d522-4715-b1a4-7816a3b59041" />

## Step 7 – Start a new chat

Click **+ New chat**. The conversation area clears. The chat is added to the list once you send its first message.

<img width="680" height="445" alt="07-new-chat" src="https://github.com/user-attachments/assets/291cd997-31b6-47fd-9357-3f23dfaa46dc" />

## Step 8 – Tell the agent something

Send: `My project code name is Falcon. Please remember it.`

The chat appears at the top of **recent**, titled with that first message. The backend creates an OCI session and returns its `session_id`.

<img width="680" height="445" alt="08-first-message" src="https://github.com/user-attachments/assets/0c3a19df-a6ff-4ce0-9c3f-ea9c0ec78d89" />

## Step 9 – Test the memory

Send: `What is my project code name?`

The agent answers **"Your project code name is Falcon."** This works because the same `session_id` was sent again.

<img width="680" height="445" alt="09-memory-recall" src="https://github.com/user-attachments/assets/e082abb1-de08-4686-96a4-2e788890a431" />

## Step 10 – Switch between chats

Click another chat in **recent**, for example *List my API gateways*. Its messages come back and it continues with **its own** session. Each chat keeps a separate memory. Hover over a chat to show **×** for deleting it.

<img width="680" height="445" alt="10-switch-chat" src="https://github.com/user-attachments/assets/23713fb3-8417-409d-bbf2-7e32f01589b4" />
---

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
| No sidebar after deploying | The browser is showing the cached old page. Press Ctrl+F5 |
| The agent says it "can't remember" but still gives the right answer | Memory is working. Update OCI_MULTI_AGENT's instructions to say it can use the conversation history |
| "Session expired" message | The idle timeout passed. Send the message again to start a new session in the same chat |
| No agents listed in the console | Switch the compartment to **Hub_Compute_And_Storage_Compartment** |

