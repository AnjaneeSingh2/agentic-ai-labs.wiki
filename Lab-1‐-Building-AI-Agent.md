Here's the complete build, consolidated into one clear reference — everything from IAM through the LLM summary layer, in the order you'd actually run it in Cloud Shell.

## Overview: What You're Building

An agent that:

1. Detects changes in OCI compute instances, block volumes, and configurations
2. Diffs current state against the last known state
3. Summarizes the changes using an LLM (OCI Generative AI)
4. Stores both raw snapshots and LLM summaries in Object Storage

Step 1 — Environment Setup (Cloud Shell)

```
export COMPARTMENT_ID=$(oci iam compartment list --query "data[0].id" --raw-output)
export NAMESPACE=$(oci os ns get --raw-output)
export BUCKET_NAME="agent-change-log"
```
<img width="958" height="251" alt="image" src="https://github.com/user-attachments/assets/3b883879-6095-42cb-82fe-b3b0a6fd1e03" />

```
mkdir -p ~/oci-agent && cd ~/oci-agent
```
<img width="413" height="49" alt="image" src="https://github.com/user-attachments/assets/5ac61514-a498-4bf6-a372-562f82a03325" />

Cloud Shell is already authenticated as your user — no API keys needed.

Step 2 — Storage Layer

Why does the agent need a bucket?
Our agent performs change detection by comparing:

* Current OCI state (instances, volumes, configurations)
* Previous OCI state (last snapshot)

Without storing previous snapshots somewhere, the agent has nothing to compare against.

```
oci os bucket create --compartment-id $COMPARTMENT_ID --name $BUCKET_NAME
```
<img width="776" height="355" alt="image" src="https://github.com/user-attachments/assets/45296733-23c7-4da6-91f1-ec5ec3e9665d" />

This bucket holds:

* latest_snapshot.json — most recent full state

   Purpose: Current baseline state

   * Contains the most recent complete inventory of OCI resources.
   * Used as the reference when the agent runs again.
   * Avoids searching through historical files to find the latest state.

* snapshots/<timestamp>.json — historical snapshots

Benefits:

         * Audit trail of infrastructure changes
         * Ability to investigate when a change occurred
         * Recovery of previous configurations
         * Compliance and operational reporting
         * Instead of keeping only the newest snapshot, you preserve the full history.

* summaries/<timestamp>.txt — LLM-generated change summaries

Benefits:

        * Quickly understand changes without reading raw JSON
        * Suitable for emails, tickets, dashboards, or audits
        * Easier for operations teams and managers to review      

Step 3 — Access Control (read-only agent identity, optional but recommended)

```
oci iam user create --name agent-readonly-user --description "Read-only monitoring agent"
oci iam group create --name agent-readonly-grp --description "Read-only group for change agent"
oci iam group add-user --group-id <group-ocid> --user-id <user-ocid>
```
Policy statement (apply via Console → Identity → Policies, or oci iam policy create):

```
Allow group agent-readonly-grp to inspect all-resources in compartment <compartment-name>
Allow group agent-readonly-grp to manage objects in compartment <compartment-name> where target.bucket.name='agent-change-log'
```

<img width="956" height="446" alt="image" src="https://github.com/user-attachments/assets/73a43181-8529-44fd-8ba5-4bb31ef6cda1" />
<img width="761" height="421" alt="image" src="https://github.com/user-attachments/assets/df978478-ec8e-4676-b2a0-2a898967e728" />

Step 4 — Snapshot + Diff Script

```
import oci, json, datetime

config = oci.config.from_file()
compute = oci.core.ComputeClient(config)
blockstorage = oci.core.BlockstorageClient(config)
object_storage = oci.object_storage.ObjectStorageClient(config)

compartment_id = config.get("tenancy")
namespace = object_storage.get_namespace().data
bucket = "agent-change-log"

instances = compute.list_instances(compartment_id=compartment_id).data
volumes = blockstorage.list_volumes(compartment_id=compartment_id).data

snapshot = {
    "timestamp": datetime.datetime.utcnow().isoformat(),
    "instances": [{"id": i.id, "name": i.display_name, "shape": i.shape, "state": i.lifecycle_state} for i in instances],
    "volumes": [{"id": v.id, "name": v.display_name, "size_gb": v.size_in_gbs, "state": v.lifecycle_state} for v in volumes],
}

try:
    prev_obj = object_storage.get_object(namespace, bucket, "latest_snapshot.json")
    previous = json.loads(prev_obj.data.text)
except Exception:
    previous = None

diff = {"new_or_changed": [], "removed": []}
if previous:
    prev_ids = {i["id"]: i for i in previous["instances"] + previous["volumes"]}
    curr_ids = {i["id"]: i for i in snapshot["instances"] + snapshot["volumes"]}
    for rid, item in curr_ids.items():
        if rid not in prev_ids or prev_ids[rid] != item:
            diff["new_or_changed"].append(item)
    for rid in prev_ids:
        if rid not in curr_ids:
            diff["removed"].append(prev_ids[rid])

object_storage.put_object(namespace, bucket, "latest_snapshot.json", json.dumps(snapshot).encode())
object_storage.put_object(namespace, bucket, f"snapshots/{snapshot['timestamp']}.json", json.dumps(snapshot).encode())

with open("last_diff.json", "w") as f:
    json.dump(diff, f)

print(json.dumps(diff, indent=2))
```
<img width="582" height="350" alt="image" src="https://github.com/user-attachments/assets/66e629f6-e267-4d23-9ea6-b5fd67f34af9" />
<img width="604" height="233" alt="image" src="https://github.com/user-attachments/assets/c753c1cb-5341-4203-aa30-2b9571aa9693" />

