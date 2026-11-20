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

## Next: connect the chatbot (OCI Function)
1. Unzip the wallet into the function folder, e.g. `wallet/` (next to `func.py`).
2. Add `oracledb` to `requirements.txt`.
3. Functions → your application → **Configuration**, add:

| Key | Value |
|---|---|
| DB_USER | AI_VECTOR_DB |
| DB_PASSWORD | *(vector user password – better: OCI Vault secret)* |
| DB_DSN | chatrecordsdb_low |
| WALLET_PASSWORD | *(wallet password from Step 4)* |

4. Create the pool once, outside the handler:

~~~python
import os, json, oracledb

WALLET_DIR = os.path.join(os.path.dirname(__file__), "wallet")
pool = oracledb.create_pool(
    user=os.environ["DB_USER"], password=os.environ["DB_PASSWORD"],
    dsn=os.environ["DB_DSN"], config_dir=WALLET_DIR,
    wallet_location=WALLET_DIR, wallet_password=os.environ["WALLET_PASSWORD"],
    min=0, max=2, increment=1)

def save_turn(chat_id, user_email, title, agent_session_id, question, answer, citations):
    with pool.acquire() as c, c.cursor() as cur:
        cur.execute("""MERGE INTO chats t USING (SELECT :1 id FROM dual) s ON (t.chat_id = s.id)
                       WHEN MATCHED THEN UPDATE SET agent_session_id = :2, updated_at = SYSTIMESTAMP
                       WHEN NOT MATCHED THEN INSERT (chat_id, user_email, title, agent_session_id)
                            VALUES (:1, :3, :4, :2)""",
                    [chat_id, agent_session_id, user_email, title])
        cur.setinputsizes(None, None, oracledb.DB_TYPE_CLOB, None)
        cur.executemany("INSERT INTO chat_messages (chat_id, role, content, citations) VALUES (:1, :2, :3, :4)",
                        [[chat_id, "you", question, None],
                         [chat_id, "agent", answer, json.dumps(citations or [])]])
        c.commit()
~~~

5. In the web page's `send()`, also send `chat_id: chat.id`, then call `save_turn(...)` after the agent replies.
6. Increase the function timeout (60–120 s) and memory (≥ 256 MB), redeploy with `fn deploy`, chat once, and check:

~~~sql
SELECT * FROM ai_vector_db.chat_messages ORDER BY created_at DESC;
~~~
