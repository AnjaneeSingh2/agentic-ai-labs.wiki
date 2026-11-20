# Create an Autonomous AI Database to store chatbot history

This lab creates an **Always Free Autonomous AI Database** in OCI and prepares two tables that store the multi-agent chatbot's chat history (instead of the browser's localStorage).

| Item | Value used in this lab |
|---|---|
| Region | US East (Ashburn) |
| Compartment | Hub_Compute_And_Storage_Compartment |
| Display name | Chat_Analytics_Database |
| Database name | ChatRecordsDB |
| Workload type | Vector Database |
| Deployment | Always Free, version 26ai |
| App (vector) user | AI_VECTOR_DB |
| Network | Secure access from everywhere + mutual TLS (wallet) |

---

## Step 1 – Open Autonomous AI Database
Navigation menu (☰) → **Oracle AI Database** → **Autonomous AI Database**.

<img width="900" alt="Menu: Oracle AI Database > Autonomous AI Database" src="https://github.com/user-attachments/assets/692b0cd7-12c7-4a94-bbe3-ebb4e0faf43b" />

Select your compartment and click **Create Autonomous AI Database**.

<img width="900" alt="Create Autonomous AI Database button" src="https://github.com/user-attachments/assets/d4a67083-cf93-4a31-8679-362ff5ca3e52" />

## Step 2 – Fill in the create form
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

## Step 3 – Verify the database
<img width="900" alt="Database Available" src="https://github.com/user-attachments/assets/59fa4ca1-e5af-45fc-930f-42ed6e8758e8" />

Scroll to **Network**: *Mutual TLS (mTLS) authentication = Required*, *Access type = Allow secure access from everywhere*.

<img width="900" alt="Network section" src="https://github.com/user-attachments/assets/031e2b82-e601-4796-8083-8ce83219a84c" />

## Step 4 – Download the wallet (needed by the chatbot function)
**Database connection** → Wallet type **Instance wallet** → **Download wallet** → set a wallet password → save `Wallet_ChatRecordsDB.zip`.

<img width="900" alt="Database connection - Download wallet" src="https://github.com/user-attachments/assets/c8e26d68-285e-4628-b4b9-2a3f69c74b70" />

The TNS names to use are `chatrecordsdb_low` (recommended for apps), `_medium`, `_high`.

> ⚠️ Never commit the wallet zip/folder or passwords to GitHub. Add `wallet/` to `.gitignore`.

## Step 5 – Open the SQL worksheet
**Database actions** → **SQL** (opens signed in as ADMIN).

<img width="900" alt="Database actions > SQL" src="https://github.com/user-attachments/assets/cf014ac9-fe76-48f6-961e-074ff23cf4ff" />

<img width="900" alt="SQL worksheet" src="https://github.com/user-attachments/assets/e6db06ba-25e3-4faf-84aa-261d0dffa5f6" />

## Step 6 – Create the chat history tables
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

## Step 7 – Test insert and read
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

**Problems we hit (and the fixes):**

| Error during `fn deploy` | Cause | Fix |
|---|---|---|
| `processing tar file ... no space left on device` | Cloud Shell home (5 GB) was full of old local build images | `docker system prune -af` (removes only local cached images – the images in OCIR are not touched), then deploy again |
| `StatusCode: 403` while pushing to `iad.ocir.io` | Docker was not logged in to OCIR (the login is lost when Cloud Shell restarts) | `docker login iad.ocir.io -u '<namespace>/<username>'` with an **Auth Token** as password (Profile → Auth tokens → Generate token), then deploy again |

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

<img width="900" alt="Question and answer saved in CHATS and CHAT_MESSAGES" src="https://github.com/user-attachments/assets/0f0d409d-5344-49a1-b9c8-b04d1d74dfc6" />

3. The page reloads history from the database (`POST /chat {"action":"list"}`), so chats now also appear in another browser or after clearing the browser cache.
4. If nothing is saved, check **WEB-APP → web-func → Logs** for `chat history save failed`.

### Result
✅ Every question and answer of the multi-agent chatbot is stored in **Autonomous AI Database (ChatRecordsDB → AI_VECTOR_DB.CHATS / CHAT_MESSAGES)**.
