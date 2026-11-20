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
