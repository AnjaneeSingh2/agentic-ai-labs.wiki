Here's the merged func.py — a single OCI Function that does snapshot+diff, LLM summarization, and storage in one event-triggered handler.

Step 1 — Scaffold the function (in Cloud Shell)

```

cd ~/oci-agent
fn init --runtime python agent-fn
cd agent-fn
```

Step 2 — func.py

```
import io
import json
import datetime
import oci
from fdk import response


def handler(ctx, data: io.BytesIO = None):
    signer = oci.auth.signers.get_resource_principals_signer()
    config = {}

    compute = oci.core.ComputeClient(config=config, signer=signer)
    blockstorage = oci.core.BlockstorageClient(config=config, signer=signer)
    object_storage = oci.object_storage.ObjectStorageClient(config=config, signer=signer)
    genai_client = oci.generative_ai_inference.GenerativeAiInferenceClient(
        config=config, signer=signer,
        service_endpoint="https://inference.generativeai.us-chicago-1.oci.oraclecloud.com"  # match your region
    )

    compartment_id = signer.compartment_id if hasattr(signer, "compartment_id") else ctx.Config().get("COMPARTMENT_ID")
    bucket = "agent-change-log"
    namespace = object_storage.get_namespace().data

    # ---- Parse the incoming event (from OCI Events service) ----
    event_payload = {}
    try:
        event_payload = json.loads(data.getvalue())
    except Exception:
        pass

    triggering_event = {
        "event_type": event_payload.get("eventType", "manual/scheduled run"),
        "resource_name": event_payload.get("data", {}).get("resourceName"),
        "resource_id": event_payload.get("data", {}).get("resourceId"),
        "event_time": event_payload.get("eventTime"),
    }

    # ---- Step 1: Take current snapshot ----
    instances = compute.list_instances(compartment_id=compartment_id).data
    volumes = blockstorage.list_volumes(compartment_id=compartment_id).data

    snapshot = {
        "timestamp": datetime.datetime.utcnow().isoformat(),
        "triggering_event": triggering_event,
        "instances": [
            {"id": i.id, "name": i.display_name, "shape": i.shape, "state": i.lifecycle_state}
            for i in instances
        ],
        "volumes": [
            {"id": v.id, "name": v.display_name, "size_gb": v.size_in_gbs, "state": v.lifecycle_state}
            for v in volumes
        ],
    }

    # ---- Step 2: Load previous snapshot and diff ----
    previous = None
    try:
        prev_obj = object_storage.get_object(namespace, bucket, "latest_snapshot.json")
        previous = json.loads(prev_obj.data.text)
    except Exception:
        previous = None

    diff = {"new_or_changed": [], "removed": []}
    if previous:
        prev_map = {i["id"]: i for i in previous["instances"] + previous["volumes"]}
        curr_map = {i["id"]: i for i in snapshot["instances"] + snapshot["volumes"]}
        for rid, item in curr_map.items():
            if rid not in prev_map or prev_map[rid] != item:
                diff["new_or_changed"].append(item)
        for rid, item in prev_map.items():
            if rid not in curr_map:
                diff["removed"].append(item)

    # ---- Step 3: Store snapshot ----
    object_storage.put_object(namespace, bucket, "latest_snapshot.json", json.dumps(snapshot).encode())
    object_storage.put_object(
        namespace, bucket, f"snapshots/{snapshot['timestamp']}.json", json.dumps(snapshot).encode()
    )

    # ---- Step 4: Summarize with LLM (only if there's something to say) ----
    if diff["new_or_changed"] or diff["removed"]:
        prompt = f"""Summarize the following OCI infrastructure changes in plain English,
grouped by resource type, highlighting anything risky (terminated instances,
shrunk volumes, unexpected shape changes). Triggering event: {triggering_event}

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
            chat_request=chat_request,
        )
        summary_text = genai_client.chat(chat_detail).data.chat_response.text
    else:
        summary_text = "No changes detected on this trigger."

    # ---- Step 5: Store summary ----
    ts = snapshot["timestamp"]
    object_storage.put_object(namespace, bucket, f"summaries/{ts}.txt", summary_text.encode())

    # ---- Step 6 (optional): Push alert via ONS ----
    try:
        ons_topic_id = ctx.Config().get("ONS_TOPIC_ID")
        if ons_topic_id and (diff["new_or_changed"] or diff["removed"]):
            ons = oci.ons.NotificationDataPlaneClient(config=config, signer=signer)
            ons.publish_message(
                topic_id=ons_topic_id,
                message_details=oci.ons.models.MessageDetails(
                    title="OCI Infrastructure Change Detected",
                    body=summary_text,
                ),
            )
    except Exception as e:
        print(f"ONS publish skipped/failed: {e}")

    return response.Response(
        ctx,
        response_data=json.dumps({"status": "processed", "summary": summary_text}),
        headers={"Content-Type": "application/json"},
    )
```

Step 3 — requirements.txt

```
fdk>=0.1.59
oci>=2.126.0
```

Step 4 — Set function config values

```
fn config function agent-app agent-fn COMPARTMENT_ID <your-compartment-ocid>
fn config function agent-app agent-fn ONS_TOPIC_ID <your-ons-topic-ocid>   # optional
```
Step 5 — IAM for the Function (dynamic group + policy)

```
Allow dynamic-group agent-fn-dg to read instances in compartment <name>
Allow dynamic-group agent-fn-dg to read volumes in compartment <name>
Allow dynamic-group agent-fn-dg to manage objects in compartment <name> where target.bucket.name='agent-change-log'
Allow dynamic-group agent-fn-dg to use generative-ai-family in compartment <name>
Allow dynamic-group agent-fn-dg to use ons-topics in compartment <name>
```
Step 6 — Deploy from Cloud Shell
```
fn -v deploy --app agent-app
```
Step 7 — Wire it to the Events service

Console → Developer Services → Events Service → Create Rule
Condition:

```
Service: Compute       → Event Type: Instance - Update, Launch End, Terminate End
Service: Block Storage → Event Type: Volume - Update, Create, Delete, Attach, Detach
Service: Audit         → (filter to your compartment) for config changes
```

Action → Functions → select agent-app / agent-fn.

Step 8 — Test it

```
oci compute instance update --instance-id <instance-ocid> --display-name "renamed-test"
```

Then Check

```
oci os object list --bucket-name agent-change-log --prefix summaries/
```
You should see a new summary object within seconds, and (if you set ONS_TOPIC_ID) an alert in your inbox/Slack describing the change in plain English.
That's the complete real-time agent — event-triggered, no polling, with LLM-generated summaries stored alongside raw snapshots.