It queries OCI and captures:

Compute instances
Block volumes
Their attributes (name, shape, state, size, etc.)

Step 5 — LLM Summary Script

Check available models first

```
oci generative-ai model list --compartment-id $COMPARTMENT_ID --query "data[].{name:\"display-name\", id:id}" --output table
```
``~/oci-agent/summarize.py:``

```
import oci, json

config = oci.config.from_file()
compartment_id = config.get("tenancy")

with open("last_diff.json") as f:
    diff = json.load(f)

if not diff["new_or_changed"] and not diff["removed"]:
    print("No changes detected.")
    with open("summary.txt", "w") as f:
        f.write("No changes detected.")
    exit()

client = oci.generative_ai_inference.GenerativeAiInferenceClient(
    config=config,
    service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"
)

prompt = f"""Summarize the following OCI infrastructure changes in plain English,
grouped by resource type, highlighting anything risky (terminated instances,
shrunk volumes, unexpected shape changes):

{json.dumps(diff, indent=2)}
"""

chat_request = oci.generative_ai_inference.models.CohereChatRequest(
    message=prompt, max_tokens=500, temperature=0.2
)
chat_detail = oci.generative_ai_inference.models.ChatDetails(
    compartment_id=compartment_id,
    serving_mode=oci.generative_ai_inference.models.OnDemandServingMode(
        model_id="cohere.command-r-plus"
    ),
    chat_request=chat_request
)

response = client.chat(chat_detail)
summary = response.data.chat_response.text
print(summary)

with open("summary.txt", "w") as f:
    f.write(summary)
```
Step 6 — Store Summary Output

``~/oci-agent/store_output.py:``

```
import oci, datetime

config = oci.config.from_file()
object_storage = oci.object_storage.ObjectStorageClient(config)
namespace = object_storage.get_namespace().data
bucket = "agent-change-log"

with open("summary.txt", "rb") as f:
    content = f.read()

ts = datetime.datetime.utcnow().isoformat()
object_storage.put_object(namespace, bucket, f"summaries/{ts}.txt", content)
print(f"Stored summary at summaries/{ts}.txt")
```

* Loads OCI credentials.
* Creates an Object Storage client.
* Allows the agent to upload files to an OCI bucket.

Step 7 — Chain It All Together

``~/oci-agent/run_agent.sh:``

```
#!/bin/bash
cd ~/oci-agent
python3 snapshot.py
python3 summarize.py
python3 store_output.py
```
```
chmod +x run_agent.sh
./run_agent.sh
```

<img width="360" height="181" alt="image" src="https://github.com/user-attachments/assets/5d0833f6-a5f6-4a6f-b7e7-f3a8aa3b6a27" />

Step 8 — Test It

1. Make a real change (resize a volume, stop/start an instance).
2. Run ```./run_agent.sh``` again.
3. Check ```summary.txt``` — it should describe exactly what changed.
4. Confirm in Object Storage: ``oci os object list --bucket-name agent-change-log``

<img width="746" height="162" alt="image" src="https://github.com/user-attachments/assets/8e2c6cd0-72e5-4309-9b6c-85fd43b80f97" />
<img width="479" height="118" alt="image" src="https://github.com/user-attachments/assets/ad0d35ed-8a95-47f5-b039-1ad42b56ca1c" />
<img width="935" height="38" alt="image" src="https://github.com/user-attachments/assets/75a9769f-14ad-49cb-887d-78eaf0b8a667" />
<img width="721" height="80" alt="image" src="https://github.com/user-attachments/assets/f74297d7-93de-463d-9145-1a25e1c4fae9" />
<img width="496" height="131" alt="image" src="https://github.com/user-attachments/assets/a72d4a95-9c6e-4eb3-9931-258f94d1c4c6" />
<img width="937" height="37" alt="image" src="https://github.com/user-attachments/assets/a3377a2e-98d8-4f51-a5da-1d98d8dfb5d6" />

Step 9 — Move from Manual to Automated

Cloud Shell is for building/testing only — it times out and isn't meant to run 24/7. To automate:

<img width="938" height="212" alt="image" src="https://github.com/user-attachments/assets/2e848679-b6a4-438a-b726-6f07c6b3d62e" />

To deploy as a Function from Cloud Shell (already has fn CLI installed):

```
fn init --runtime python agent-fn
# merge snapshot.py + summarize.py + store_output.py logic into agent-fn/func.py
fn -v deploy --app agent-app
```
<img width="278" height="35" alt="image" src="https://github.com/user-attachments/assets/bc82abee-969f-4df7-bb52-eb05a9313ddb" />

```
OCI Scheduler
      │
      ▼
OCI Function (agent-fn)
      │
      ├─ Collect OCI inventory
      │
      ├─ Compare with previous snapshot
      │
      ├─ Generate summary using OCI Generative AI
      │
      └─ Store summary in Object Storage
      │
      ▼
Historical summaries bucket
```

```
Then wire an Events rule (Console → Developer Services → Events) to invoke this Function on Instance - Update, Volume - Update/Attach/Detach, and Audit events.
```


### Flow chart

```
OCI Resources
      │
      ▼
Snapshot Collection
      │
      ▼
Diff Detection
(last_diff.json)
      │
      ▼
Generative AI Summary
(summary.txt)
      │
      ▼
Object Storage Archive
(summaries/<timestamp>.txt)
      │
      ▼
Email / Slack / Teams / Dashboard
```

