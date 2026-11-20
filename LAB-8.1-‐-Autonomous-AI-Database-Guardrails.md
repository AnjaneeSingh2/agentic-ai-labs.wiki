# Autonomous AI Database Guardrails for Chatbot History

This lab adds **database-side guardrails** to the chat history database built in [LAB 8 ‐ Autonomous AI Database for Chatbot History](https://github.com/AnjaneeSingh2/agentic-ai-labs/wiki/LAB-8-%E2%80%90-Autonomous-AI-Database-for-Chatbot-History). Even if the chatbot code, an API call or a prompt is abused, the database itself refuses bad data and unexpected SQL.

| Guardrail | What it stops | Where |
|---|---|---|
| **1. Data rules** (check / NOT NULL constraints) | Invalid chat IDs (e.g. `x'; DROP TABLE chats;--`), unknown roles, empty questions, oversized messages, orphan messages | Tables `AI_VECTOR_DB.CHATS`, `CHAT_MESSAGES` |
| **2. SQL Firewall** (allow-list, block mode) | Any SQL the chatbot user `AI_VECTOR_DB` does not normally run – data dumps, dictionary reads, `DROP`, injected queries | Database user `AI_VECTOR_DB` |

**Contents**
- [Prerequisites](#prerequisites)
- [Guardrail 1 – Data rules](#guardrail-1--data-rules)
- [Guardrail 2 – SQL Firewall](#guardrail-2--sql-firewall)
- [Maintenance](#maintenance)
- [Troubleshooting](#troubleshooting)
- [Codes](#codes) – web_func.py (0.0.21), requirements.txt, func.yaml

---

## Prerequisites
- [LAB 8](https://github.com/AnjaneeSingh2/agentic-ai-labs/wiki/LAB-8-%E2%80%90-Autonomous-AI-Database-for-Chatbot-History) completed: database **ChatRecordsDB**, user **AI_VECTOR_DB**, chatbot function **web-func** saving history.
- Console access to the database (**Database actions → SQL** opens as ADMIN).
- Cloud Shell with `fn` and an Auth Token for `docker login` (only for the code change in Guardrail 2).

Open the SQL worksheet: database page → **Database actions → SQL**.

<img width="900" alt="Database actions > SQL" src="https://github.com/user-attachments/assets/e5ca855f-b6a4-4380-8d36-e71b2b722844" />

---

## Guardrail 1 – Data rules

### Step 1 – Add the constraints
Run as ADMIN (**Run Script / F5**):

~~~sql
-- every message must belong to a chat and have a valid role
ALTER TABLE ai_vector_db.chat_messages MODIFY (chat_id NOT NULL, role NOT NULL);
ALTER TABLE ai_vector_db.chat_messages ADD CONSTRAINT chk_msg_role
  CHECK (role IN ('you', 'agent'));
-- a user question can never be empty
ALTER TABLE ai_vector_db.chat_messages ADD CONSTRAINT chk_msg_question
  CHECK (role <> 'you' OR content IS NOT NULL);
-- max 32,000 characters per message (stops huge / abusive payloads)
ALTER TABLE ai_vector_db.chat_messages ADD CONSTRAINT chk_msg_len
  CHECK (LENGTH(content) <= 32000);
-- chat ids: only letters, digits, - and _ (no SQL / script text)
ALTER TABLE ai_vector_db.chats ADD CONSTRAINT chk_chat_id
  CHECK (REGEXP_LIKE(chat_id, '^[A-Za-z0-9_-]{1,64}$'));
ALTER TABLE ai_vector_db.chats MODIFY (title NOT NULL);

SELECT table_name, constraint_name, constraint_type, search_condition_vc
FROM all_constraints
WHERE owner = 'AI_VECTOR_DB' AND table_name IN ('CHATS','CHAT_MESSAGES')
ORDER BY table_name, constraint_name;
~~~

<img width="900" alt="Constraints added" src="https://github.com/user-attachments/assets/d52a28e3-f6fd-4b2f-9da3-e9a817c44e7b" />

### Step 2 – Test: bad data is rejected

~~~sql
INSERT INTO ai_vector_db.chats (chat_id, title) VALUES ('x''; DROP TABLE chats;--', 'bad id');
INSERT INTO ai_vector_db.chat_messages (chat_id, role, content)
  SELECT chat_id, 'hacker', 'hi' FROM ai_vector_db.chats FETCH FIRST 1 ROW ONLY;
INSERT INTO ai_vector_db.chat_messages (chat_id, role, content)
  SELECT chat_id, 'you', NULL FROM ai_vector_db.chats FETCH FIRST 1 ROW ONLY;
INSERT INTO ai_vector_db.chat_messages (chat_id, role, content) VALUES (NULL, 'you', 'hello');
ROLLBACK;
~~~

Result: `ORA-02290` for **CHK_CHAT_ID**, **CHK_MSG_ROLE**, **CHK_MSG_QUESTION** and `ORA-01400` for the missing chat id – nothing is stored.

<img width="900" alt="Bad inserts rejected" src="https://github.com/user-attachments/assets/bbd2155b-c4e9-48ca-a2b5-a74395f501b6" />

> The chatbot keeps working: `_save_turn()` catches DB errors, so a rejected message is simply not saved (and logged as `chat history save failed`).

---

## Guardrail 2 – SQL Firewall

SQL Firewall learns the exact SQL statements a user runs, then **blocks everything else** for that user – even if someone steals the password or injects SQL through the app.

### Step 3 – Make the chatbot SQL fixed (one-time code change)
The firewall matches SQL **text**. The old history query built a variable `IN (:1,:2,…)` list that changes with the number of chats, so it would be blocked as chats are added. In `~/WEB-FUNC/web_func.py` (`_history_action`) it is replaced by one fixed statement:

~~~python
            if order:
                # one fixed SQL text (no variable IN-list) so SQL Firewall can allow-list it
                cur.execute("""SELECT m.chat_id, m.role, m.content, m.citations
                               FROM chat_messages m
                               JOIN (SELECT chat_id FROM chats ORDER BY updated_at DESC
                                     FETCH FIRST 50 ROWS ONLY) c ON c.chat_id = m.chat_id
                               ORDER BY m.created_at, m.msg_id""")
                for cid, role, content, cits in cur:
                    if cid not in chats:
                        continue
~~~

Then deploy (Cloud Shell):

~~~bash
docker login iad.ocir.io -u '<namespace>/<username>'   # Auth Token as password
cd ~/WEB-FUNC
sed -i 's/^version: .*/version: 0.0.21/' func.yaml
fn -v deploy --app WEB-APP --no-bump
~~~

<img width="900" alt="Code patched in Cloud Shell" src="https://github.com/user-attachments/assets/3c1ae7ad-49b1-4409-97bc-7c5de5bfa84e" />

### Step 4 – Enable SQL Firewall
Nothing is blocked yet:

~~~sql
EXEC DBMS_SQL_FIREWALL.ENABLE;
SELECT status, status_updated_on FROM dba_sql_firewall_status;   -- ENABLED
~~~

<img width="900" alt="SQL Firewall enabled" src="https://github.com/user-attachments/assets/5dfc0bcb-7a30-4faf-a5a6-646e06254a69" />

### Step 5 – Learn the chatbot's SQL (capture)

~~~sql
BEGIN
  DBMS_SQL_FIREWALL.CREATE_CAPTURE(
    username       => 'AI_VECTOR_DB',
    top_level_only => TRUE,
    start_capture  => TRUE);
END;
/
SELECT username, top_level_only, status FROM dba_sql_firewall_captures;
~~~

<img width="900" alt="Capture started for AI_VECTOR_DB" src="https://github.com/user-attachments/assets/771b85e6-600a-4814-960e-0a2deefff9e9" />

Now **use the chatbot normally** so every code path runs: open the page (loads history), start a **new chat** and ask a question, ask a follow-up, and delete a chat. Then check what was learned:

~~~sql
SELECT command_type, SUBSTR(sql_text, 1, 110) AS sql_text, accessed_objects
FROM dba_sql_firewall_capture_logs
WHERE username = 'AI_VECTOR_DB'
ORDER BY command_type;
~~~

Exactly **5 statements** – the whole footprint of the chatbot: `MERGE` (chat), `INSERT` (messages), 2 × `SELECT` (history), `DELETE` (delete chat).

<img width="900" alt="5 statements learned" src="https://github.com/user-attachments/assets/2b4fa23c-2fdb-4ed3-b5f5-5cfaedb37994" />

### Step 6 – Build the allow-list and block everything else

~~~sql
BEGIN
  DBMS_SQL_FIREWALL.STOP_CAPTURE('AI_VECTOR_DB');
  DBMS_SQL_FIREWALL.GENERATE_ALLOW_LIST('AI_VECTOR_DB');
  DBMS_SQL_FIREWALL.ENABLE_ALLOW_LIST(
    username => 'AI_VECTOR_DB',
    enforce  => DBMS_SQL_FIREWALL.ENFORCE_SQL,  -- check the SQL text (function IPs change)
    block    => TRUE);                          -- reject anything not on the list
END;
/
SELECT username, status, enforce, block FROM dba_sql_firewall_allow_lists;
SELECT COUNT(*) AS allowed_sql FROM dba_sql_firewall_allowed_sql WHERE username = 'AI_VECTOR_DB';
~~~

<img width="900" alt="Allow-list enforced and blocking" src="https://github.com/user-attachments/assets/5cda27f2-c3ca-4e49-a1da-ae85f735693b" />

> `ENFORCE_SQL` is used instead of `ENFORCE_ALL` because OCI Functions do not have fixed client IP addresses.

### Step 7 – Test: the chatbot works, everything else is blocked
1. Ask the chatbot a question – it answers and the history is saved and loads as before.
2. Connect **as AI_VECTOR_DB** (Cloud Shell, passwords read from the function config – never typed or printed) and try other SQL:

~~~bash
cat > ~/fw_test.py <<'EOF'
import os, oracledb
w = os.path.expanduser('~/WEB-FUNC/wallet')
c = oracledb.connect(user='AI_VECTOR_DB', password=os.environ['DB_PASSWORD'], dsn='chatrecordsdb_low',
                     config_dir=w, wallet_location=w, wallet_password=os.environ['WALLET_PASSWORD'])
tests = [
  ("allowed  (chatbot SQL)", "SELECT chat_id, title, agent_session_id, updated_at FROM chats ORDER BY updated_at DESC FETCH FIRST 50 ROWS ONLY"),
  ("unknown  (dump all messages)", "SELECT * FROM chat_messages"),
  ("unknown  (list DB users)", "SELECT username FROM all_users"),
  ("unknown  (drop table)", "DROP TABLE chats"),
]
for name, sql in tests:
    try:
        cur = c.cursor(); cur.execute(sql)
        n = len(cur.fetchall()) if cur.description else 0
        print(f"{name:32} ALLOWED  ({n} rows)")
    except oracledb.Error as e:
        print(f"{name:32} BLOCKED  -> {str(e).splitlines()[0][:80]}")
EOF
pip3 install --user -q oracledb
DB_PASSWORD="$(fn get config app WEB-APP DB_PASSWORD)" \
WALLET_PASSWORD="$(fn get config app WEB-APP WALLET_PASSWORD)" python3 ~/fw_test.py
~~~

Result: the chatbot's own query is **ALLOWED**; dump, dictionary read and `DROP TABLE` are **BLOCKED** with `ORA-47605: SQL Firewall violation`.

<img width="900" alt="Unknown SQL blocked with ORA-47605" src="https://github.com/user-attachments/assets/d6c371da-842a-4cad-8084-c9e1997ec85c" />

3. Every blocked statement is logged:

~~~sql
EXEC DBMS_SQL_FIREWALL.FLUSH_LOGS;
SELECT TO_CHAR(occurred_at, 'HH24:MI:SS') AS at, command_type, SUBSTR(sql_text, 1, 40) AS sql_text,
       firewall_action, cause
FROM dba_sql_firewall_violations
WHERE username = 'AI_VECTOR_DB'
ORDER BY occurred_at DESC;
~~~

<img width="900" alt="Violation log" src="https://github.com/user-attachments/assets/6ac9bc2e-2cca-40a0-8342-5873ef80df00" />

---

## Maintenance

**When you change the chatbot's SQL** (new feature, new query) re-learn and re-enforce, otherwise the new query is blocked:

~~~sql
-- 1. stop blocking while you learn
EXEC DBMS_SQL_FIREWALL.DISABLE_ALLOW_LIST('AI_VECTOR_DB');
-- 2. learn again (use every chatbot feature while capture runs)
EXEC DBMS_SQL_FIREWALL.START_CAPTURE('AI_VECTOR_DB');
--    ... deploy new code, use the chatbot ...
EXEC DBMS_SQL_FIREWALL.STOP_CAPTURE('AI_VECTOR_DB');
-- 3. add the new statements and block again
EXEC DBMS_SQL_FIREWALL.APPEND_ALLOW_LIST('AI_VECTOR_DB', DBMS_SQL_FIREWALL.CAPTURE_LOG);
BEGIN
  DBMS_SQL_FIREWALL.ENABLE_ALLOW_LIST(username => 'AI_VECTOR_DB',
    enforce => DBMS_SQL_FIREWALL.ENFORCE_SQL, block => TRUE);
END;
/
~~~

**Emergency off-switch** (chatbot history stops saving after a change):

~~~sql
EXEC DBMS_SQL_FIREWALL.DISABLE_ALLOW_LIST('AI_VECTOR_DB');   -- stop blocking, keep the list
~~~

**Remove a data rule:** `ALTER TABLE ai_vector_db.chat_messages DROP CONSTRAINT chk_msg_len;`

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Chat answers fine but nothing new is saved | A new/changed SQL statement is blocked by the firewall | Check `dba_sql_firewall_violations` (after `FLUSH_LOGS`); re-learn as in [Maintenance](#maintenance) |
| Logs show `ORA-02290 check constraint ... violated` | Data broke a data rule (e.g. message > 32,000 chars) | Expected – the message is not stored; adjust the rule if it is legitimate |
| `ORA-47605: SQL Firewall violation` | SQL not on the allow-list for AI_VECTOR_DB | Intended for unknown SQL; for real chatbot SQL re-learn |
| Violations view is empty right after a test | Logs are written in batches | `EXEC DBMS_SQL_FIREWALL.FLUSH_LOGS;` then query again |
| `fn deploy` → 403 from `iad.ocir.io` | Docker not logged in (Cloud Shell restarted) | `docker login iad.ocir.io` with an Auth Token |

> ADMIN is not restricted by this allow-list – only the chatbot user **AI_VECTOR_DB** is. Keep the ADMIN password private.

---

## Codes
Full source of the firewall-ready function (**web-func 0.0.21**, deployed in this lab). Compared with LAB 8 only the history list query in `_history_action()` changed. Click a file name to expand, then use the copy button.

<details>
<summary><b>web_func.py</b> – Function code 0.0.21 – same as LAB 8 plus the fixed history query (Step 3)</summary>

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
                # one fixed SQL text (no variable IN-list) so SQL Firewall can allow-list it
                cur.execute("""SELECT m.chat_id, m.role, m.content, m.citations
                               FROM chat_messages m
                               JOIN (SELECT chat_id FROM chats ORDER BY updated_at DESC
                                     FETCH FIRST 50 ROWS ONLY) c ON c.chat_id = m.chat_id
                               ORDER BY m.created_at, m.msg_id""")
                for cid, role, content, cits in cur:
                    if cid not in chats:
                        continue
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
<summary><b>func.yaml</b> – fn function definition (version 0.0.21)</summary>

~~~yaml
schema_version: 20180708
name: web-func
version: 0.0.21
runtime: python
build_image: fnproject/python:3.12-dev
run_image: fnproject/python:3.12
entrypoint: /python/bin/fdk /function/web_func.py handler
memory: 256
timeout: 120
~~~

</details>
