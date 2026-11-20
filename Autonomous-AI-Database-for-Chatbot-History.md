# Store Chatbot History in Oracle Autonomous AI Database

This lab moves the chat history of the **OCI multi-agent chatbot** out of the browser (localStorage) and into an **Oracle Autonomous AI Database**. After the lab, every question and answer is saved in the database, and the chat sidebar loads old conversations from the database in any browser.

**Contents**
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Downloads](#downloads)
- [Part 1 – Create the Autonomous AI Database](#part-1--create-the-autonomous-ai-database) (Steps 1–7)
- [Part 2 – Connect the chatbot to the database](#part-2--connect-the-chatbot-to-the-database) (Steps 8–13)
- [Troubleshooting](#troubleshooting)
- [Clean-up and security](#clean-up-and-security)
- [Codes](#codes) – full web_func.py, requirements.txt, func.yaml

---

## Overview

~~~mermaid
flowchart LR
    U["Browser<br/>index.html"] -->|HTTPS| GW["API Gateway<br/>multi-agent-deployment"]
    GW -->|"/ , /chat"| FN["OCI Function<br/>web-func (WEB-APP)"]
    FN -->|chat| AG["OCI Generative AI Agent"]
    FN -->|"save / list / delete history<br/>(mTLS wallet)"| DB[("Autonomous AI Database<br/>ChatRecordsDB")]
~~~

| Item | Value used in this lab |
|---|---|
| Region | US East (Ashburn) |
| Compartment | Hub_Compute_And_Storage_Compartment |
| Database | Chat_Analytics_Database (DB name **ChatRecordsDB**), Vector Database workload, Always Free, 26ai |
| App (vector) user | AI_VECTOR_DB |
| Tables | `AI_VECTOR_DB.CHATS`, `AI_VECTOR_DB.CHAT_MESSAGES` |
| Network | Secure access from everywhere + mutual TLS (wallet) |
| Function | **web-func** in application **WEB-APP** (source in Cloud Shell `~/WEB-FUNC`) |
| Connection (TNS) name | `chatrecordsdb_low` |

## Prerequisites
- OCI tenancy access to create an Autonomous AI Database and update the Functions application.
- The multi-agent chatbot already deployed (API Gateway → `web-func` → OCI Generative AI Agent).
- **Cloud Shell** with `fn` configured for the WEB-APP application.
- An **Auth Token** for your user (Profile → Auth tokens) – needed for `docker login` to OCIR when deploying.

## Downloads
Final files of the deployed function (**web-func 0.0.20**) – folder [`Autonomous-AI-Database-for-Chatbot-History/`](https://github.com/AnjaneeSingh2/agentic-ai-labs/tree/main/Autonomous-AI-Database-for-Chatbot-History):

| File | What it is | Link |
|---|---|---|
| `web_func.py` | Function code: serves the page, calls the GenAI Agent, saves/loads chat history | [view](https://github.com/AnjaneeSingh2/agentic-ai-labs/blob/main/Autonomous-AI-Database-for-Chatbot-History/web_func.py) · [raw / download](https://raw.githubusercontent.com/AnjaneeSingh2/agentic-ai-labs/main/Autonomous-AI-Database-for-Chatbot-History/web_func.py) |
| `requirements.txt` | Python packages (`fdk`, `oci`, `oracledb`) | [view](https://github.com/AnjaneeSingh2/agentic-ai-labs/blob/main/Autonomous-AI-Database-for-Chatbot-History/requirements.txt) · [raw / download](https://raw.githubusercontent.com/AnjaneeSingh2/agentic-ai-labs/main/Autonomous-AI-Database-for-Chatbot-History/requirements.txt) |
| `func.yaml` | fn definition (Python 3.12, 256 MB, 120 s) | [view](https://github.com/AnjaneeSingh2/agentic-ai-labs/blob/main/Autonomous-AI-Database-for-Chatbot-History/func.yaml) · [raw / download](https://raw.githubusercontent.com/AnjaneeSingh2/agentic-ai-labs/main/Autonomous-AI-Database-for-Chatbot-History/func.yaml) |

To download in Cloud Shell:

~~~bash
cd ~/WEB-FUNC
for f in web_func.py requirements.txt func.yaml; do
  curl -fsSLO https://raw.githubusercontent.com/AnjaneeSingh2/agentic-ai-labs/main/Autonomous-AI-Database-for-Chatbot-History/$f
done
~~~

> The **wallet** and passwords are **not** in the repo – you create them in Steps 4, 10 and 11.

---

## Part 1 – Create the Autonomous AI Database

### Step 1 – Open Autonomous AI Database
Navigation menu (☰) → **Oracle AI Database** → **Autonomous AI Database**.

<img width="900" alt="Menu: Oracle AI Database > Autonomous AI Database" src="https://github.com/user-attachments/assets/692b0cd7-12c7-4a94-bbe3-ebb4e0faf43b" />

Select your compartment and click **Create Autonomous AI Database**.

<img width="900" alt="Create Autonomous AI Database button" src="https://github.com/user-attachments/assets/d4a67083-cf93-4a31-8679-362ff5ca3e52" />

### Step 2 – Fill in the create form
1. **Display name:** `Chat_Analytics_Database`  **Database name:** `ChatRecordsDB` (letters and numbers only, max 30).
2. **Compartment:** `Hub_Compute_And_Storage_Compartment`.

<img width="900" alt="Display name, database name and compartment" src="https://github.com/user-attachments/assets/7a960ed4-c4f1-427c-87ab-883feb85be1b" />

3. **Workload type:** **Vector Database** (good for AI/agent apps and future semantic search over chats). *Transaction Processing* also works for plain chat history.

<img width="900" alt="Workload type: Vector Database" src="https://github.com/user-attachments/assets/85b1f324-84d4-49e0-abf3-43a6c4828b21" />

4. **Database configuration:** turn **Always Free** ON, keep version **26ai**.
   > Always Free DBs stop automatically after 7 days with no activity and are reclaimed after 3 months stopped. Restart from *More actions → Start*.

<img width="900" alt="Always Free and database version" src="https://github.com/user-attachments/assets/dac468de-5848-435b-8823-e64d43a5c25c" />

5. **Administrator credentials:** set the `ADMIN` password (12–30 chars, upper + lower + number, no double quotes, must not contain "admin").
6. **Autonomous AI Vector Database User:** username `AI_Vector_DB` + password. **This is the user the chatbot will connect with.**

<img width="900" alt="ADMIN and vector database user credentials" src="https://github.com/user-attachments/assets/61a9be76-1d8a-43f7-b4f6-be0dbe7254a0" />

7. **Network access:** **Secure access from everywhere**, mTLS stays required.
   > The VCN option is not available for Always Free databases. The function's subnet (Hub_Public_Subnet) has no Service Gateway, so we use the wallet (mTLS) instead of changing the hub network.
8. **Contact email:** your email for maintenance notices.
9. Click **Create** and wait until the status is **Available** (2–5 minutes).

<img width="900" alt="Network access, contacts and Create" src="https://github.com/user-attachments/assets/195ad611-95f6-4d46-94b3-1f10df9c07a1" />

### Step 3 – Verify the database
<img width="900" alt="Database Available" src="https://github.com/user-attachments/assets/59fa4ca1-e5af-45fc-930f-42ed6e8758e8" />

Scroll to **Network**: *Mutual TLS (mTLS) authentication = Required*, *Access type = Allow secure access from everywhere*.

<img width="900" alt="Network section" src="https://github.com/user-attachments/assets/031e2b82-e601-4796-8083-8ce83219a84c" />

### Step 4 – Download the wallet (needed by the chatbot function)
**Database connection** → Wallet type **Instance wallet** → **Download wallet** → set a wallet password → save `Wallet_ChatRecordsDB.zip`.

<img width="900" alt="Database connection - Download wallet" src="https://github.com/user-attachments/assets/c8e26d68-285e-4628-b4b9-2a3f69c74b70" />

The TNS names to use are `chatrecordsdb_low` (recommended for apps), `_medium`, `_high`.

> ⚠️ Never commit the wallet zip/folder or passwords to GitHub. Add `wallet/` to `.gitignore`.

### Step 5 – Open the SQL worksheet
**Database actions** → **SQL** (opens signed in as ADMIN).

<img width="900" alt="Database actions > SQL" src="https://github.com/user-attachments/assets/cf014ac9-fe76-48f6-961e-074ff23cf4ff" />

<img width="900" alt="SQL worksheet" src="https://github.com/user-attachments/assets/e6db06ba-25e3-4faf-84aa-261d0dffa5f6" />

### Step 6 – Create the chat history tables
Paste and click **Run Script** (F5):

~~~sql
ALTER USER ai_vector_db QUOTA UNLIMITED ON DATA;

CREATE TABLE ai_vector_db.chats (
  chat_id          VARCHAR2(64) PRIMARY KEY,   -- chat.id from the browser
  user_email       VARCHAR2(255),
  title            VARCHAR2(500),
  agent_session_id VARCHAR2(200),              -- latest OCI GenAI Agent session
  created_at       TIMESTAMP DEFAULT SYSTIMESTAMP,
  updated_at       TIMESTAMP DEFAULT SYSTIMESTAMP
);

CREATE TABLE ai_vector_db.chat_messages (
  msg_id     NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  chat_id    VARCHAR2(64) REFERENCES ai_vector_db.chats(chat_id) ON DELETE CASCADE,
  role       VARCHAR2(20),          -- 'you' / 'agent'
  content    CLOB,
  citations  JSON,
  created_at TIMESTAMP DEFAULT SYSTIMESTAMP
);

CREATE INDEX ai_vector_db.idx_msg_chat ON ai_vector_db.chat_messages(chat_id, created_at);
~~~

Verify the user and tables:

~~~sql
SELECT username, created FROM dba_users WHERE username = 'AI_VECTOR_DB';

SELECT table_name, column_name, data_type
FROM all_tab_columns WHERE owner = 'AI_VECTOR_DB'
ORDER BY table_name, column_id;
~~~

<img width="900" alt="Tables created" src="https://github.com/user-attachments/assets/66cbdce9-5aee-482b-9858-8bb7a6ea8f0b" />

### Step 7 – Test insert and read
~~~sql
INSERT INTO ai_vector_db.chats (chat_id, user_email, title) VALUES ('test-001', 'demo@example.com', 'Test chat');
INSERT INTO ai_vector_db.chat_messages (chat_id, role, content) VALUES ('test-001', 'you', 'How many IAM policies are present?');
INSERT INTO ai_vector_db.chat_messages (chat_id, role, content) VALUES ('test-001', 'agent', 'There are 12 IAM policies in the tenancy.');
COMMIT;

SELECT c.title, m.role, DBMS_LOB.SUBSTR(m.content, 60) AS content, m.created_at
FROM ai_vector_db.chat_messages m JOIN ai_vector_db.chats c ON c.chat_id = m.chat_id
ORDER BY m.created_at;
~~~

<img width="900" alt="Test insert and select" src="https://github.com/user-attachments/assets/5a264923-dbcd-4993-b753-69d0866695ff" />

Clean up the test data (messages are removed by ON DELETE CASCADE):

~~~sql
DELETE FROM ai_vector_db.chats WHERE chat_id = 'test-001';
COMMIT;
~~~

---

## Part 2 – Connect the chatbot to the database

### Step 8 – Find the function that serves the chat
In **Cloud Shell** (Developer tools → Cloud Shell) list the API Gateway routes and the function behind each one:

~~~bash
oci api-gateway deployment get --deployment-id <multi-agent-deployment OCID> \
 | jq -r '.data.specification.routes[] | "\(.path) \(.methods|join(",")) \(.backend."function-id")"' \
 | while read p m f; do
     printf "%-18s %-14s -> %s\n" "$p" "$m" "$(oci fn function get --function-id $f --query 'data."display-name"' --raw-output)"
   done
~~~

<img width="900" alt="API Gateway routes and WEB-FUNC folder" src="https://github.com/user-attachments/assets/a4db9fa4-9b19-48a9-82fb-16f490f4fa20" />

Result: `/`, `/index.html` and `/chat` are served by **web-func** (application **WEB-APP**). Its source is in Cloud Shell at `~/WEB-FUNC` (`web_func.py`, `index.html`, `requirements.txt`, `func.yaml`).

### Step 9 – Patch web-func to save and load history

> **Shortcut:** instead of running the patch, download the finished `web_func.py` and `requirements.txt` from [Downloads](#downloads) into `~/WEB-FUNC`, then apply the two **index.html** changes shown at the end of this step.
A patch script (`~/patch_history.py` in Cloud Shell) makes these changes and keeps `.bak-<timestamp>` copies of every file:

| File | Change |
|---|---|
| `requirements.txt` | adds `oracledb` |
| `web_func.py` | `_get_pool()` – connection pool using the wallet in `./wallet` and config vars `DB_USER`, `DB_PASSWORD`, `DB_DSN`, `WALLET_PASSWORD` |
| | `_save_turn()` – after every agent reply, MERGE into `chats` and insert the question + answer into `chat_messages` |
| | `_history_action()` – `POST /chat` with `{"action":"list"}` returns the last 50 chats with messages; `{"action":"delete","chat_id":...}` deletes one |
| `index.html` | `send()` also sends `chat_id` and `title`; on page load the sidebar is filled from the database; deleting a chat also deletes it in the database |

Design choices:
- **No new API Gateway routes** – history uses the existing `POST /chat` route with an `action` field.
- **Fail-safe** – if the config vars/wallet are missing or the DB is down, the bot still answers; saving is skipped and a warning is logged.
- History is **shared by all users** of the bot (the function does not know who is signed in).

Run it:

~~~bash
cd ~/WEB-FUNC
python3 ~/patch_history.py          # prints: patched OK, backups *.bak-<timestamp>
python3 -m py_compile web_func.py   # syntax check
~~~

<img width="900" alt="Patch applied and syntax checks" src="https://github.com/user-attachments/assets/c801a9b5-60cc-4306-bb83-1e2b456bcc08" />

New database helpers in `web_func.py`:

<img width="900" alt="Database helper code" src="https://github.com/user-attachments/assets/b99ef490-2b12-4a76-b9fd-6166e4fed7ed" />

Handler changes – history actions and saving each turn:

<img width="900" alt="Handler changes" src="https://github.com/user-attachments/assets/5fd9f5a8-ce21-4ccf-93c9-037be4bc125e" />

**Rollback:** `cp web_func.py.bak-<timestamp> web_func.py` (same for `index.html` and `requirements.txt`), then redeploy.

#### index.html changes
1. In `send()` send the chat id and title with every message:

~~~js
body: JSON.stringify({message: text, session_id: chat.sessionId, chat_id: chat.id, title: chat.title})
~~~

2. Just before `</body>` add this script – it loads history from the database and deletes it there too:

~~~html
<script>
// --- Chat history from Autonomous AI Database (server copy) ---
(function () {
  const post = (payload) => fetch(API_URL, {method: 'POST',
    headers: {'Content-Type': 'application/json'}, body: JSON.stringify(payload)});
  const origDelete = deleteChat;
  deleteChat = function (id) {
    const before = chats.length;
    origDelete(id);
    if (chats.length < before) post({action: 'delete', chat_id: id}).catch(() => {});
  };
  post({action: 'list'}).then(r => r.ok ? r.json() : null).then(d => {
    if (!d || !Array.isArray(d.chats) || !d.chats.length) return;
    const merged = new Map(chats.map(c => [c.id, c]));
    d.chats.forEach(s => {
      const l = merged.get(s.id);
      if (!l || s.messages.length > l.messages.length)
        merged.set(s.id, Object.assign({}, l || {}, s, {sessionId: (l && l.sessionId) || s.sessionId}));
    });
    chats = Array.from(merged.values()).sort((a, b) => b.updated - a.updated);
    saveChats(); renderList(); renderLog();
  }).catch(() => {});
})();
</script>
~~~

### Step 10 – Add the wallet to the function
1. Download the wallet (Step 4) and upload `Wallet_ChatRecordsDB.zip` to Cloud Shell (**Cloud Shell → Menu → Upload**).
2. Unzip it into the function folder:

~~~bash
unzip -o ~/Wallet_ChatRecordsDB.zip -d ~/WEB-FUNC/wallet
ls -1 ~/WEB-FUNC/wallet
~~~

> ⚠️ Never push the `wallet/` folder or passwords to GitHub.

### Step 11 – Set the function configuration
~~~bash
fn config app WEB-APP DB_USER AI_VECTOR_DB
fn config app WEB-APP DB_DSN chatrecordsdb_low
fn config app WEB-APP DB_PASSWORD '<vector-user-password>'
fn config app WEB-APP WALLET_PASSWORD '<wallet-password>'

# check (passwords masked)
fn list config app WEB-APP | awk 'NR==1{print;next} /PASSWORD/{print $1"   ********";next} {print}'
~~~

> Tip: run `clear` and `history -c` afterwards so the passwords are not left on screen or in shell history.

<img width="900" alt="Wallet files and WEB-APP configuration (secrets masked)" src="https://github.com/user-attachments/assets/fd23d181-dd20-408a-bfb9-5c2236d88136" />

**Optional – test the DB connection from Cloud Shell before deploying:**

~~~bash
pip3 install --user -q oracledb
DB_PASSWORD="$(fn get config app WEB-APP DB_PASSWORD)" \
WALLET_PASSWORD="$(fn get config app WEB-APP WALLET_PASSWORD)" python3 - <<'EOF'
import os, oracledb
w = os.path.expanduser('~/WEB-FUNC/wallet')
c = oracledb.connect(user='AI_VECTOR_DB', password=os.environ['DB_PASSWORD'], dsn='chatrecordsdb_low',
                     config_dir=w, wallet_location=w, wallet_password=os.environ['WALLET_PASSWORD'])
print('connected as', c.cursor().execute('select user from dual').fetchone()[0])
EOF
~~~

### Step 12 – Deploy

~~~bash
cd ~/WEB-FUNC
fn -v deploy --app WEB-APP
~~~

<img width="900" alt="Deploy succeeded - web-func 0.0.20" src="https://github.com/user-attachments/assets/ad6a399c-086a-431b-8531-1aaefce5e691" />

> Deploy failed? See [Troubleshooting](#troubleshooting) – "no space left on device" and OCIR "403" are the usual causes.

### Step 13 – Test
1. Open the chatbot. The footer now says **"Chat history is saved in Autonomous AI Database."** Click **+ New chat** and ask a question.

<img width="900" alt="Chatbot test message" src="https://github.com/user-attachments/assets/d3ec533b-171a-46d5-bbb7-fc221d82ea58" />

> The first answer after a deploy can take 1–2 minutes (function cold start + agent).

2. Check the rows (Database actions → SQL, or from Cloud Shell):

~~~sql
SELECT c.title, m.role, DBMS_LOB.SUBSTR(m.content, 80) content, m.created_at
FROM ai_vector_db.chat_messages m JOIN ai_vector_db.chats c ON c.chat_id = m.chat_id
ORDER BY m.created_at DESC;
~~~

<img width="1917" height="951" alt="Question and answer saved in CHATS and CHAT_MESSAGES" src="https://github.com/user-attachments/assets/f38cbe1b-580c-4cb6-8487-a00e8b70fb1e" />

3. The page reloads history from the database (`POST /chat {"action":"list"}`), so chats now also appear in another browser or after clearing the browser cache.
4. If nothing is saved, check **WEB-APP → web-func → Logs** for `chat history save failed`.

### Result
✅ Every question and answer of the multi-agent chatbot is stored in **Autonomous AI Database** (`ChatRecordsDB` → `AI_VECTOR_DB.CHATS` / `CHAT_MESSAGES`) and the sidebar loads it back in any browser.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `fn deploy` → `no space left on device` | Cloud Shell home (5 GB) full of old local build images | `docker system prune -af` (removes only local cached images; images in OCIR stay), then deploy again |
| `fn deploy` → `StatusCode: 403` pushing to `iad.ocir.io` | Docker not logged in to OCIR (login is lost when Cloud Shell restarts) | `docker login iad.ocir.io -u '<namespace>/<username>'` with an **Auth Token** as the password, then deploy again |
| First answer after a deploy takes 1–2 min | Function cold start + agent | Normal; later answers are faster |
| Chat works but nothing is saved | Missing config var / wallet, or DB stopped | Check **WEB-APP → web-func → Logs** for `chat history save failed`; check `fn list config app WEB-APP` and `ls ~/WEB-FUNC/wallet`; start the DB if stopped |
| Saving stops after a quiet week | Always Free DB auto-stops after **7 days** without activity | Database page → **More actions → Start** |
| Agent answer is an error message | The agent's own tool failed (not the history code) | Check the agent / tool function separately – the error answer is still saved |

## Clean-up and security
- Never commit the `wallet/` folder, the wallet zip or any password to GitHub.
- After setting passwords in Cloud Shell run `clear` and `history -c`; delete the zip: `rm ~/Wallet_ChatRecordsDB.zip`.
- History is **shared by all users** of the bot (the function does not know who is signed in).
- To roll back the function: `cp web_func.py.bak-<timestamp> web_func.py` (same for `index.html`, `requirements.txt`) and `fn deploy --app WEB-APP`.
- To remove everything: delete the Autonomous AI Database (Database page → **More actions → Terminate**) and remove the four DB config vars from WEB-APP.

---

## Codes
Full source of the deployed function (**web-func 0.0.20**). Click a file name to expand, then use the copy button. The same files are in the repo folder [`Autonomous-AI-Database-for-Chatbot-History/`](https://github.com/AnjaneeSingh2/agentic-ai-labs/tree/main/Autonomous-AI-Database-for-Chatbot-History) (see [Downloads](#downloads)).

<details>
<summary><b>web_func.py</b> – Function code – serves the page, calls the GenAI Agent, saves/loads chat history</summary>

~~~python
#!/usr/bin/env python3
"""
web_func.py
=======
OCI Function version of app.py. Same oci.generative_ai_agent_runtime calls
(create_session + chat), triggered by an HTTP request via API Gateway
instead of a Flask route.

POST body:  {"message": "...", "session_id": "<optional>"}
Response:   {"reply": "...", "citations": [...], "session_id": "..."}

Configuration (set as function config vars, see fn config below):
    AGENT_ENDPOINT_ID                 (required)
    OCI_GENAI_AGENT_SERVICE_ENDPOINT  (optional)

Auth: uses the Resource Principal signer (no ~/.oci/config needed). The
function's Dynamic Group must have a policy granting
"use generative-ai-agent-runtime-family" in the agent's compartment.

NOTE on sessions: Function containers are ephemeral and can be recycled
between invocations, so we don't rely on in-process state the way app.py
did. Instead, session_id is created on first message and handed back to
the caller, who must send it on every following message. This keeps the
same OCI-side multi-turn conversation working regardless of which
container instance handles a given request.
"""

import io
import json
import os

import oci
from fdk import response
from oci.generative_ai_agent_runtime import GenerativeAiAgentRuntimeClient
from oci.generative_ai_agent_runtime.models import ChatDetails, CreateSessionDetails

# ---------------------------------------------------------------------------
# Chat history in Autonomous AI Database (ChatRecordsDB, schema AI_VECTOR_DB)
# Config vars: DB_USER, DB_PASSWORD, DB_DSN (e.g. chatrecordsdb_low),
#              WALLET_PASSWORD. Wallet files go in ./wallet next to this file.
# If anything is missing or the DB is down, the chatbot still answers.
# ---------------------------------------------------------------------------
import logging
from datetime import timezone

try:
    import oracledb
    oracledb.defaults.fetch_lobs = False
except ImportError:
    oracledb = None

DB_USER = os.getenv("DB_USER")
DB_PASSWORD = os.getenv("DB_PASSWORD")
DB_DSN = os.getenv("DB_DSN")
WALLET_PASSWORD = os.getenv("WALLET_PASSWORD")
WALLET_DIR = os.path.join(os.path.dirname(__file__), "wallet")
_pool = None
_log = logging.getLogger()


def _get_pool():
    global _pool
    if _pool is None:
        if not (oracledb and DB_USER and DB_PASSWORD and DB_DSN):
            return None
        kw = {}
        if os.path.isdir(WALLET_DIR):
            kw = dict(config_dir=WALLET_DIR, wallet_location=WALLET_DIR,
                      wallet_password=WALLET_PASSWORD)
        _pool = oracledb.create_pool(user=DB_USER, password=DB_PASSWORD, dsn=DB_DSN,
                                     min=0, max=2, increment=1, **kw)
    return _pool


def _save_turn(chat_id, title, session_id, question, answer, citations):
    if not chat_id:
        return
    try:
        pool = _get_pool()
        if not pool:
            return
        with pool.acquire() as c, c.cursor() as cur:
            cur.execute(
                """MERGE INTO chats t USING (SELECT :cid id FROM dual) s ON (t.chat_id = s.id)
                   WHEN MATCHED THEN UPDATE SET agent_session_id = :sid, updated_at = SYSTIMESTAMP
                   WHEN NOT MATCHED THEN INSERT (chat_id, title, agent_session_id)
                        VALUES (:cid, :title, :sid)""",
                dict(cid=chat_id, sid=session_id, title=(title or question)[:500]))
            cur.setinputsizes(None, None, oracledb.DB_TYPE_CLOB, None)
            cur.executemany(
                "INSERT INTO chat_messages (chat_id, role, content, citations) VALUES (:1, :2, :3, :4)",
                [[chat_id, "you", question, None],
                 [chat_id, "agent", answer, json.dumps(citations or [])]])
            c.commit()
    except Exception as e:  # never break the chat because of history
        _log.warning("chat history save failed: %s", e)


def _ms(ts):
    return int(ts.replace(tzinfo=timezone.utc).timestamp() * 1000) if ts else 0


def _history_action(ctx, body):
    action = body.get("action")
    try:
        pool = _get_pool()
        if not pool:
            return _json_response(ctx, 200, {"chats": [], "history": "disabled"})
        with pool.acquire() as c, c.cursor() as cur:
            if action == "delete":
                cur.execute("DELETE FROM chats WHERE chat_id = :1", [body.get("chat_id")])
                c.commit()
                return _json_response(ctx, 200, {"deleted": body.get("chat_id")})
            cur.execute("""SELECT chat_id, title, agent_session_id, updated_at FROM chats
                           ORDER BY updated_at DESC FETCH FIRST 50 ROWS ONLY""")
            chats, order = {}, []
            for cid, title, sid, upd in cur:
                chats[cid] = {"id": cid, "title": title, "sessionId": sid,
                              "updated": _ms(upd), "messages": []}
                order.append(cid)
            if order:
                binds = ",".join(":%d" % (i + 1) for i in range(len(order)))
                cur.execute("SELECT chat_id, role, content, citations FROM chat_messages "
                            "WHERE chat_id IN (%s) ORDER BY created_at, msg_id" % binds, order)
                for cid, role, content, cits in cur:
                    if isinstance(cits, str):
                        cits = json.loads(cits)
                    chats[cid]["messages"].append(
                        {"who": role, "text": content or "", "citations": cits or []})
            return _json_response(ctx, 200, {"chats": [chats[i] for i in order]})
    except Exception as e:
        _log.warning("chat history read failed: %s", e)
        return _json_response(ctx, 200, {"chats": [], "history": "error"})


AGENT_ENDPOINT_ID = os.getenv("AGENT_ENDPOINT_ID", "")
SERVICE_ENDPOINT = os.getenv("OCI_GENAI_AGENT_SERVICE_ENDPOINT")

# Reused across warm invocations of the same container (best-effort cache,
# not relied on for correctness -- session_id round-trips through the client).
_client = None


def _get_client() -> GenerativeAiAgentRuntimeClient:
    global _client
    if _client is None:
        signer = oci.auth.signers.get_resource_principals_signer()
        kwargs = {"retry_strategy": oci.retry.DEFAULT_RETRY_STRATEGY}
        if SERVICE_ENDPOINT:
            kwargs["service_endpoint"] = SERVICE_ENDPOINT
        _client = GenerativeAiAgentRuntimeClient(config={}, signer=signer, **kwargs)
    return _client


def _create_session(client: GenerativeAiAgentRuntimeClient) -> str:
    try:
        details = CreateSessionDetails(
            display_name="web-session",
            idle_timeout_in_seconds=3600,
        )
    except TypeError:
        details = CreateSessionDetails(display_name="web-session")
    session = client.create_session(
        create_session_details=details,
        agent_endpoint_id=AGENT_ENDPOINT_ID,
    )
    return session.data.id


def _extract_text_and_citations(message_content):
    text = getattr(message_content, "text", None)
    if text is None:
        text = str(message_content)
    citations = getattr(message_content, "citations", None) or []
    formatted = []
    for c in citations:
        source_title = getattr(c, "source_title", None) or getattr(c, "title", None) or "unknown"
        source_location = getattr(c, "source_location", None)
        url = getattr(source_location, "url", None) if source_location else None
        formatted.append({"title": source_title, "url": url})
    return text, formatted


CORS_HEADERS = {
    "Access-Control-Allow-Origin": "*",  # tighten to your actual page's origin in production
    "Access-Control-Allow-Methods": "POST, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type",
}


def _json_response(ctx, status_code, payload):
    return response.Response(
        ctx,
        status_code=status_code,
        response_data=json.dumps(payload),
        headers={"Content-Type": "application/json", **CORS_HEADERS},
    )


_INDEX_HTML_PATH = os.path.join(os.path.dirname(__file__), "index.html")
_index_html_cache = None


def _load_index_html():
    global _index_html_cache
    if _index_html_cache is None:
        with open(_INDEX_HTML_PATH, "r", encoding="utf-8") as f:
            _index_html_cache = f.read()
    return _index_html_cache


def handler(ctx, data: io.BytesIO = None):
    method = ctx.Method()
    path = ctx.RequestURL() or "/"

    # Browser preflight for cross-origin POST with a JSON body.
    if method == "OPTIONS":
        return response.Response(ctx, status_code=204, response_data="", headers=CORS_HEADERS)

    # Serve the page itself.
    if method == "GET" and (path.endswith("/") or path.endswith("/index.html")):
        try:
            html = _load_index_html()
        except FileNotFoundError:
            return _json_response(ctx, 500, {"error": "index.html not found in function package."})
        return response.Response(
            ctx,
            status_code=200,
            response_data=html,
            headers={"Content-Type": "text/html", **CORS_HEADERS},
        )

    # Everything past this point is the chat API and expects POST.
    if method != "POST":
        return _json_response(ctx, 404, {"error": "not found"})

    if not AGENT_ENDPOINT_ID:
        return _json_response(ctx, 500, {"error": "AGENT_ENDPOINT_ID is not set on the function."})

    try:
        raw = data.getvalue() if data else b""
        body = json.loads(raw) if raw else {}
    except Exception:
        body = {}

    question = (body.get("message") or "").strip()
    session_id = body.get("session_id")
    chat_id = body.get("chat_id")
    if body.get("action") in ("list", "delete"):
        return _history_action(ctx, body)

    if not question:
        return _json_response(ctx, 400, {"error": "Empty message."})

    try:
        client = _get_client()

        if not session_id:
            session_id = _create_session(client)

        chat_response = client.chat(
            agent_endpoint_id=AGENT_ENDPOINT_ID,
            chat_details=ChatDetails(
                user_message=question,
                session_id=session_id,
                should_stream=False,
            ),
        )
        text, citations = _extract_text_and_citations(chat_response.data.message.content)
        _save_turn(chat_id, body.get("title"), session_id, question, text, citations)
        return _json_response(ctx, 200, {"reply": text, "citations": citations, "session_id": session_id})

    except oci.exceptions.ServiceError as e:
        # Session likely died (idle timeout / invalid) -- tell the client to
        # drop it so the *next* request creates a fresh one, since we can't
        # retry transparently without knowing whether the message was applied.
        return _json_response(
            ctx,
            502,
            {
                "error": f"OCI service error ({e.status} {e.code}): {e.message}",
                "session_expired": e.status in (400, 404),
            },
        )
    except oci.exceptions.RequestException as e:
        return _json_response(ctx, 502, {"error": f"Network/request error: {e}"})
~~~

</details>

<details>
<summary><b>requirements.txt</b> – Python packages</summary>

~~~text
--index-url https://pypi.org/simple
fdk
oci>=2.126.0
oracledb
~~~

</details>

<details>
<summary><b>func.yaml</b> – fn function definition</summary>

~~~yaml
schema_version: 20180708
name: web-func
version: 0.0.20
runtime: python
build_image: fnproject/python:3.12-dev
run_image: fnproject/python:3.12
entrypoint: /python/bin/fdk /function/web_func.py handler
memory: 256
timeout: 120
~~~

</details>
