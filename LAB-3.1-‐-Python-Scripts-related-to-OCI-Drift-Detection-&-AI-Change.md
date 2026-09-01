## Snapshot.py file - Reads data from bucket

```
#!/usr/bin/env python3
"""
snapshot.py
============
OCI compute change-detection agent -- single file, does it all.

What it does, every run:
  1. Authenticates to OCI (instance principal or local config file).
  2. Fetches current state of compute-related resources in the given
     compartment (optionally recursive into sub-compartments):
       - Compute instances
       - Block volumes
       - Boot volumes
       - Volume attachments (which volume is on which instance)
  3. Downloads the last known state ("latest.json") from an Object Storage
     bucket. If none exists, this run just becomes the baseline.
  4. Diffs old vs new state -> added / removed / modified resources
     (compute resource types only).
  5. Uploads the new state back to Object Storage as:
       - latest.json                (always overwritten -> current truth,
                                      used as the baseline for next run's diff)
       - history/<timestamp>.json   (immutable snapshot archive)
  6. Optionally publishes a summary to an OCI Notifications topic if
     changes were detected.
  7. Prints the diff as JSON to stdout.

Usage:
  python3 snapshot.py \
      --compartment-id ocid1.compartment.oc1..aaaaaaaa55vwg5nzop5typ4dkc3y33ywb3zoru36o6yqojbhmzzw4a556w6a \
      --bucket oci-change-tracker \
      --namespace froqh6dvllfq \
      --region eu-frankfurt-1 \
      [--instance-principal] \
      [--profile DEFAULT] \
      [--notification-topic-id ocid1.onstopic.oc1..xxxx] \
      [--recursive]

First run establishes the baseline. Schedule subsequent runs (cron,
OCI Functions + Resource Scheduler, etc.) to detect drift over time.
"""

from __future__ import annotations

import argparse
import hashlib
import json
import logging
import sys
from datetime import datetime, timezone

import oci

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)
log = logging.getLogger("snapshot")

LATEST_OBJECT_NAME = "latest.json"

# Resource types that count as "compute" for filtering the diff. Anything
# else is still fetched/stored if added later, but won't show up in the
# reported added/removed/modified lists unless it's one of these.
COMPUTE_RESOURCE_TYPES = {
    "compute_instance",
    "block_volume",
    "boot_volume",
    "volume_attachment",
}


# --------------------------------------------------------------------------
# Auth / client setup
# --------------------------------------------------------------------------

def get_clients(auth_mode: str, profile: str, region: str | None):
    """Build all OCI SDK clients needed: compute + blockstorage (to fetch
    live resources), identity (to enumerate compartments/ADs), object
    storage (to read/write snapshots), and ons (to notify).

    auth_mode is one of:
      - "config"             : local ~/.oci/config file (CLI/Cloud Shell use)
      - "instance_principal" : running on an OCI Compute instance
      - "resource_principal" : running inside OCI Functions -- Functions
                                does NOT support instance principals, it
                                requires resource principals instead.
    """
    if auth_mode == "resource_principal":
        log.info("Authenticating via Resource Principal (OCI Functions)")
        signer = oci.auth.signers.get_resource_principals_signer()
        clients = {
            "compute": oci.core.ComputeClient(config={}, signer=signer),
            "blockstorage": oci.core.BlockstorageClient(config={}, signer=signer),
            "object_storage": oci.object_storage.ObjectStorageClient(config={}, signer=signer),
            "ons": oci.ons.NotificationDataPlaneClient(config={}, signer=signer),
            "identity": oci.identity.IdentityClient(config={}, signer=signer),
        }
        if region:
            for c in clients.values():
                c.base_client.set_region(region)
        return clients

    if auth_mode == "instance_principal":
        log.info("Authenticating via Instance Principal")
        signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
        clients = {
            "compute": oci.core.ComputeClient(config={}, signer=signer),
            "blockstorage": oci.core.BlockstorageClient(config={}, signer=signer),
            "object_storage": oci.object_storage.ObjectStorageClient(config={}, signer=signer),
            "ons": oci.ons.NotificationDataPlaneClient(config={}, signer=signer),
            "identity": oci.identity.IdentityClient(config={}, signer=signer),
        }
        if region:
            for c in clients.values():
                c.base_client.set_region(region)
        return clients

    log.info("Authenticating via local config file profile '%s'", profile)
    config = oci.config.from_file(profile_name=profile)
    if region:
        config["region"] = region
    return {
        "compute": oci.core.ComputeClient(config),
        "blockstorage": oci.core.BlockstorageClient(config),
        "object_storage": oci.object_storage.ObjectStorageClient(config),
        "ons": oci.ons.NotificationDataPlaneClient(config),
        "identity": oci.identity.IdentityClient(config),
    }


# --------------------------------------------------------------------------
# Fetch current state
# --------------------------------------------------------------------------

def list_compartments(identity_client, root_compartment_id, recursive):
    """Return root_compartment_id plus, if recursive, every descendant
    compartment underneath it.

    compartment_id_in_subtree=True only works when the compartment_id
    passed is the tenancy OCID (an OCI API constraint), so for an
    arbitrary sub-compartment we walk the tree manually instead: list
    each compartment's direct children, then recurse into each child.
    """
    if not recursive:
        return [root_compartment_id]

    comps = [root_compartment_id]
    to_visit = [root_compartment_id]
    while to_visit:
        cid = to_visit.pop()
        children = oci.pagination.list_call_get_all_results(
            identity_client.list_compartments,
            cid,
            lifecycle_state="ACTIVE",
        ).data
        for child in children:
            comps.append(child.id)
            to_visit.append(child.id)
    return comps


def fetch_instances(compute_client, compartment_ids):
    inventory = {}
    for cid in compartment_ids:
        items = oci.pagination.list_call_get_all_results(
            compute_client.list_instances, compartment_id=cid
        ).data
        for inst in items:
            inventory[inst.id] = {
                "resource_type": "compute_instance",
                "display_name": inst.display_name,
                "lifecycle_state": inst.lifecycle_state,
                "shape": inst.shape,
                "availability_domain": inst.availability_domain,
                "compartment_id": inst.compartment_id,
                "fault_domain": inst.fault_domain,
                "time_created": str(inst.time_created),
                "freeform_tags": inst.freeform_tags or {},
                "defined_tags": inst.defined_tags or {},
                "shape_config": {
                    "ocpus": getattr(inst.shape_config, "ocpus", None),
                    "memory_in_gbs": getattr(inst.shape_config, "memory_in_gbs", None),
                } if inst.shape_config else None,
            }
    return inventory


def fetch_block_volumes(blockstorage_client, compartment_ids):
    inventory = {}
    for cid in compartment_ids:
        items = oci.pagination.list_call_get_all_results(
            blockstorage_client.list_volumes, compartment_id=cid
        ).data
        for vol in items:
            inventory[vol.id] = {
                "resource_type": "block_volume",
                "display_name": vol.display_name,
                "lifecycle_state": vol.lifecycle_state,
                "size_in_gbs": vol.size_in_gbs,
                "vpus_per_gb": vol.vpus_per_gb,
                "availability_domain": vol.availability_domain,
                "compartment_id": vol.compartment_id,
                "time_created": str(vol.time_created),
                "is_hydrated": getattr(vol, "is_hydrated", None),
                "kms_key_id": vol.kms_key_id,
                "freeform_tags": vol.freeform_tags or {},
                "defined_tags": vol.defined_tags or {},
            }
    return inventory


def fetch_boot_volumes_full(blockstorage_client, availability_domains, compartment_ids):
    """Boot volumes are listed per Availability Domain + compartment."""
    inventory = {}
    for cid in compartment_ids:
        for ad in availability_domains:
            items = oci.pagination.list_call_get_all_results(
                blockstorage_client.list_boot_volumes,
                availability_domain=ad,
                compartment_id=cid,
            ).data
            for bv in items:
                inventory[bv.id] = {
                    "resource_type": "boot_volume",
                    "display_name": bv.display_name,
                    "lifecycle_state": bv.lifecycle_state,
                    "size_in_gbs": bv.size_in_gbs,
                    "vpus_per_gb": bv.vpus_per_gb,
                    "availability_domain": bv.availability_domain,
                    "compartment_id": bv.compartment_id,
                    "time_created": str(bv.time_created),
                    "kms_key_id": bv.kms_key_id,
                    "freeform_tags": bv.freeform_tags or {},
                    "defined_tags": bv.defined_tags or {},
                }
    return inventory


def fetch_volume_attachments(compute_client, compartment_ids):
    inventory = {}
    for cid in compartment_ids:
        items = oci.pagination.list_call_get_all_results(
            compute_client.list_volume_attachments, compartment_id=cid
        ).data
        for att in items:
            inventory[att.id] = {
                "resource_type": "volume_attachment",
                "display_name": att.display_name,
                "lifecycle_state": att.lifecycle_state,
                "instance_id": att.instance_id,
                "volume_id": att.volume_id,
                "attachment_type": att.attachment_type,
                "compartment_id": att.compartment_id,
                "time_created": str(att.time_created),
            }
    return inventory


def build_inventory(clients, root_compartment_id, recursive):
    """Build the compute-only inventory: instances, block volumes, boot
    volumes, and volume attachments."""
    log.info("Enumerating compartments (recursive=%s)", recursive)
    compartment_ids = list_compartments(clients["identity"], root_compartment_id, recursive)
    log.info("Scanning %d compartment(s)", len(compartment_ids))

    ads = clients["identity"].list_availability_domains(
        compartment_id=root_compartment_id
    ).data
    ad_names = [ad.name for ad in ads]

    inventory = {}
    inventory.update(fetch_instances(clients["compute"], compartment_ids))
    inventory.update(fetch_block_volumes(clients["blockstorage"], compartment_ids))
    inventory.update(fetch_boot_volumes_full(clients["blockstorage"], ad_names, compartment_ids))
    inventory.update(fetch_volume_attachments(clients["compute"], compartment_ids))

    log.info("Collected %d total resources", len(inventory))
    return {
        "collected_at": datetime.now(timezone.utc).isoformat(),
        "root_compartment_id": root_compartment_id,
        "resources": inventory,
    }


# --------------------------------------------------------------------------
# Object Storage read/write
# --------------------------------------------------------------------------

def load_previous_snapshot(object_storage_client, namespace, bucket):
    try:
        resp = object_storage_client.get_object(namespace, bucket, LATEST_OBJECT_NAME)
        data = json.loads(resp.data.content.decode("utf-8"))
        log.info("Loaded previous snapshot from %s (collected_at=%s)", LATEST_OBJECT_NAME,
                  data.get("collected_at"))
        return data
    except oci.exceptions.ServiceError as e:
        if e.status == 404:
            log.info("No previous snapshot found (%s) -- this run establishes the baseline",
                      LATEST_OBJECT_NAME)
            return None
        raise


def save_snapshot(object_storage_client, namespace, bucket, snapshot: dict):
    """Overwrite latest.json (used as next run's diff baseline) and archive
    an immutable, timestamped copy under history/."""
    body = json.dumps(snapshot, indent=2).encode("utf-8")

    object_storage_client.put_object(namespace, bucket, LATEST_OBJECT_NAME, body)

    ts = snapshot["collected_at"].replace(":", "-")
    history_name = f"history/{ts}.json"
    object_storage_client.put_object(namespace, bucket, history_name, body)

    log.info("Saved snapshot to %s and %s", LATEST_OBJECT_NAME, history_name)
    return history_name


# --------------------------------------------------------------------------
# Diff logic
# --------------------------------------------------------------------------

def _checksum(resource: dict) -> str:
    return hashlib.sha256(json.dumps(resource, sort_keys=True).encode()).hexdigest()


def _filter_compute(resources: dict) -> dict:
    """Keep only resources whose resource_type is compute-related."""
    return {
        rid: r for rid, r in resources.items()
        if r.get("resource_type") in COMPUTE_RESOURCE_TYPES
    }


def diff_snapshots(old_snapshot, new_snapshot):
    old_resources = _filter_compute(old_snapshot["resources"]) if old_snapshot else {}
    new_resources = _filter_compute(new_snapshot["resources"])

    old_ids = set(old_resources)
    new_ids = set(new_resources)

    added = sorted(new_ids - old_ids)
    removed = sorted(old_ids - new_ids)
    common = old_ids & new_ids

    modified = []
    for rid in sorted(common):
        old_r, new_r = old_resources[rid], new_resources[rid]
        if _checksum(old_r) != _checksum(new_r):
            changed_fields = {}
            for key in set(old_r) | set(new_r):
                if old_r.get(key) != new_r.get(key):
                    changed_fields[key] = {"old": old_r.get(key), "new": new_r.get(key)}
            modified.append({"id": rid, "resource_type": new_r.get("resource_type"),
                              "display_name": new_r.get("display_name"),
                              "changes": changed_fields})

    result = {
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "added": [{"id": rid, "resource_type": new_resources[rid]["resource_type"],
                    "display_name": new_resources[rid].get("display_name")} for rid in added],
        "removed": [{"id": rid, "resource_type": old_resources[rid]["resource_type"],
                      "display_name": old_resources[rid].get("display_name")} for rid in removed],
        "modified": modified,
    }
    result["has_changes"] = bool(result["added"] or result["removed"] or result["modified"])
    return result


# --------------------------------------------------------------------------
# Notification
# --------------------------------------------------------------------------

def notify(ons_client, topic_id, diff: dict):
    lines = [
        f"OCI change detected at {diff['generated_at']}",
        f"  Added:    {len(diff['added'])}",
        f"  Removed:  {len(diff['removed'])}",
        f"  Modified: {len(diff['modified'])}",
        "",
    ]
    for r in diff["added"]:
        lines.append(f"[+] {r['resource_type']} {r['display_name']} ({r['id']})")
    for r in diff["removed"]:
        lines.append(f"[-] {r['resource_type']} {r['display_name']} ({r['id']})")
    for r in diff["modified"]:
        lines.append(f"[~] {r['resource_type']} {r.get('display_name')} ({r['id']}) changed fields: {list(r['changes'])}")

    message = "\n".join(lines)
    ons_client.publish_message(
        topic_id,
        oci.ons.models.MessageDetails(
            title="OCI Resource Change Detected",
            body=message,
        ),
    )
    log.info("Published notification to topic %s", topic_id)


# --------------------------------------------------------------------------
# Reusable entry point (called by both the CLI and the OCI Function handler)
# --------------------------------------------------------------------------

def run_snapshot(compartment_id: str, bucket: str, namespace: str, region: str | None = None,
                  auth_mode: str = "config", profile: str = "DEFAULT",
                  notification_topic_id: str | None = None, recursive: bool = False) -> dict:
    """Run one full snapshot+diff cycle and return the diff dict. This is
    the single reusable core -- main() wraps it for the CLI, and an OCI
    Function handler can import and call it directly."""
    clients = get_clients(auth_mode, profile, region)

    new_snapshot = build_inventory(clients, compartment_id, recursive)
    old_snapshot = load_previous_snapshot(clients["object_storage"], namespace, bucket)
    diff = diff_snapshots(old_snapshot, new_snapshot)

    save_snapshot(clients["object_storage"], namespace, bucket, new_snapshot)

    if diff["has_changes"]:
        log.info("CHANGES DETECTED: +%d added, -%d removed, ~%d modified",
                  len(diff["added"]), len(diff["removed"]), len(diff["modified"]))
        if notification_topic_id:
            notify(clients["ons"], notification_topic_id, diff)
    else:
        log.info("No changes detected since last run.")

    return diff


# --------------------------------------------------------------------------
# Main (CLI)
# --------------------------------------------------------------------------

def main():
    parser = argparse.ArgumentParser(description="OCI compute change-detection snapshot agent")
    parser.add_argument("--compartment-id", required=True)
    parser.add_argument("--bucket", required=True)
    parser.add_argument("--namespace", required=True, help="Object Storage namespace")
    parser.add_argument("--region", default=None)
    parser.add_argument("--instance-principal", action="store_true",
                         help="Use instance principal auth (running on an OCI Compute instance)")
    parser.add_argument("--resource-principal", action="store_true",
                         help="Use resource principal auth (running inside OCI Functions)")
    parser.add_argument("--profile", default="DEFAULT", help="~/.oci/config profile name")
    parser.add_argument("--notification-topic-id", default=None,
                         help="OCID of an ONS topic to publish change alerts to")
    parser.add_argument("--recursive", action="store_true",
                         help="Also scan sub-compartments of --compartment-id")
    args = parser.parse_args()

    if args.resource_principal:
        auth_mode = "resource_principal"
    elif args.instance_principal:
        auth_mode = "instance_principal"
    else:
        auth_mode = "config"

    diff = run_snapshot(
        compartment_id=args.compartment_id,
        bucket=args.bucket,
        namespace=args.namespace,
        region=args.region,
        auth_mode=auth_mode,
        profile=args.profile,
        notification_topic_id=args.notification_topic_id,
        recursive=args.recursive,
    )

    print(json.dumps(diff, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## Files for invoking functions

func.py

```
import io
import json
import logging
from datetime import datetime, timedelta, timezone

import oci

logging.getLogger().setLevel(logging.INFO)

# ---- Configure these for your setup ----
NAMESPACE = "idsna7fjvtua"   # find via: oci os ns get
BUCKET_NAME = "agent-change-log"
PREFIX = "snapshots/"                          # folder/prefix where snapshot.py writes files
DAYS_TO_LOOK_BACK = 30


def handler(ctx, data: io.BytesIO = None):
    """
    Reads every snapshot object written in the last DAYS_TO_LOOK_BACK days
    from Object Storage, parses each one, and combines them.
    """
    try:
        signer = oci.auth.signers.get_resource_principals_signer()
        client = oci.object_storage.ObjectStorageClient(config={}, signer=signer)

        cutoff = datetime.now(timezone.utc) - timedelta(days=DAYS_TO_LOOK_BACK)

        matching_objects = list_recent_objects(client, cutoff)
        logging.info(f"Found {len(matching_objects)} snapshot(s) within the last {DAYS_TO_LOOK_BACK} days")

        combined_data = []
        for obj_name in matching_objects:
            snapshot = read_snapshot(client, obj_name)
            if snapshot is not None:
                combined_data.append({"source_object": obj_name, "data": snapshot})

        result = process_combined_snapshots(combined_data)

        return {
            "status": "success",
            "snapshots_read": len(combined_data),
            "result": result,
        }

    except oci.exceptions.ServiceError as e:
        logging.error(f"Object Storage error: {e}")
        return {"status": "error", "message": str(e)}
    except Exception as e:
        logging.error(f"Unexpected error: {e}")
        return {"status": "error", "message": str(e)}


def list_recent_objects(client, cutoff):
    """
    Lists all objects under PREFIX whose time_created is after `cutoff`.
    Paginates automatically since a bucket can hold more objects than one page returns.
    """
    matching = []
    next_start = None

    while True:
        response = client.list_objects(
            namespace_name=NAMESPACE,
            bucket_name=BUCKET_NAME,
            prefix=PREFIX,
            fields="name,timeCreated",  # ask API to include timeCreated, it's not returned by default
            start=next_start,
        )

        for obj in response.data.objects:
            if obj.time_created and obj.time_created >= cutoff:
                matching.append(obj.name)

        next_start = response.data.next_start_with
        if not next_start:
            break

    return matching


def read_snapshot(client, object_name):
    """Fetches and parses a single snapshot object. Adjust parsing to match your file format."""
    try:
        response = client.get_object(
            namespace_name=NAMESPACE,
            bucket_name=BUCKET_NAME,
            object_name=object_name,
        )
        content = response.data.content.decode("utf-8")
        return json.loads(content)  # change to csv/plain parsing if snapshot.py doesn't write JSON
    except Exception as e:
        logging.warning(f"Skipping {object_name}, failed to read/parse: {e}")
        return None


def process_combined_snapshots(combined_data):
    """
    Replace this with your actual analysis/aggregation logic.
    'combined_data' is a list of {"source_object": ..., "data": ...} dicts,
    one per snapshot found in the last 30 days.
    """
    return {
        "total_snapshots": len(combined_data),
        "objects_included": [item["source_object"] for item in combined_data],
    }
```
func.yaml

```
schema_version: 20180708
name: agent-change-log-reader
version: 0.0.1
runtime: python
build_image: fnproject/python:3.11-dev
run_image: fnproject/python:3.11
entrypoint: /python/bin/fdk /function/func.py handler
memory: 256
timeout: 120
```
requirement.txt

```
fdk>=0.1.59
oci>=2.126.0
```
## independent_query_oci_agent.py - Runs independently for providing output on my linux machine

```
#!/usr/bin/env python3
"""
Query an OCI Generative AI Agent (with its attached Knowledge Base) from your
Linux machine.

Setup
-----
1. Install the SDK:
       pip install oci
2. Make sure /home/opc/oci_independent_agent/config is set up with a working profile
   (run `oci setup config` if you haven't, or point OCI_CONFIG_PROFILE below
   at an existing profile). The user in that config needs a policy allowing
   USE of generative-ai-agent-runtime resources in the agent's compartment.
3. Set the agent endpoint OCID as an environment variable (recommended,
   rather than hardcoding it in the script):

       export AGENT_ENDPOINT_ID="ocid1.genaiagentendpoint.oc1.eu-frankfurt-1.amaaaaaabjoaylqadtqievgf46kgqrcacvllcgj2ehnp7jeip5xwlzczu3yq"
       export AGENT="ocid1.genaiagent.oc1.eu-frankfurt-1.amaaaaaabjoaylqa6ugqkiyw7kpqolyqhk4odiyut36t6hhos2mosz5n2req"

   Optionally set SERVICE_ENDPOINT if your tenancy/region needs an explicit one.

Usage
-----
    python3 query_oci_agent.py "What does the onboarding policy say about laptops?"
    # or run interactively:
    python3 query_oci_agent.py

    # to also print any citations returned by the knowledge base:
    python3 query_oci_agent.py --show-citations "What does the onboarding policy say?"
"""

import os
import sys
import oci
from oci.generative_ai_agent_runtime import GenerativeAiAgentRuntimeClient
from oci.generative_ai_agent_runtime.models import ChatDetails, CreateSessionDetails

# ---- Configuration -------------------------------------------------------
CONFIG_PROFILE = os.getenv("OCI_CONFIG_PROFILE", "DEFAULT")
AGENT_ENDPOINT_ID = os.getenv("AGENT_ENDPOINT_ID", "<AGENT_ENDPOINT_OCID>")
SERVICE_ENDPOINT = os.getenv("OCI_GENAI_AGENT_SERVICE_ENDPOINT")  # optional
# ---------------------------------------------------------------------------


def get_client() -> GenerativeAiAgentRuntimeClient:
    try:
        config = oci.config.from_file(profile_name=CONFIG_PROFILE)
    except oci.exceptions.ConfigFileNotFound as e:
        sys.exit(f"OCI config not found or invalid (profile '{CONFIG_PROFILE}'): {e}")

    kwargs = {"retry_strategy": oci.retry.DEFAULT_RETRY_STRATEGY}
    if SERVICE_ENDPOINT:
        kwargs["service_endpoint"] = SERVICE_ENDPOINT
    return GenerativeAiAgentRuntimeClient(config, **kwargs)


def create_session(client: GenerativeAiAgentRuntimeClient) -> str:
    # idle_timeout_in_seconds was added in a later SDK release than some
    # environments have installed. Try with it first, and if the installed
    # SDK's CreateSessionDetails doesn't recognize it, fall back without it
    # rather than requiring the user to pin a specific oci version.
    try:
        session_details = CreateSessionDetails(
            display_name="cli-session",
            idle_timeout_in_seconds=3600,
        )
    except TypeError:
        session_details = CreateSessionDetails(display_name="cli-session")

    try:
        session = client.create_session(
            create_session_details=session_details,
            agent_endpoint_id=AGENT_ENDPOINT_ID,
        )
        return session.data.id
    except oci.exceptions.ServiceError as e:
        sys.exit(
            f"Failed to create session (status {e.status}, code {e.code}): "
            f"{e.message}\nCheck that AGENT_ENDPOINT_ID is correct and your "
            f"IAM policy grants USE on generative-ai-agent-runtime resources."
        )


def _extract_text_and_citations(message_content):
    """
    Defensively pull text (and citations, if present) out of the chat
    response content object. The SDK's content shape can vary by version /
    whether the agent attached retrieval results, so don't assume a single
    fixed structure.
    """
    text = getattr(message_content, "text", None)
    if text is None:
        # Fall back to string conversion if the shape is unexpected
        text = str(message_content)

    citations = getattr(message_content, "citations", None) or []
    return text, citations


def ask(client: GenerativeAiAgentRuntimeClient, session_id: str, question: str):
    """
    Returns (answer_text, citations). Raises no exception on API errors;
    instead returns an error message as the text and an empty citation list,
    so an interactive loop can keep going after a single failed turn.
    """
    try:
        response = client.chat(
            agent_endpoint_id=AGENT_ENDPOINT_ID,
            chat_details=ChatDetails(
                user_message=question,
                session_id=session_id,
                should_stream=False,
            ),
        )
    except oci.exceptions.ServiceError as e:
        return (
            f"[error] Request failed (status {e.status}, code {e.code}): {e.message}",
            [],
        )
    except oci.exceptions.RequestException as e:
        return (f"[error] Network/request error: {e}", [])

    try:
        content = response.data.message.content
    except AttributeError:
        return ("[error] Unexpected response shape from the agent API.", [])

    return _extract_text_and_citations(content)


def format_citations(citations) -> str:
    if not citations:
        return ""
    lines = ["\nSources:"]
    for i, c in enumerate(citations, 1):
        # Field names vary by SDK version; grab what's available defensively.
        source_title = getattr(c, "source_title", None) or getattr(c, "title", None) or "unknown"
        source_location = getattr(c, "source_location", None)
        url = getattr(source_location, "url", None) if source_location else None
        line = f"  [{i}] {source_title}"
        if url:
            line += f" - {url}"
        lines.append(line)
    return "\n".join(lines)


def main():
    show_citations = "--show-citations" in sys.argv
    args = [a for a in sys.argv[1:] if a != "--show-citations"]

    if AGENT_ENDPOINT_ID.startswith("<"):
        sys.exit(
            "Set AGENT_ENDPOINT_ID (env var, e.g. `export AGENT_ENDPOINT_ID=ocid1....`) "
            "before running."
        )

    client = get_client()
    session_id = create_session(client)

    def respond(question: str):
        text, citations = ask(client, session_id, question)
        print(text)
        if show_citations:
            formatted = format_citations(citations)
            if formatted:
                print(formatted)

    if args:
        respond(" ".join(args))
        return

    print("Connected. Type a question (Ctrl+C or empty line to quit).")
    while True:
        try:
            question = input("\n> ").strip()
        except (KeyboardInterrupt, EOFError):
            print()
            break
        if not question:
            break
        respond(question)


if __name__ == "__main__":
    main()
```

Collaborative file of OCI RESOURCE PRINCIPAL,AGENT END POINT AND OUR OBJECT STORAGE

```
#!/usr/bin/env python3
"""
oci_agent.py
============
Merged tool: OCI Generative AI Agent chat  +  compute change-detection
snapshots  +  live tenancy resource inventory. Single file.

Three things it can do
----------------------
1. chat      Talk to your OCI Generative AI Agent (knowledge-base backed),
             with multi-turn session context. Inside the chat you can also
             run the other two commands and then ask the agent about the
             results.
2. snapshot  Fetch current compute AND network state (instances, block and
             boot volumes, volume attachments, VCNs, subnets, peering
             gateways, DRGs), diff it against latest.json in an Object
             Storage bucket, re-upload as latest.json plus an immutable
             history/<timestamp>.json, and optionally publish a summary to
             an ONS topic.
3. network   Count compartments, VCNs and subnets, print the topology, and
             flag every overlapping CIDR range. Read-only.
4. instances List every compute instance grouped by the compartment that
             holds it, with shape, OCPU/vCPU/memory, image name and OS,
             boot volume size, state, attached volume count and optionally
             private/public IP. Read-only.
5. resources Pull a live inventory of every resource in the tenancy from
             the Resource Search API and write it to resources.csv.
             Bypasses the agent/knowledge base entirely.

Overlap analysis
----------------
Reports VCN-to-VCN collisions and cross-VCN subnet collisions, and marks
each as LIVE (the two VCNs already talk via a peering gateway or shared
DRG, so routing is broken) or latent (fine today, but peering them later
will fail). Overlaps within a single VCN are skipped since OCI rejects
them at creation time.

Usage
-----
    # ONE COMMAND, EVERYTHING:
    python3 oci_agent.py --full

    # ...if you have no Object Storage bucket set up:
    python3 oci_agent.py --full --skip-snapshot

    # WHOLE TENANCY (every compartment), not just one compartment
    python3 oci_agent.py network --tenancy
    python3 oci_agent.py all --tenancy --no-chat

    # everything in one pass: snapshot -> network -> resources -> agent -> chat
    python3 oci_agent.py all --recursive -q "what changed?"

    # every instance in every compartment, with IPs
    python3 oci_agent.py instances --tenancy --all-regions --with-ips
    python3 oci_agent.py instances --tenancy --instances-csv instances.csv

    # just the compartment/VCN/overlap report
    python3 oci_agent.py network --recursive
    python3 oci_agent.py network --recursive --network-json net.json

    # same, but no interactive prompt at the end (cron / CI)
    python3 oci_agent.py all --recursive --no-chat

Scope
-----
--compartment-id sets the root, and --recursive walks down from it. Pass
--tenancy to set the root to your tenancy OCID and force recursive, i.e.
scan everything.

Compute and networking are REGIONAL services. A client pinned to one
region cannot see resources in another, so a tenancy-wide scan that only
covers one region will still look nearly empty. Add --all-regions to
sweep every region the tenancy is subscribed to.

Compartments you lack read access to are skipped rather than failing the
run, but the skips are counted and reported at the end, so "0 VCNs" is
distinguishable from "0 VCNs you're allowed to see".

    # interactive chat (default)
    python3 oci_agent.py
    python3 oci_agent.py chat

    # one-shot snapshot + diff
    python3 oci_agent.py snapshot --recursive
    python3 oci_agent.py snapshot --notification-topic-id ocid1.onstopic.oc1..xxxx

    # one-shot tenancy inventory to CSV
    python3 oci_agent.py resources --out resources.csv

    # ask a single question and exit
    python3 oci_agent.py chat -q "which instances changed this week?"

Inside the chat prompt, these are commands rather than questions:
    snapshot         run a snapshot+diff now
    explain          send the most recent diff to the agent for a summary
    network          compartment/VCN/subnet counts + CIDR overlap report
    explain network  send that report to the agent for interpretation
    resources        live tenancy inventory -> resources.csv
    exit             quit

Auth
----
Defaults to your local ~/.oci/config (Cloud Shell / CLI). Use
--instance-principal on an OCI Compute instance, or --resource-principal
inside OCI Functions (Functions does not support instance principals).

Prerequisites
-------------
    pip install oci

Policies, roughly:
    allow group AgentUsers to use generative-ai-agent-family in compartment <name>
    allow group AgentUsers to inspect all-resources in tenancy
    allow group AgentUsers to manage object-family in compartment <name>
"""

from __future__ import annotations

import argparse
import csv
import hashlib
import ipaddress
import json
import logging
import os
import sys
from datetime import datetime, timezone

import oci

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)
log = logging.getLogger("oci_agent")


# ---------------------------------------------------------------------------
# CONFIGURATION - every value can be overridden by an environment variable
# of the same name, or by the matching CLI flag.
# ---------------------------------------------------------------------------

# Agent OCID. Informational only: the runtime API is called against the
# ENDPOINT, not the agent itself. Kept here so the two stay together.
AGENT_ID = os.environ.get(
    "AGENT",
    "ocid1.genaiagent.oc1.eu-frankfurt-1."
    "amaaaaaabjoaylqa6ugqkiyw7kpqolyqhk4odiyut36t6hhos2mosz5n2req",
)

# Agent Endpoint OCID - this is the one the runtime client actually needs.
AGENT_ENDPOINT_ID = os.environ.get(
    "AGENT_ENDPOINT",
    "ocid1.genaiagentendpoint.oc1.eu-frankfurt-1."
    "amaaaaaabjoaylqadtqievgf46kgqrcacvllcgj2ehnp7jeip5xwlzczu3yq",
)

# Region must match where the agent endpoint lives.
REGION = os.environ.get("OCI_REGION", "eu-frankfurt-1")

# Tenancy OCID - used by the 'resources' inventory command.
TENANCY_ID = os.environ.get(
    "TENANCY_ID",
    "ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq",
)

# Compartment to snapshot, and where snapshots are stored.
COMPARTMENT_ID = os.environ.get(
    "COMPARTMENT_ID",
    "ocid1.compartment.oc1..aaaaaaaa55vwg5nzop5typ4dkc3y33ywb3zoru36o6yqojbhmzzw4a556w6a",
)
# Knowledge base data source OCID. Uploading the summary to the bucket
# does not update the agent; a data ingestion job has to re-index it.
DATA_SOURCE_ID = os.environ.get("DATA_SOURCE_ID", "")

BUCKET = os.environ.get("BUCKET", "oci-change-tracker")
NAMESPACE = os.environ.get("NAMESPACE", "froqh6dvllfq")

OCI_CONFIG_PROFILE = os.environ.get("OCI_CONFIG_PROFILE", "DEFAULT")
SHOULD_STREAM = False

# Object layout.
#
# Everything the knowledge base should index lives under KB_PREFIX, and
# NOTHING else does. The raw snapshots go under STATE_PREFIX instead.
#
# This separation is the whole point. A data source scoped to the bucket
# (or to no prefix) indexes latest.json and every history/*.json as well
# as the prose. Raw JSON chunks badly -- a chunk can carry a resource name
# without the fields next to it -- so the agent ends up able to list VCN
# names but unable to give their CIDRs, and able to report
# "compartment_count": 54 while being unable to list the compartments.
# Point the data source at the kb/ prefix and that whole failure mode
# disappears.
# Bumped whenever the summary gains facts the agent could not previously
# answer. Stamped into the report so a stale index is provable rather than
# inferred from which questions happen to fail.
REPORT_VERSION = 7

KB_PREFIX = "kb/"
STATE_PREFIX = "state/"

LATEST_SUMMARY_NAME = KB_PREFIX + "latest-summary.md"
LATEST_OBJECT_NAME = STATE_PREFIX + "latest.json"

# Written by older versions at the bucket root. Read for backwards
# compatibility and reported by the audit command as index polluters.
LEGACY_OBJECT_NAMES = ("latest.json", "latest-summary.md")
LEGACY_PREFIXES = ("history/", "summaries/")

# Resource types that count as "compute" for filtering the diff.
COMPUTE_RESOURCE_TYPES = {
    "compute_instance",
    "block_volume",
    "boot_volume",
    "volume_attachment",
    "boot_volume_attachment",
}

# Network resource types. These are also diffed, and they feed the CIDR
# overlap analysis.
NETWORK_RESOURCE_TYPES = {
    "vcn",
    "subnet",
    "local_peering_gateway",
    "drg",
    "drg_attachment",
    "internet_gateway",
    "nat_gateway",
    "service_gateway",
    "route_table",
    "security_list",
    "network_security_group",
}

# Everything the diff reports on.
TRACKED_RESOURCE_TYPES = COMPUTE_RESOURCE_TYPES | NETWORK_RESOURCE_TYPES


# ---------------------------------------------------------------------------
# Auth / client setup
# ---------------------------------------------------------------------------

def get_clients(auth_mode: str = "config", profile: str = OCI_CONFIG_PROFILE,
                region: str | None = REGION) -> dict:
    """Build every OCI SDK client this tool uses:

      agent          - Generative AI Agent runtime (chat)
      compute        - instances, volume attachments
      network        - VCNs, subnets, peering gateways, DRGs
      blockstorage   - block volumes, boot volumes
      identity       - compartments, availability domains
      object_storage - snapshot read/write
      ons            - change notifications
      search         - live tenancy resource inventory
      agent_mgmt     - knowledge base re-indexing (data ingestion jobs)

    auth_mode is one of:
      "config"             local ~/.oci/config (CLI / Cloud Shell)
      "instance_principal" running on an OCI Compute instance
      "resource_principal" running inside OCI Functions (Functions does NOT
                           support instance principals)
    """
    if auth_mode in ("instance_principal", "resource_principal"):
        if auth_mode == "resource_principal":
            log.info("Authenticating via Resource Principal (OCI Functions)")
            signer = oci.auth.signers.get_resource_principals_signer()
        else:
            log.info("Authenticating via Instance Principal")
            signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()

        clients = {
            "agent": oci.generative_ai_agent_runtime.GenerativeAiAgentRuntimeClient(
                config={}, signer=signer),
            "compute": oci.core.ComputeClient(config={}, signer=signer),
            "network": oci.core.VirtualNetworkClient(config={}, signer=signer),
            "blockstorage": oci.core.BlockstorageClient(config={}, signer=signer),
            "object_storage": oci.object_storage.ObjectStorageClient(config={}, signer=signer),
            "ons": oci.ons.NotificationDataPlaneClient(config={}, signer=signer),
            "identity": oci.identity.IdentityClient(config={}, signer=signer),
            "search": oci.resource_search.ResourceSearchClient(config={}, signer=signer),
            # Control plane: needed to re-index the knowledge base after an
            # upload. The runtime client above only chats; it cannot ingest.
            "agent_mgmt": oci.generative_ai_agent.GenerativeAiAgentClient(
                config={}, signer=signer),
        }
        if region:
            for c in clients.values():
                c.base_client.set_region(region)
        return clients

    log.info("Authenticating via local config file profile '%s'", profile)
    config = oci.config.from_file(profile_name=profile)
    if region:
        config["region"] = region
    return {
        "agent": oci.generative_ai_agent_runtime.GenerativeAiAgentRuntimeClient(config),
        "compute": oci.core.ComputeClient(config),
        "network": oci.core.VirtualNetworkClient(config),
        "blockstorage": oci.core.BlockstorageClient(config),
        "object_storage": oci.object_storage.ObjectStorageClient(config),
        "ons": oci.ons.NotificationDataPlaneClient(config),
        "identity": oci.identity.IdentityClient(config),
        "search": oci.resource_search.ResourceSearchClient(config),
        "agent_mgmt": oci.generative_ai_agent.GenerativeAiAgentClient(config),
    }


# ---------------------------------------------------------------------------
# Agent chat
# ---------------------------------------------------------------------------

def create_session(agent_client, agent_endpoint_id: str) -> str:
    """Create a chat session so the agent keeps context across turns."""
    response = agent_client.create_session(
        create_session_details=oci.generative_ai_agent_runtime.models.CreateSessionDetails(
            display_name="tenancy-qa-session",
            description="Session for asking questions about tenancy data",
        ),
        agent_endpoint_id=agent_endpoint_id,
    )
    return response.data.id


class ContentModerationRejected(Exception):
    """The agent endpoint's guardrail rejected the message.

    OCI Generative AI Agents can enable content moderation on an agent
    endpoint. When it fires the runtime returns a 400 rather than an
    answer, and it false-positives readily on ordinary infrastructure text
    -- resource names with underscores, OCIDs, IP addresses and CIDR
    blocks all look unusual to it. Raised as its own type so the chat loop
    can fall back to answering locally instead of printing a raw error.
    """


def _is_moderation_error(e: oci.exceptions.ServiceError) -> bool:
    blob = f"{getattr(e, 'code', '')} {getattr(e, 'message', '')}".lower()
    return e.status == 400 and ("inappropriate content" in blob
                                or "content moderation" in blob
                                or "guardrail" in blob)


def ask(agent_client, agent_endpoint_id: str, session_id: str, message: str):
    """Send one message to the agent. Returns (answer_text, citations)."""
    # The service rejects user messages over AGENT_MAX_CHARS with a 400.
    # Callers trim their payloads, but guard here too so no path can send
    # an oversized prompt and lose the whole run to a validation error.
    if len(message) > AGENT_MAX_CHARS:
        log.warning("Prompt is %d chars, over the %d limit; trimming.",
                    len(message), AGENT_MAX_CHARS)
        keep = AGENT_MAX_CHARS - 60
        message = message[:keep].rsplit("\n", 1)[0] + "\n\n[Trimmed to fit.]"

    chat_details = oci.generative_ai_agent_runtime.models.ChatDetails(
        user_message=message,
        session_id=session_id,
        should_stream=SHOULD_STREAM,
    )
    try:
        response = agent_client.chat(
            agent_endpoint_id=agent_endpoint_id,
            chat_details=chat_details,
        )
    except oci.exceptions.ServiceError as e:
        if _is_moderation_error(e):
            raise ContentModerationRejected(e.message) from e
        raise
    result = response.data

    answer_text = getattr(result, "message", None)
    if answer_text is not None and hasattr(answer_text, "content"):
        answer_text = getattr(answer_text.content, "text", None)
    if not answer_text:
        answer_text = str(result)

    citations = []
    try:
        for c in (result.citations or []):
            src_name = getattr(getattr(c, "source_location", None), "url", None) \
                or getattr(c, "source_text", None)
            if src_name:
                citations.append(src_name)
    except AttributeError:
        pass

    return answer_text, citations


def print_answer(answer: str, citations: list) -> None:
    print(f"\nAgent: {answer}\n")
    if citations:
        print("Sources:")
        for c in citations:
            print(f"  - {c}")
        print()


# ---------------------------------------------------------------------------
# Live tenancy resource inventory (bypasses agent + knowledge base)
# ---------------------------------------------------------------------------

def search_by_type(search_client, resource_types: list) -> list:
    """Resource Search for specific types, e.g. ["Vcn", "Instance"].

    Search is a separate authorization path from the per-compartment list
    APIs: `inspect all-resources in tenancy` lets Search return a resource
    even when list_vcns in that compartment is denied. So Search often
    sees resources the compartment walk cannot.
    """
    types_clause = ", ".join(resource_types)
    search_details = oci.resource_search.models.StructuredSearchDetails(
        query=f"query {types_clause} resources",
        type="Structured",
    )
    resources = []
    try:
        response = search_client.search_resources(search_details)
        resources.extend(response.data.items)
        while response.has_next_page:
            response = search_client.search_resources(
                search_details, page=response.next_page)
            resources.extend(response.data.items)
    except oci.exceptions.ServiceError as e:
        log.warning("Resource Search for %s failed: %s %s",
                    types_clause, e.status, e.code)
    return resources


def backfill_from_search(clients: dict, inventory: dict, compartments: dict,
                         region: str | None = None) -> dict:
    """Add resources that Resource Search can see but the per-compartment
    scan could not reach.

    Without this, a user whose policies allow Search but not per-compartment
    reads sees a near-empty report while `resources.csv` clearly lists the
    resources -- the exact mismatch that makes the report look broken.

    Backfilled entries carry less detail than a full list/get (Search
    returns name, type, state, compartment and region, not CIDR blocks or
    shape config), so they're marked with source="resource_search" and
    partial=True. CIDRs are then fetched per VCN where permitted, since
    overlap analysis is useless without them.
    """
    found = search_by_type(clients["search"], ["Vcn", "Subnet", "Instance"])
    if not found:
        return inventory

    type_map = {
        "vcn": "vcn",
        "subnet": "subnet",
        "instance": "compute_instance",
    }

    added = {"vcn": 0, "subnet": 0, "compute_instance": 0}
    for r in found:
        rid = getattr(r, "identifier", None)
        if not rid or rid in inventory:
            continue  # already have full detail from the compartment scan
        rtype = type_map.get((getattr(r, "resource_type", "") or "").lower())
        if not rtype:
            continue

        entry = {
            "resource_type": rtype,
            "display_name": getattr(r, "display_name", None),
            "lifecycle_state": getattr(r, "lifecycle_state", None),
            "compartment_id": getattr(r, "compartment_id", None),
            "region": getattr(r, "region", None) or region,
            "time_created": str(getattr(r, "time_created", "") or ""),
            "source": "resource_search",
            "partial": True,
        }

        # Overlap analysis needs CIDRs, which Search doesn't return. Try a
        # direct get on the resource -- often permitted even when listing
        # the whole compartment is not.
        try:
            if rtype == "vcn":
                v = clients["network"].get_vcn(rid).data
                cidrs = list(getattr(v, "cidr_blocks", None) or [])
                if not cidrs and getattr(v, "cidr_block", None):
                    cidrs = [v.cidr_block]
                entry["cidr_blocks"] = cidrs
                entry["partial"] = False
            elif rtype == "subnet":
                s = clients["network"].get_subnet(rid).data
                entry["cidr_block"] = s.cidr_block
                entry["vcn_id"] = s.vcn_id
                entry["prohibit_public_ip_on_vnic"] = s.prohibit_public_ip_on_vnic
                entry["availability_domain"] = s.availability_domain
                entry["partial"] = False
            elif rtype == "compute_instance":
                i = clients["compute"].get_instance(rid).data
                # Same record shape as the compartment-scan path: shape,
                # CPU/memory, image and boot config. Without this the
                # instances Search found would answer none of the
                # questions the ones it did not find can answer.
                region_hint = entry.get("region")
                entry.update(_instance_entry(i))
                entry["region"] = entry.get("region") or region_hint
                entry["source"] = "resource_search"
                entry["partial"] = False
        except oci.exceptions.ServiceError as e:
            if e.status in (401, 403, 404):
                _SKIPPED["auth"] += 1
                if rtype == "vcn":
                    entry["cidr_blocks"] = []
            else:
                raise

        inventory[rid] = entry
        added[rtype] += 1

        # Search knows about compartments the compartment walk may have
        # skipped; record them so counts and grouping stay coherent.
        cid = entry.get("compartment_id")
        if cid and cid not in compartments:
            compartments[cid] = {
                "name": f"(compartment {cid[-8:]})",
                "description": None,
                "lifecycle_state": None,
                "depth": 1,
                "accessible": False,
                "discovered_via": "resource_search",
            }

    total = sum(added.values())
    if total:
        log.info("Resource Search backfilled %d resource(s) the compartment "
                 "scan could not reach: %d VCN(s), %d subnet(s), %d instance(s)",
                 total, added["vcn"], added["subnet"], added["compute_instance"])
    return inventory


def list_all_resources(search_client) -> list:
    """Query every resource across every compartment via Resource Search.
    Requires a policy such as:
        allow group <YourGroup> to inspect all-resources in tenancy
    """
    search_details = oci.resource_search.models.StructuredSearchDetails(
        query="query all resources",
        type="Structured",
    )

    resources = []
    response = search_client.search_resources(search_details)
    resources.extend(response.data.items)
    while response.has_next_page:
        response = search_client.search_resources(
            search_details, page=response.next_page
        )
        resources.extend(response.data.items)

    return resources


def print_and_save_resources(resources: list, path: str = "resources.csv") -> None:
    print(f"\nFound {len(resources)} resources.\n")
    fields = ["display_name", "resource_type", "compartment_id",
              "lifecycle_state", "region", "identifier", "time_created"]

    with open(path, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(fields)
        for r in resources:
            row = [getattr(r, field, "") for field in fields]
            writer.writerow(row)
            print(f"  {str(row[1]):<28} {str(row[0]):<35} {str(row[3]):<12} {row[4]}")

    print(f"\nFull details saved to {path}\n")


# ---------------------------------------------------------------------------
# Fetch current compute state
# ---------------------------------------------------------------------------

def _is_tenancy_ocid(ocid: str) -> bool:
    return bool(ocid) and ocid.startswith("ocid1.tenancy.")


def list_compartment_details(identity_client, root_compartment_id: str,
                             recursive: bool) -> dict:
    """Return {compartment_id: {name, description, lifecycle_state, depth}}
    for the root plus, if recursive, every descendant.

    When the root IS the tenancy OCID, OCI lets us pull the entire
    compartment tree in one paginated call via compartment_id_in_subtree.
    That constraint is why the manual walk exists at all -- it only applies
    to non-tenancy roots, where subtree is rejected.
    """
    details = {}

    if _is_tenancy_ocid(root_compartment_id):
        try:
            tenancy = identity_client.get_tenancy(root_compartment_id).data
            root_name = tenancy.name
        except oci.exceptions.ServiceError:
            root_name = "(tenancy root)"
        details[root_compartment_id] = {
            "name": root_name,
            "description": "tenancy root compartment",
            "lifecycle_state": "ACTIVE",
            "depth": 0,
        }

        if not recursive:
            return details

        log.info("Root is the tenancy -- pulling the full compartment subtree")
        all_comps = oci.pagination.list_call_get_all_results(
            identity_client.list_compartments,
            root_compartment_id,
            compartment_id_in_subtree=True,
            access_level="ANY",
            lifecycle_state="ACTIVE",
        ).data

        # ANY returns every compartment in the tree, including ones your
        # policies don't let you read. ACCESSIBLE returns only the ones you
        # can actually query. Taking both lets us show the true compartment
        # count while only spending API calls on the readable subset --
        # otherwise every inaccessible compartment costs ~12 failed calls.
        accessible_ids = set()
        try:
            acc = oci.pagination.list_call_get_all_results(
                identity_client.list_compartments,
                root_compartment_id,
                compartment_id_in_subtree=True,
                access_level="ACCESSIBLE",
                lifecycle_state="ACTIVE",
            ).data
            accessible_ids = {c.id for c in acc}
        except oci.exceptions.ServiceError as e:
            log.warning("Could not determine accessible compartments (%s); "
                        "will attempt all of them.", e.code)
            accessible_ids = {c.id for c in all_comps}

        parent_of = {c.id: c.compartment_id for c in all_comps}
        for c in all_comps:
            # Depth = how many hops up to the tenancy root.
            depth, cur, guard = 0, c.id, 0
            while cur in parent_of and guard < 50:
                cur = parent_of[cur]
                depth += 1
                guard += 1
            details[c.id] = {
                "name": c.name,
                "description": c.description,
                "lifecycle_state": c.lifecycle_state,
                "depth": depth,
                "accessible": c.id in accessible_ids,
            }

        n_denied = len([d for d in details.values() if not d.get("accessible", True)])
        if n_denied:
            log.warning("%d of %d compartment(s) are not readable with your "
                        "current policies and will be skipped.",
                        n_denied, len(details))
        return details

    try:
        root = identity_client.get_compartment(root_compartment_id).data
        details[root.id] = {
            "name": root.name,
            "description": root.description,
            "lifecycle_state": root.lifecycle_state,
            "depth": 0,
        }
    except oci.exceptions.ServiceError:
        # We may lack read on the root itself; keep going.
        details[root_compartment_id] = {
            "name": "(root)", "description": None,
            "lifecycle_state": None, "depth": 0,
        }

    if not recursive:
        return details

    to_visit = [(root_compartment_id, 0)]
    while to_visit:
        cid, depth = to_visit.pop()
        children = oci.pagination.list_call_get_all_results(
            identity_client.list_compartments,
            cid,
            lifecycle_state="ACTIVE",
        ).data
        for child in children:
            details[child.id] = {
                "name": child.name,
                "description": child.description,
                "lifecycle_state": child.lifecycle_state,
                "depth": depth + 1,
            }
            to_visit.append((child.id, depth + 1))
    return details


def fetch_vcns(network_client, compartment_ids: list) -> dict:
    inventory = {}
    for cid in compartment_ids:
        items = _safe_list(network_client.list_vcns, compartment_id=cid)
        for vcn in items:
            # cidr_block is the legacy single-CIDR field; cidr_blocks is the
            # modern list (a VCN can carry several). Normalise to a list.
            cidrs = list(getattr(vcn, "cidr_blocks", None) or [])
            if not cidrs and getattr(vcn, "cidr_block", None):
                cidrs = [vcn.cidr_block]
            inventory[vcn.id] = {
                "resource_type": "vcn",
                "display_name": vcn.display_name,
                "lifecycle_state": vcn.lifecycle_state,
                "cidr_blocks": cidrs,
                "ipv6_cidr_blocks": list(getattr(vcn, "ipv6_cidr_blocks", None) or []),
                "dns_label": vcn.dns_label,
                "vcn_domain_name": getattr(vcn, "vcn_domain_name", None),
                "compartment_id": vcn.compartment_id,
                "time_created": str(vcn.time_created),
                "freeform_tags": vcn.freeform_tags or {},
                "defined_tags": vcn.defined_tags or {},
            }
    return inventory


def fetch_subnets(network_client, compartment_ids: list) -> dict:
    inventory = {}
    for cid in compartment_ids:
        items = _safe_list(network_client.list_subnets, compartment_id=cid)
        for sn in items:
            inventory[sn.id] = {
                "resource_type": "subnet",
                "display_name": sn.display_name,
                "lifecycle_state": sn.lifecycle_state,
                "cidr_block": sn.cidr_block,
                "ipv6_cidr_block": getattr(sn, "ipv6_cidr_block", None),
                "vcn_id": sn.vcn_id,
                "availability_domain": sn.availability_domain,  # None = regional
                "prohibit_public_ip_on_vnic": sn.prohibit_public_ip_on_vnic,
                "route_table_id": sn.route_table_id,
                "security_list_ids": list(sn.security_list_ids or []),
                "compartment_id": sn.compartment_id,
                "time_created": str(sn.time_created),
                "freeform_tags": sn.freeform_tags or {},
                "defined_tags": sn.defined_tags or {},
            }
    return inventory


def fetch_peering_and_drgs(network_client, compartment_ids: list,
                           known_vcns: dict | None = None) -> dict:
    """Local peering gateways, DRGs and DRG attachments. These matter for
    overlap analysis: an overlapping CIDR only actually breaks something
    once you try to peer or route between the two VCNs.

    `known_vcns` lets the caller pass the VCNs already fetched, so LPG
    lookup doesn't re-list VCNs in every compartment a second time.
    """
    inventory = {}
    vcns_by_compartment = {}
    if known_vcns:
        for vid, v in known_vcns.items():
            vcns_by_compartment.setdefault(v.get("compartment_id"), []).append(vid)

    for cid in compartment_ids:
        try:
            drgs = _safe_list(network_client.list_drgs, compartment_id=cid)
            for drg in drgs:
                inventory[drg.id] = {
                    "resource_type": "drg",
                    "display_name": drg.display_name,
                    "lifecycle_state": drg.lifecycle_state,
                    "compartment_id": drg.compartment_id,
                    "time_created": str(drg.time_created),
                }

            attachments = _safe_list(network_client.list_drg_attachments, compartment_id=cid)
            for att in attachments:
                inventory[att.id] = {
                    "resource_type": "drg_attachment",
                    "display_name": att.display_name,
                    "lifecycle_state": att.lifecycle_state,
                    "drg_id": att.drg_id,
                    "vcn_id": getattr(att, "vcn_id", None),
                    "compartment_id": att.compartment_id,
                    "time_created": str(att.time_created),
                }
        except oci.exceptions.ServiceError as e:
            log.warning("Skipping DRGs in %s: %s", cid, e.code)

        # LPGs are listed per VCN. Reuse the VCNs we already fetched rather
        # than listing them a second time in every compartment.
        try:
            if known_vcns is not None:
                vcn_ids = vcns_by_compartment.get(cid, [])
            else:
                vcn_ids = [v.id for v in _safe_list(network_client.list_vcns,
                                                    compartment_id=cid)]
            for vcn_id in vcn_ids:
                lpgs = _safe_list(network_client.list_local_peering_gateways,
                                  compartment_id=cid, vcn_id=vcn_id)
                for lpg in lpgs:
                    inventory[lpg.id] = {
                        "resource_type": "local_peering_gateway",
                        "display_name": lpg.display_name,
                        "lifecycle_state": lpg.lifecycle_state,
                        "vcn_id": lpg.vcn_id,
                        "peering_status": lpg.peering_status,
                        "peer_advertised_cidr": getattr(lpg, "peer_advertised_cidr", None),
                        "peer_id": getattr(lpg, "peer_id", None),
                        "compartment_id": lpg.compartment_id,
                        "time_created": str(lpg.time_created),
                    }
        except oci.exceptions.ServiceError as e:
            log.warning("Skipping LPGs in %s: %s", cid, e.code)

    return inventory


def fetch_gateways(network_client, compartment_ids: list) -> dict:
    """Internet, NAT and service gateways.

    None of these were collected before, so questions about how a subnet
    reaches the internet -- or whether it can at all -- had nothing to
    retrieve. They are the other half of the connectivity picture that
    LPGs and DRGs only partly cover.
    """
    inventory = {}
    specs = (
        ("internet_gateway", network_client.list_internet_gateways),
        ("nat_gateway", network_client.list_nat_gateways),
        ("service_gateway", network_client.list_service_gateways),
    )
    for cid in compartment_ids:
        for rtype, fn in specs:
            for gw in _safe_list(fn, compartment_id=cid):
                inventory[gw.id] = {
                    "resource_type": rtype,
                    "display_name": gw.display_name,
                    "lifecycle_state": gw.lifecycle_state,
                    "vcn_id": getattr(gw, "vcn_id", None),
                    "compartment_id": gw.compartment_id,
                    "is_enabled": getattr(gw, "is_enabled", None),
                    "nat_ip": getattr(gw, "nat_ip", None),
                    "block_traffic": getattr(gw, "block_traffic", None),
                    "time_created": str(getattr(gw, "time_created", "") or ""),
                }
    return inventory


def fetch_route_tables(network_client, compartment_ids: list) -> dict:
    """Route tables, summarised by their rules.

    The full rule list is kept but flattened to destination -> target type,
    which is what "how does this subnet reach the internet" actually needs.
    """
    inventory = {}
    for cid in compartment_ids:
        for rt in _safe_list(network_client.list_route_tables, compartment_id=cid):
            rules = []
            for r in (rt.route_rules or []):
                rules.append({
                    "destination": getattr(r, "destination", None),
                    "destination_type": getattr(r, "destination_type", None),
                    "network_entity_id": getattr(r, "network_entity_id", None),
                    "description": getattr(r, "description", None),
                })
            inventory[rt.id] = {
                "resource_type": "route_table",
                "display_name": rt.display_name,
                "lifecycle_state": rt.lifecycle_state,
                "vcn_id": rt.vcn_id,
                "compartment_id": rt.compartment_id,
                "route_rules": rules,
                "rule_count": len(rules),
                "has_default_route": any(
                    r["destination"] == "0.0.0.0/0" for r in rules),
                "time_created": str(getattr(rt, "time_created", "") or ""),
            }
    return inventory


def _port_range(pr) -> str:
    if pr is None:
        return "all ports"
    lo, hi = getattr(pr, "min", None), getattr(pr, "max", None)
    if lo is None and hi is None:
        return "all ports"
    return f"port {lo}" if lo == hi else f"ports {lo}-{hi}"


def _protocol_name(p) -> str:
    return {"1": "ICMP", "6": "TCP", "17": "UDP", "58": "ICMPv6",
            "all": "all protocols"}.get(str(p), f"protocol {p}")


def _summarise_rule(r, egress: bool) -> dict:
    """Flatten one security rule to the facts a person asks about."""
    where = (getattr(r, "destination", None) if egress
             else getattr(r, "source", None))
    opts = getattr(r, "tcp_options", None) or getattr(r, "udp_options", None)
    ports = _port_range(getattr(opts, "destination_port_range", None)) if opts else "all ports"
    return {
        "direction": "egress" if egress else "ingress",
        "cidr": where,
        "protocol": _protocol_name(getattr(r, "protocol", None)),
        "ports": ports,
        "stateless": bool(getattr(r, "is_stateless", False)),
        "open_to_internet": (not egress) and where in ("0.0.0.0/0", "::/0"),
        "description": getattr(r, "description", None),
    }


def fetch_security_rules(network_client, compartment_ids: list) -> dict:
    """Security lists and network security groups, with their rules.

    The derived flag that matters is open_to_internet: an ingress rule
    from 0.0.0.0/0. That is the question people actually ask ("is anything
    exposed to the internet"), and it cannot be answered by counting.
    """
    inventory = {}
    for cid in compartment_ids:
        for sl in _safe_list(network_client.list_security_lists, compartment_id=cid):
            rules = ([_summarise_rule(r, False) for r in (sl.ingress_security_rules or [])]
                     + [_summarise_rule(r, True) for r in (sl.egress_security_rules or [])])
            inventory[sl.id] = {
                "resource_type": "security_list",
                "display_name": sl.display_name,
                "lifecycle_state": sl.lifecycle_state,
                "vcn_id": sl.vcn_id,
                "compartment_id": sl.compartment_id,
                "rules": rules,
                "open_rules": [r for r in rules if r["open_to_internet"]],
                "time_created": str(getattr(sl, "time_created", "") or ""),
            }

        for nsg in _safe_list(network_client.list_network_security_groups,
                              compartment_id=cid):
            raw = _safe_list(network_client.list_network_security_group_security_rules,
                             network_security_group_id=nsg.id)
            rules = [_summarise_rule(r, getattr(r, "direction", "") == "EGRESS")
                     for r in raw]
            inventory[nsg.id] = {
                "resource_type": "network_security_group",
                "display_name": nsg.display_name,
                "lifecycle_state": nsg.lifecycle_state,
                "vcn_id": nsg.vcn_id,
                "compartment_id": nsg.compartment_id,
                "rules": rules,
                "open_rules": [r for r in rules if r["open_to_internet"]],
                "time_created": str(getattr(nsg, "time_created", "") or ""),
            }
    return inventory


def list_compartments(identity_client, root_compartment_id: str, recursive: bool) -> list:
    """Return root_compartment_id plus, if recursive, every descendant.

    compartment_id_in_subtree=True only works when the compartment passed
    is the tenancy OCID, so for an arbitrary sub-compartment we walk the
    tree manually: list direct children, then recurse into each child.
    """
    if not recursive:
        return [root_compartment_id]

    comps = [root_compartment_id]
    to_visit = [root_compartment_id]
    while to_visit:
        cid = to_visit.pop()
        children = oci.pagination.list_call_get_all_results(
            identity_client.list_compartments,
            cid,
            lifecycle_state="ACTIVE",
        ).data
        for child in children:
            comps.append(child.id)
            to_visit.append(child.id)
    return comps


# Counts calls skipped because of permissions, so an empty result can be
# distinguished from an inaccessible one.
_SKIPPED = {"auth": 0, "notfound": 0, "detail": {}}


def _reset_skips() -> None:
    _SKIPPED["auth"] = 0
    _SKIPPED["notfound"] = 0
    _SKIPPED["detail"] = {}


def _safe_list(list_fn, *args, **kwargs) -> list:
    """Paginate a list_* call, but tolerate compartments we can't read.

    At tenancy scope you will almost always hit compartments where your
    policies don't grant access, or services that aren't subscribed in the
    region. Those should skip, not abort a whole tenancy scan -- but they
    ARE counted, because "0 VCNs" and "0 VCNs you're allowed to see" look
    identical in the output otherwise.
    """
    name = getattr(list_fn, "__name__", str(list_fn))
    try:
        return oci.pagination.list_call_get_all_results(list_fn, *args, **kwargs).data
    except oci.exceptions.ServiceError as e:
        if e.status in (401, 403):
            _SKIPPED["auth"] += 1
            _SKIPPED["detail"][name] = _SKIPPED["detail"].get(name, 0) + 1
            log.debug("Permission denied on %s (%s %s)", name, e.status, e.code)
            return []
        if e.status == 404:
            _SKIPPED["notfound"] += 1
            _SKIPPED["detail"][name] = _SKIPPED["detail"].get(name, 0) + 1
            log.debug("Not found / not authorized on %s (%s)", name, e.code)
            return []
        raise


def report_skips() -> None:
    """Tell the user when results were filtered by permissions."""
    total = _SKIPPED["auth"] + _SKIPPED["notfound"]
    if not total:
        return
    log.warning("%d list call(s) returned nothing you're authorized to see "
                "(%d denied, %d not-found/not-authorized). Counts above are "
                "PARTIAL.", total, _SKIPPED["auth"], _SKIPPED["notfound"])
    for name, count in sorted(_SKIPPED["detail"].items(), key=lambda kv: -kv[1]):
        log.warning("    %-40s %d skipped", name, count)
    log.warning("")
    log.warning("OCI returns 404 NotAuthorizedOrNotFound rather than 403 for "
                "compartments you have no policy on, so these are almost")
    log.warning("always missing policies, not missing resources. Ask a "
                "tenancy admin for a read-only grant, e.g.:")
    log.warning("    allow group <your-group> to read all-resources in tenancy")
    log.warning("or, scoped to one compartment:")
    log.warning("    allow group <your-group> to read all-resources in "
                "compartment <name>")


def fetch_instance_vnics(compute_client, network_client, compartment_ids: list) -> dict:
    """Map instance_id -> primary VNIC details (private/public IP, subnet).

    Costs one list call per compartment plus one get per VNIC, so it's
    behind a flag rather than always on.
    """
    vnics_by_instance = {}
    for cid in compartment_ids:
        attachments = _safe_list(compute_client.list_vnic_attachments, compartment_id=cid)
        for att in attachments:
            if att.lifecycle_state != "ATTACHED" or not att.vnic_id:
                continue
            try:
                vnic = network_client.get_vnic(att.vnic_id).data
            except oci.exceptions.ServiceError as e:
                if e.status in (401, 403, 404):
                    _SKIPPED["auth"] += 1
                    continue
                raise
            # Keep the primary VNIC; secondaries are extra detail we skip.
            if vnic.is_primary or att.instance_id not in vnics_by_instance:
                vnics_by_instance[att.instance_id] = {
                    "private_ip": vnic.private_ip,
                    "public_ip": vnic.public_ip,
                    "hostname_label": vnic.hostname_label,
                    "subnet_id": vnic.subnet_id,
                    "nsg_ids": list(getattr(vnic, "nsg_ids", None) or []),
                }
    return vnics_by_instance


def _shape_config_dict(inst) -> dict | None:
    """Every field OCI exposes on InstanceShapeConfig, not just OCPU/memory.

    `ocpus` alone does not answer "how many CPUs" -- an OCPU is a physical
    core and `vcpus` is the thread count users actually see in the console
    and in `nproc`, usually 2x the OCPU count. Burstable instances add
    baseline_ocpu_utilization, without which "1 OCPU" overstates what the
    instance is actually allowed to use.
    """
    sc = getattr(inst, "shape_config", None)
    if sc is None:
        return None
    return {
        "ocpus": getattr(sc, "ocpus", None),
        "vcpus": getattr(sc, "vcpus", None),
        "memory_in_gbs": getattr(sc, "memory_in_gbs", None),
        "baseline_ocpu_utilization": getattr(sc, "baseline_ocpu_utilization", None),
        "processor_description": getattr(sc, "processor_description", None),
        "networking_bandwidth_in_gbps": getattr(sc, "networking_bandwidth_in_gbps", None),
        "max_vnic_attachments": getattr(sc, "max_vnic_attachments", None),
        "gpus": getattr(sc, "gpus", None),
        "gpu_description": getattr(sc, "gpu_description", None),
        "local_disks": getattr(sc, "local_disks", None),
        "local_disks_total_size_in_gbs": getattr(sc, "local_disks_total_size_in_gbs", None),
        "local_disk_description": getattr(sc, "local_disk_description", None),
    }


def _source_details_dict(inst) -> dict:
    """Where the instance booted from.

    Instance.source_details is InstanceSourceViaImageDetails (source_type
    "image", carrying image_id and the boot volume size chosen at launch)
    or InstanceSourceViaBootVolumeDetails (source_type "bootVolume", no
    image at all). Instance.image_id is the deprecated flat field; it is
    still populated, so it is used as a fallback.
    """
    sd = getattr(inst, "source_details", None)
    out = {
        "source_type": getattr(sd, "source_type", None),
        "image_id": getattr(sd, "image_id", None) or getattr(inst, "image_id", None),
        "boot_volume_id": getattr(sd, "boot_volume_id", None),
        "boot_volume_size_in_gbs": getattr(sd, "boot_volume_size_in_gbs", None),
        "boot_volume_vpus_per_gb": getattr(sd, "boot_volume_vpus_per_gb", None),
        "kms_key_id": getattr(sd, "kms_key_id", None),
    }
    return {k: v for k, v in out.items() if v is not None}


def _instance_entry(inst) -> dict:
    """One inventory record for a compute instance.

    Shared by the per-compartment list path and the Resource Search
    backfill path so the two cannot drift apart -- previously the backfill
    recorded a thinner record, and which fields an instance had depended
    on which code path happened to find it.
    """
    lo = getattr(inst, "launch_options", None)
    ac = getattr(inst, "agent_config", None)
    io_ = getattr(inst, "instance_options", None)
    av = getattr(inst, "availability_config", None)
    meta = getattr(inst, "metadata", None) or {}

    entry = {
        "resource_type": "compute_instance",
        "display_name": inst.display_name,
        "lifecycle_state": inst.lifecycle_state,
        "shape": inst.shape,
        "availability_domain": inst.availability_domain,
        "compartment_id": inst.compartment_id,
        "fault_domain": inst.fault_domain,
        "region": getattr(inst, "region", None),
        "time_created": str(inst.time_created),
        "freeform_tags": inst.freeform_tags or {},
        "defined_tags": inst.defined_tags or {},
        "shape_config": _shape_config_dict(inst),
        "dedicated_vm_host_id": getattr(inst, "dedicated_vm_host_id", None),
        "capacity_reservation_id": getattr(inst, "capacity_reservation_id", None),
        "time_maintenance_reboot_due": (
            str(inst.time_maintenance_reboot_due)
            if getattr(inst, "time_maintenance_reboot_due", None) else None),
        "launch_mode": getattr(inst, "launch_mode", None),
        "launch_options": {
            "boot_volume_type": getattr(lo, "boot_volume_type", None),
            "network_type": getattr(lo, "network_type", None),
            "firmware": getattr(lo, "firmware", None),
            "remote_data_volume_type": getattr(lo, "remote_data_volume_type", None),
            "is_pv_encryption_in_transit_enabled": getattr(
                lo, "is_pv_encryption_in_transit_enabled", None),
        } if lo else None,
        "agent_config": {
            "is_monitoring_disabled": getattr(ac, "is_monitoring_disabled", None),
            "is_management_disabled": getattr(ac, "is_management_disabled", None),
            "are_all_plugins_disabled": getattr(ac, "are_all_plugins_disabled", None),
            "plugins": [
                {"name": getattr(p, "name", None), "desired_state": getattr(p, "desired_state", None)}
                for p in (getattr(ac, "plugins_config", None) or [])
            ],
        } if ac else None,
        "instance_options": {
            "are_legacy_imds_endpoints_disabled": getattr(
                io_, "are_legacy_imds_endpoints_disabled", None),
        } if io_ else None,
        "availability_config": {
            "recovery_action": getattr(av, "recovery_action", None),
            "is_live_migration_preferred": getattr(av, "is_live_migration_preferred", None),
        } if av else None,
        # SSH keys and cloud-init are large and sensitive; record only that
        # they exist so the snapshot stays diffable and safe to upload.
        "has_ssh_authorized_keys": bool(meta.get("ssh_authorized_keys")),
        "has_user_data": bool(meta.get("user_data")),
    }
    entry.update(_source_details_dict(inst))
    return entry


def resolve_images(compute_client, inventory: dict) -> dict:
    """Turn image OCIDs into image names and OS versions.

    An OCID is useless to a vector search: nobody asks "what is running on
    ocid1.image.oc1...". Resolving each distinct image once gives the
    knowledge base the words people actually type -- "Oracle Linux",
    "Ubuntu", "8.10", "Windows". Images are shared across instances, so
    this is a handful of calls, not one per instance.
    """
    image_ids = {r.get("image_id") for r in inventory.values()
                 if r.get("resource_type") == "compute_instance" and r.get("image_id")}
    if not image_ids:
        return inventory

    cache: dict[str, dict] = {}
    for iid in image_ids:
        try:
            img = compute_client.get_image(iid).data
            cache[iid] = {
                "image_name": img.display_name,
                "operating_system": img.operating_system,
                "operating_system_version": img.operating_system_version,
                "image_size_in_mbs": getattr(img, "size_in_mbs", None),
                "image_created": str(getattr(img, "time_created", "") or "") or None,
            }
        except oci.exceptions.ServiceError as e:
            if e.status in (401, 403, 404):
                # Custom image deleted, or in a compartment we cannot read.
                _SKIPPED["notfound" if e.status == 404 else "auth"] += 1
                cache[iid] = {"image_name": None, "operating_system": None,
                              "operating_system_version": None}
                continue
            raise

    resolved = 0
    for r in inventory.values():
        info = cache.get(r.get("image_id"))
        if info:
            r.update(info)
            resolved += int(bool(info.get("image_name")))
    log.info("Resolved %d image(s) to names/OS for %d instance(s)",
             len(cache), resolved)
    return inventory


def fetch_instances(compute_client, compartment_ids: list) -> dict:
    inventory = {}
    for cid in compartment_ids:
        items = _safe_list(compute_client.list_instances, compartment_id=cid)
        for inst in items:
            inventory[inst.id] = _instance_entry(inst)
    return inventory


def fetch_block_volumes(blockstorage_client, compartment_ids: list) -> dict:
    inventory = {}
    for cid in compartment_ids:
        items = _safe_list(blockstorage_client.list_volumes, compartment_id=cid)
        for vol in items:
            inventory[vol.id] = {
                "resource_type": "block_volume",
                "display_name": vol.display_name,
                "lifecycle_state": vol.lifecycle_state,
                "size_in_gbs": vol.size_in_gbs,
                "vpus_per_gb": vol.vpus_per_gb,
                "availability_domain": vol.availability_domain,
                "compartment_id": vol.compartment_id,
                "time_created": str(vol.time_created),
                "is_hydrated": getattr(vol, "is_hydrated", None),
                "kms_key_id": vol.kms_key_id,
                "freeform_tags": vol.freeform_tags or {},
                "defined_tags": vol.defined_tags or {},
            }
    return inventory


def fetch_boot_volumes_full(blockstorage_client, availability_domains: list,
                            compartment_ids: list) -> dict:
    """Boot volumes are listed per Availability Domain + compartment."""
    inventory = {}
    for cid in compartment_ids:
        for ad in availability_domains:
            items = _safe_list(blockstorage_client.list_boot_volumes,
                               availability_domain=ad, compartment_id=cid)
            for bv in items:
                inventory[bv.id] = {
                    "resource_type": "boot_volume",
                    "display_name": bv.display_name,
                    "lifecycle_state": bv.lifecycle_state,
                    "size_in_gbs": bv.size_in_gbs,
                    "vpus_per_gb": bv.vpus_per_gb,
                    "availability_domain": bv.availability_domain,
                    "compartment_id": bv.compartment_id,
                    "time_created": str(bv.time_created),
                    "kms_key_id": bv.kms_key_id,
                    "freeform_tags": bv.freeform_tags or {},
                    "defined_tags": bv.defined_tags or {},
                }
    return inventory


def fetch_boot_volume_attachments(compute_client, availability_domains: list,
                                  compartment_ids: list) -> dict:
    """Boot volume attachments: the only link between an instance and its
    boot volume.

    Without these, the boot volume size for an instance can only come from
    source_details.boot_volume_size_in_gbs, which is the size requested at
    LAUNCH. That field is absent entirely for instances launched from an
    existing boot volume, and goes stale the moment anyone resizes the
    volume. Listed per AD + compartment, like boot volumes themselves.
    """
    inventory = {}
    for cid in compartment_ids:
        for ad in availability_domains:
            items = _safe_list(compute_client.list_boot_volume_attachments,
                               availability_domain=ad, compartment_id=cid)
            for att in items:
                inventory[att.id] = {
                    "resource_type": "boot_volume_attachment",
                    "display_name": att.display_name,
                    "lifecycle_state": att.lifecycle_state,
                    "instance_id": att.instance_id,
                    "boot_volume_id": att.boot_volume_id,
                    "compartment_id": att.compartment_id,
                    "availability_domain": att.availability_domain,
                    "time_created": str(att.time_created),
                }
    return inventory


def derive_relationships(inventory: dict) -> dict:
    """Resolve the cross-references that questions actually follow.

    Retrieval cannot join two facts that live in different sentences, so
    every relationship a question depends on -- which subnet an instance
    sits in, which VCN a gateway belongs to, whether a volume is attached
    to anything -- has to be resolved into the record before rendering.
    """
    names = {rid: r.get("display_name") for rid, r in inventory.items()}
    subnets = {rid: r for rid, r in inventory.items()
               if r.get("resource_type") == "subnet"}

    for rid, r in inventory.items():
        rt = r.get("resource_type")

        if rt == "compute_instance":
            sn = subnets.get(r.get("subnet_id"))
            if sn:
                r["subnet_name"] = sn.get("display_name")
                r["subnet_cidr"] = sn.get("cidr_block")
                r["vcn_id"] = sn.get("vcn_id")
                r["vcn_name"] = names.get(sn.get("vcn_id"))
                r["is_in_public_subnet"] = not sn.get("prohibit_public_ip_on_vnic")
            r["is_internet_facing"] = bool(r.get("public_ip"))

        elif rt in ("block_volume", "boot_volume"):
            # Set by link_boot_volumes when an attachment exists.
            r["is_attached"] = bool(r.get("attached_instance_name"))
            r["is_encrypted_with_cmk"] = bool(r.get("kms_key_id"))

        elif rt in ("internet_gateway", "nat_gateway", "service_gateway",
                    "route_table", "security_list", "network_security_group",
                    "subnet", "local_peering_gateway"):
            if r.get("vcn_id"):
                r["vcn_name"] = names.get(r["vcn_id"])

    # Which VCNs can reach the internet, and how.
    for rid, r in inventory.items():
        if r.get("resource_type") != "vcn":
            continue
        gws = [g for g in inventory.values()
               if g.get("vcn_id") == rid
               and g.get("resource_type") in ("internet_gateway", "nat_gateway",
                                              "service_gateway")]
        r["gateways"] = [{"type": g["resource_type"], "name": g.get("display_name")}
                         for g in gws]
        r["has_internet_gateway"] = any(
            g["resource_type"] == "internet_gateway" for g in gws)
        r["has_nat_gateway"] = any(
            g["resource_type"] == "nat_gateway" for g in gws)
    return inventory


def link_boot_volumes(inventory: dict) -> dict:
    """Copy the attached boot volume's real size onto each instance.

    Resolved once here rather than at render time so every consumer --
    summary, CSV, console report, the local answer fallback -- reports the
    same number.
    """
    linked = 0
    for att in list(inventory.values()):
        if att.get("resource_type") != "boot_volume_attachment":
            continue
        if att.get("lifecycle_state") != "ATTACHED":
            continue
        inst = inventory.get(att.get("instance_id"))
        bv = inventory.get(att.get("boot_volume_id"))
        if not inst or inst.get("resource_type") != "compute_instance":
            continue
        inst["boot_volume_id"] = att.get("boot_volume_id")
        if bv:
            inst["boot_volume_name"] = bv.get("display_name")
            inst["boot_volume_size_in_gbs_actual"] = bv.get("size_in_gbs")
            inst["boot_volume_vpus_per_gb"] = bv.get("vpus_per_gb")
            inst["boot_volume_state"] = bv.get("lifecycle_state")
            # Reverse link, so a question that starts from the volume
            # ("how big is Hub_instance (Boot Volume)") can be answered
            # without first knowing which instance owns it.
            bv["attached_instance_name"] = inst.get("display_name")
            bv["attached_instance_id"] = att.get("instance_id")
            linked += 1

    # Same for block volumes, via the regular volume attachments.
    for att in list(inventory.values()):
        if att.get("resource_type") != "volume_attachment":
            continue
        if att.get("lifecycle_state") != "ATTACHED":
            continue
        inst = inventory.get(att.get("instance_id"))
        vol = inventory.get(att.get("volume_id"))
        if not vol or not inst:
            continue
        vol["attached_instance_name"] = inst.get("display_name")
        vol["attached_instance_id"] = att.get("instance_id")
        inst.setdefault("attached_block_volumes", []).append({
            "name": vol.get("display_name"),
            "size_in_gbs": vol.get("size_in_gbs"),
            "id": att.get("volume_id"),
        })
    if linked:
        log.info("Linked %d instance(s) to their boot volume", linked)
    return inventory


def fetch_volume_attachments(compute_client, compartment_ids: list) -> dict:
    inventory = {}
    for cid in compartment_ids:
        items = _safe_list(compute_client.list_volume_attachments, compartment_id=cid)
        for att in items:
            inventory[att.id] = {
                "resource_type": "volume_attachment",
                "display_name": att.display_name,
                "lifecycle_state": att.lifecycle_state,
                "instance_id": att.instance_id,
                "volume_id": att.volume_id,
                "attachment_type": att.attachment_type,
                "compartment_id": att.compartment_id,
                "time_created": str(att.time_created),
            }
    return inventory


def list_subscribed_regions(identity_client, tenancy_id: str) -> list:
    """Every region this tenancy is subscribed to. Compute and networking
    are REGIONAL services: a client pinned to eu-frankfurt-1 cannot see a
    VCN in us-ashburn-1, which is the usual reason a scan comes back
    almost empty."""
    try:
        subs = identity_client.list_region_subscriptions(tenancy_id).data
        return [s.region_name for s in subs]
    except oci.exceptions.ServiceError as e:
        log.warning("Could not list region subscriptions (%s %s); "
                    "staying in the current region.", e.status, e.code)
        return []


def build_inventory_multi_region(regions: list, root_compartment_id: str,
                                 recursive: bool, auth_mode: str = "config",
                                 profile: str = OCI_CONFIG_PROFILE,
                                 base_clients: dict | None = None) -> dict:
    """Run build_inventory once per region and merge, stamping each
    resource with the region it came from. Compartments are global, so
    they're only enumerated once."""
    merged = {}
    compartments = {}
    per_region = {}

    for region in regions:
        log.info("=== Region: %s ===", region)
        clients = get_clients(auth_mode, profile, region)
        snap = build_inventory(clients, root_compartment_id, recursive)

        compartments = compartments or snap.get("compartments", {})
        for rid, res in snap["resources"].items():
            res["region"] = region
            merged[rid] = res
        per_region[region] = len(snap["resources"])
        log.info("Region %s: %d resource(s)", region, len(snap["resources"]))

    return {
        "collected_at": datetime.now(timezone.utc).isoformat(),
        "root_compartment_id": root_compartment_id,
        "regions": regions,
        "resources_per_region": per_region,
        "compartments": compartments,
        "compartment_count": len(compartments),
        "resources": merged,
    }


def build_inventory(clients: dict, root_compartment_id: str, recursive: bool) -> dict:
    """Full inventory: compute (instances, block/boot volumes, attachments)
    and network (VCNs, subnets, LPGs, DRGs, DRG attachments), plus the
    compartment tree that was scanned."""
    log.info("Enumerating compartments (recursive=%s)", recursive)
    compartments = list_compartment_details(clients["identity"], root_compartment_id, recursive)

    # Only spend API calls on compartments we can actually read.
    compartment_ids = [cid for cid, meta in compartments.items()
                       if meta.get("accessible", True)]
    denied = len(compartments) - len(compartment_ids)
    if denied:
        log.info("Scanning %d readable compartment(s); %d skipped as "
                 "unreadable", len(compartment_ids), denied)
    else:
        log.info("Scanning %d compartment(s)", len(compartment_ids))

    ads = clients["identity"].list_availability_domains(
        compartment_id=root_compartment_id
    ).data
    ad_names = [ad.name for ad in ads]

    n = len(compartment_ids)
    if n > 25:
        # Boot volumes are listed per AD *per compartment*, so this grows as
        # compartments x ADs. Worth saying out loud before it looks hung.
        log.warning("Large scan: %d compartments x %d AD(s). This makes "
                    "roughly %d API calls and may take several minutes.",
                    n, len(ad_names), n * (6 + len(ad_names)))

    inventory = {}
    log.info("Fetching compute resources across %d compartment(s)", n)
    inventory.update(fetch_instances(clients["compute"], compartment_ids))
    inventory.update(fetch_block_volumes(clients["blockstorage"], compartment_ids))
    inventory.update(fetch_boot_volumes_full(clients["blockstorage"], ad_names, compartment_ids))
    inventory.update(fetch_volume_attachments(clients["compute"], compartment_ids))
    inventory.update(fetch_boot_volume_attachments(clients["compute"], ad_names,
                                                   compartment_ids))

    log.info("Fetching network resources")
    vcns = fetch_vcns(clients["network"], compartment_ids)
    inventory.update(vcns)
    inventory.update(fetch_subnets(clients["network"], compartment_ids))
    inventory.update(fetch_peering_and_drgs(clients["network"], compartment_ids,
                                            known_vcns=vcns))
    inventory.update(fetch_gateways(clients["network"], compartment_ids))
    inventory.update(fetch_route_tables(clients["network"], compartment_ids))
    inventory.update(fetch_security_rules(clients["network"], compartment_ids))

    # IPs and subnet membership were previously fetched only by the
    # `instances` command, so they never reached the knowledge base and
    # "which subnet is X in" had nothing to retrieve.
    try:
        vnics = fetch_instance_vnics(clients["compute"], clients["network"],
                                     compartment_ids)
        for iid, v in vnics.items():
            inst = inventory.get(iid)
            if inst:
                inst["private_ip"] = v.get("private_ip")
                inst["public_ip"] = v.get("public_ip")
                inst["subnet_id"] = v.get("subnet_id")
                inst["hostname_label"] = v.get("hostname_label")
                inst["nsg_ids"] = v.get("nsg_ids")
        log.info("Resolved VNIC/IP details for %d instance(s)", len(vnics))
    except oci.exceptions.ServiceError as e:
        log.warning("VNIC lookup unavailable: %s %s", e.status, e.code)

    # The per-compartment list APIs and Resource Search authorize
    # separately, so Search frequently sees resources the compartment walk
    # was denied. Fill those in rather than under-reporting.
    if clients.get("search") is not None:
        try:
            inventory = backfill_from_search(clients, inventory, compartments)
        except oci.exceptions.ServiceError as e:
            log.warning("Resource Search backfill unavailable: %s %s",
                        e.status, e.code)

    inventory = link_boot_volumes(inventory)
    inventory = derive_relationships(inventory)

    # Must run after the backfill, so instances Search found get their
    # image resolved too.
    try:
        inventory = resolve_images(clients["compute"], inventory)
    except oci.exceptions.ServiceError as e:
        log.warning("Image lookup unavailable: %s %s", e.status, e.code)

    log.info("Collected %d total resources across %d compartment(s)",
             len(inventory), len(compartment_ids))
    global _LAST_SNAPSHOT
    snap = {
        "collected_at": datetime.now(timezone.utc).isoformat(),
        "root_compartment_id": root_compartment_id,
        "compartments": compartments,
        "compartment_count": len(compartment_ids),
        "resources": inventory,
    }
    # Cached so the chat loop can answer locally when the agent cannot.
    _LAST_SNAPSHOT = snap
    return snap


# ---------------------------------------------------------------------------
# Network topology + CIDR overlap analysis
# ---------------------------------------------------------------------------

def _parse_cidr(cidr: str):
    """Parse a CIDR, tolerating host bits being set. Returns None if junk."""
    if not cidr:
        return None
    try:
        return ipaddress.ip_network(cidr, strict=False)
    except ValueError:
        log.warning("Unparseable CIDR: %s", cidr)
        return None


def _relation(a, b) -> str:
    """Describe how two networks relate: identical / contains / within /
    partial. Only called when they overlap."""
    if a == b:
        return "identical"
    if a.subnet_of(b):
        return "within"
    if a.supernet_of(b):
        return "contains"
    return "partial"


def analyze_network(inventory: dict, compartments: dict | None = None) -> dict:
    """Count compartments/VCNs/subnets and find every CIDR overlap.

    Two classes of overlap are reported:

      vcn_vcn      Two VCNs whose address space collides. Legal to create,
                   but it blocks local/remote peering and DRG routing
                   between them, and breaks on-prem routing if both are
                   advertised. This is the one people get bitten by.

      subnet_subnet  Two subnets in DIFFERENT VCNs that collide. Only an
                   issue if those VCNs are (or will be) connected. Subnets
                   inside one VCN cannot overlap -- OCI rejects that -- so
                   same-VCN pairs are skipped.

    Each overlap is marked `peered: true` when a peering gateway or shared
    DRG actually connects the two VCNs, which is what turns a theoretical
    collision into a live problem.
    """
    vcns = {rid: r for rid, r in inventory.items() if r.get("resource_type") == "vcn"}
    subnets = {rid: r for rid, r in inventory.items() if r.get("resource_type") == "subnet"}
    lpgs = {rid: r for rid, r in inventory.items()
            if r.get("resource_type") == "local_peering_gateway"}
    drg_atts = {rid: r for rid, r in inventory.items()
                if r.get("resource_type") == "drg_attachment"}

    # Which VCN pairs are actually connected?
    connected_pairs = set()
    lpg_by_id = {rid: r for rid, r in lpgs.items()}
    for rid, lpg in lpgs.items():
        peer_id = lpg.get("peer_id")
        peer = lpg_by_id.get(peer_id) if peer_id else None
        if peer and lpg.get("vcn_id") and peer.get("vcn_id"):
            connected_pairs.add(frozenset((lpg["vcn_id"], peer["vcn_id"])))

    # VCNs sharing a DRG are routable to each other.
    drg_to_vcns = {}
    for att in drg_atts.values():
        if att.get("drg_id") and att.get("vcn_id"):
            drg_to_vcns.setdefault(att["drg_id"], set()).add(att["vcn_id"])
    for vcn_set in drg_to_vcns.values():
        vcn_list = sorted(vcn_set)
        for i in range(len(vcn_list)):
            for j in range(i + 1, len(vcn_list)):
                connected_pairs.add(frozenset((vcn_list[i], vcn_list[j])))

    def _is_connected(vcn_a, vcn_b):
        return frozenset((vcn_a, vcn_b)) in connected_pairs

    # --- VCN vs VCN ---
    vcn_nets = []
    for vid, v in vcns.items():
        for c in v.get("cidr_blocks", []):
            net = _parse_cidr(c)
            if net:
                vcn_nets.append((vid, v, c, net))

    vcn_overlaps = []
    for i in range(len(vcn_nets)):
        for j in range(i + 1, len(vcn_nets)):
            a_id, a, a_cidr, a_net = vcn_nets[i]
            b_id, b, b_cidr, b_net = vcn_nets[j]
            if a_id == b_id:
                continue  # two CIDRs on the same VCN
            if a_net.version != b_net.version or not a_net.overlaps(b_net):
                continue
            vcn_overlaps.append({
                "kind": "vcn_vcn",
                "relation": _relation(a_net, b_net),
                "peered": _is_connected(a_id, b_id),
                "a": {"id": a_id, "name": a.get("display_name"),
                      "cidr": a_cidr, "compartment_id": a.get("compartment_id")},
                "b": {"id": b_id, "name": b.get("display_name"),
                      "cidr": b_cidr, "compartment_id": b.get("compartment_id")},
            })

    # --- Subnet vs subnet, across different VCNs only ---
    subnet_nets = []
    for sid, s in subnets.items():
        net = _parse_cidr(s.get("cidr_block"))
        if net:
            subnet_nets.append((sid, s, net))

    subnet_overlaps = []
    for i in range(len(subnet_nets)):
        for j in range(i + 1, len(subnet_nets)):
            a_id, a, a_net = subnet_nets[i]
            b_id, b, b_net = subnet_nets[j]
            if a.get("vcn_id") == b.get("vcn_id"):
                continue  # OCI already forbids this
            if a_net.version != b_net.version or not a_net.overlaps(b_net):
                continue
            subnet_overlaps.append({
                "kind": "subnet_subnet",
                "relation": _relation(a_net, b_net),
                "peered": _is_connected(a.get("vcn_id"), b.get("vcn_id")),
                "a": {"id": a_id, "name": a.get("display_name"),
                      "cidr": a.get("cidr_block"), "vcn_id": a.get("vcn_id"),
                      "compartment_id": a.get("compartment_id")},
                "b": {"id": b_id, "name": b.get("display_name"),
                      "cidr": b.get("cidr_block"), "vcn_id": b.get("vcn_id"),
                      "compartment_id": b.get("compartment_id")},
            })

    overlaps = vcn_overlaps + subnet_overlaps

    all_instances = [r for r in inventory.values()
                     if r.get("resource_type") == "compute_instance"]
    terminated_instances = [r for r in all_instances
                            if r.get("lifecycle_state") == "TERMINATED"]
    # Tally every state, not just terminated: "is anything stopped" is the
    # same question in a different word, and both need a sentence to exist
    # in the summary before retrieval can find one.
    state_tally: dict[str, int] = {}
    for r in all_instances:
        st = r.get("lifecycle_state") or "UNKNOWN"
        state_tally[st] = state_tally.get(st, 0) + 1

    compute_counts = {
        # Previously this was the total including TERMINATED, while the
        # per-instance list below excluded them -- so the report claimed a
        # headcount it then contradicted by listing fewer.
        "compute_instances": len(all_instances) - len(terminated_instances),
        "compute_instances_total": len(all_instances),
        "compute_instances_terminated": len(terminated_instances),
        "instance_states": state_tally,
        "block_volumes": len([r for r in inventory.values()
                              if r.get("resource_type") == "block_volume"]),
        "boot_volumes": len([r for r in inventory.values()
                             if r.get("resource_type") == "boot_volume"]),
        "volume_attachments": len([r for r in inventory.values()
                                   if r.get("resource_type") == "volume_attachment"]),
    }
    by_region = {}
    for r in inventory.values():
        reg = r.get("region")
        if reg:
            by_region[reg] = by_region.get(reg, 0) + 1

    report = {
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "counts": {
            "compartments": len(compartments) if compartments else None,
            "compartments_readable": len([m for m in (compartments or {}).values()
                                          if m.get("accessible", True)]) or None,
            "vcns": len(vcns),
            "subnets": len(subnets),
            "local_peering_gateways": len(lpgs),
            "drgs": len([r for r in inventory.values()
                         if r.get("resource_type") == "drg"]),
            "drg_attachments": len(drg_atts),
            "vcn_cidr_blocks": len(vcn_nets),
            **compute_counts,
        },
        "resources_by_region": by_region,
        "compartments": compartments or {},
        "vcns": vcns,
        "subnets": subnets,
        "connected_vcn_pairs": [sorted(p) for p in connected_pairs],
        "overlaps": overlaps,
        "overlap_counts": {
            "total": len(overlaps),
            "vcn_vcn": len(vcn_overlaps),
            "subnet_subnet": len(subnet_overlaps),
            "live": len([o for o in overlaps if o["peered"]]),
        },
        "has_overlaps": bool(overlaps),
    }
    # Cached alongside the snapshot so the chat loop can answer overlap
    # questions locally when the knowledge base or the guardrail cannot.
    global _LAST_NETWORK
    _LAST_NETWORK = report
    return report


def print_network_report(report: dict) -> None:
    c = report["counts"]
    comps = report.get("compartments") or {}

    print("\n" + "=" * 70)
    print("TOPOLOGY / INVENTORY")
    print("=" * 70)
    total_c = c.get('compartments')
    read_c = c.get('compartments_readable')
    if total_c is not None and read_c is not None and read_c < total_c:
        print(f"  Compartments         : {total_c} total, {read_c} readable "
              f"({total_c - read_c} blocked by policy -- counts below are partial)")
    else:
        print(f"  Compartments scanned : {total_c if total_c is not None else 'n/a'}")
    print(f"  VCNs                 : {c['vcns']}  ({c['vcn_cidr_blocks']} CIDR blocks)")
    print(f"  Subnets              : {c['subnets']}")
    print(f"  Local peering GWs    : {c['local_peering_gateways']}")
    print(f"  DRGs / attachments   : {c['drgs']} / {c['drg_attachments']}")
    print(f"  Compute instances    : {c.get('compute_instances', 0)}")
    print(f"  Block / boot volumes : {c.get('block_volumes', 0)} / {c.get('boot_volumes', 0)}")
    print(f"  Volume attachments   : {c.get('volume_attachments', 0)}")

    by_region = report.get("resources_by_region") or {}
    if by_region:
        print("\n  Resources per region:")
        for reg, n in sorted(by_region.items(), key=lambda kv: -kv[1]):
            print(f"      {reg:<20} {n}")

    if comps:
        print("\nCompartments:")
        for cid, info in sorted(comps.items(), key=lambda kv: (kv[1]["depth"], kv[1]["name"] or "")):
            indent = "  " + ("  " * info["depth"])
            mark = "" if info.get("accessible", True) else "   [no access]"
            print(f"{indent}- {info['name']}{mark}")

    if report["vcns"]:
        print("\nVCNs and subnets:")
        subnets_by_vcn = {}
        for sid, s in report["subnets"].items():
            subnets_by_vcn.setdefault(s.get("vcn_id"), []).append(s)
        for vid, v in sorted(report["vcns"].items(), key=lambda kv: kv[1].get("display_name") or ""):
            cidrs = ", ".join(v.get("cidr_blocks") or []) or "(none)"
            comp = comps.get(v.get("compartment_id"), {}).get("name", "")
            comp_str = f"  [{comp}]" if comp else ""
            print(f"\n  {v.get('display_name')}  {cidrs}{comp_str}")
            for s in sorted(subnets_by_vcn.get(vid, []),
                            key=lambda x: x.get("cidr_block") or ""):
                scope = "regional" if not s.get("availability_domain") else s["availability_domain"]
                access = "private" if s.get("prohibit_public_ip_on_vnic") else "public"
                print(f"      {str(s.get('cidr_block')):<20} {str(s.get('display_name')):<28} "
                      f"{access:<8} {scope}")

    print("\n" + "=" * 70)
    print("CIDR OVERLAP ANALYSIS")
    print("=" * 70)
    oc = report["overlap_counts"]
    if not report["has_overlaps"]:
        print("  No overlapping CIDRs found. All VCN and subnet address "
              "space is distinct.\n")
        return

    print(f"  {oc['total']} overlap(s): {oc['vcn_vcn']} VCN-to-VCN, "
          f"{oc['subnet_subnet']} subnet-to-subnet across VCNs")
    print(f"  {oc['live']} of these involve VCNs that are already connected "
          f"(peered or sharing a DRG)\n")

    for o in sorted(report["overlaps"], key=lambda x: (not x["peered"], x["kind"])):
        flag = "LIVE CONFLICT" if o["peered"] else "latent"
        print(f"  [{flag}] {o['kind']} ({o['relation']})")
        print(f"      A: {o['a']['name']}  {o['a']['cidr']}")
        print(f"      B: {o['b']['name']}  {o['b']['cidr']}")
        if o["peered"]:
            print("      -> these VCNs are connected; routing between them "
                  "will be broken or ambiguous")
        else:
            print("      -> fine today, but peering these two will fail")
        print()




# ---------------------------------------------------------------------------
# Compute inventory report (instances grouped by compartment)
# ---------------------------------------------------------------------------

def print_instance_report(inventory: dict, compartments: dict,
                          vnics: dict | None = None,
                          include_terminated: bool = False,
                          show_empty: bool = False,
                          subnets: dict | None = None) -> dict:
    """List every compute instance grouped by the compartment holding it.

    OCI keeps TERMINATED instances visible for a while after deletion, so
    they're hidden by default -- otherwise a practice tenancy shows a long
    list of things that no longer exist.
    """
    vnics = vnics or {}
    subnets = subnets or {}

    instances = {rid: r for rid, r in inventory.items()
                 if r.get("resource_type") == "compute_instance"}
    terminated = {rid: r for rid, r in instances.items()
                  if r.get("lifecycle_state") == "TERMINATED"}
    if not include_terminated:
        instances = {rid: r for rid, r in instances.items() if rid not in terminated}

    # Attached volume counts, so each instance line shows its storage.
    attachments = [r for r in inventory.values()
                   if r.get("resource_type") == "volume_attachment"
                   and r.get("lifecycle_state") == "ATTACHED"]
    vols_by_instance = {}
    for a in attachments:
        vols_by_instance[a.get("instance_id")] = vols_by_instance.get(a.get("instance_id"), 0) + 1

    by_compartment = {}
    for rid, inst in instances.items():
        by_compartment.setdefault(inst.get("compartment_id"), []).append((rid, inst))

    print("\n" + "=" * 78)
    print("COMPUTE INSTANCES BY COMPARTMENT")
    print("=" * 78)

    if not instances:
        print("\n  No running instances found in any scanned compartment.")
        if terminated:
            print(f"  ({len(terminated)} TERMINATED instance(s) hidden -- "
                  f"pass --include-terminated to show them.)")
        print()
    else:
        empty_count = 0
        ordered = sorted(
            compartments.items(),
            key=lambda kv: (kv[1].get("depth", 0), kv[1].get("name") or "")
        ) if compartments else [(cid, {"name": cid, "depth": 0}) for cid in by_compartment]

        for cid, meta in ordered:
            rows = by_compartment.get(cid, [])
            if not rows:
                empty_count += 1
                if not show_empty:
                    continue
            indent = "  " + ("  " * meta.get("depth", 0))
            print(f"\n{indent}{meta.get('name')}  ({len(rows)} instance(s))")
            for rid, inst in sorted(rows, key=lambda kv: kv[1].get("display_name") or ""):
                sc = inst.get("shape_config") or {}
                ocpu = sc.get("ocpus")
                mem = sc.get("memory_in_gbs")
                vcpu = _vcpus(inst)
                size = (f"{ocpu:g}oc/{vcpu:g}vc/{mem:g}GB"
                        if ocpu and mem else "")
                nvols = vols_by_instance.get(rid, 0)
                print(f"{indent}  - {str(inst.get('display_name')):<30} "
                      f"{str(inst.get('lifecycle_state')):<10} "
                      f"{str(inst.get('shape')):<22} {size:<18} "
                      f"vols:{nvols}  {inst.get('region') or ''}")
                os_label = _os_label(inst)
                if os_label != "unknown":
                    print(f"{indent}      os: {os_label}"
                          + (f"   image: {inst['image_name']}"
                             if inst.get("image_name") else ""))
                v = vnics.get(rid)
                if v:
                    sn = subnets.get(v.get("subnet_id"), {})
                    sn_name = sn.get("display_name") or ""
                    pub = f"  public {v['public_ip']}" if v.get("public_ip") else ""
                    print(f"{indent}      private {v.get('private_ip')}{pub}"
                          f"{'  subnet ' + sn_name if sn_name else ''}")
                print(f"{indent}      {rid}")

        if empty_count and not show_empty:
            print(f"\n  ({empty_count} compartment(s) contained no instances -- "
                  f"pass --show-empty to list them.)")

    summary = {
        "total": len(instances),
        "terminated_hidden": 0 if include_terminated else len(terminated),
        "compartments_with_instances": len([c for c in by_compartment.values() if c]),
    }

    by_state, by_shape, by_region = {}, {}, {}
    for inst in instances.values():
        by_state[inst.get("lifecycle_state")] = by_state.get(inst.get("lifecycle_state"), 0) + 1
        by_shape[inst.get("shape")] = by_shape.get(inst.get("shape"), 0) + 1
        if inst.get("region"):
            by_region[inst["region"]] = by_region.get(inst["region"], 0) + 1

    print("\n" + "-" * 78)
    print(f"  Total instances: {summary['total']} "
          f"across {summary['compartments_with_instances']} compartment(s)")
    if by_state:
        print("  By state:  " + ", ".join(f"{k}={v}" for k, v in sorted(by_state.items())))
    if by_shape:
        print("  By shape:  " + ", ".join(f"{k}={v}" for k, v in sorted(by_shape.items())))
    if by_region:
        print("  By region: " + ", ".join(f"{k}={v}" for k, v in sorted(by_region.items())))
    if summary["terminated_hidden"]:
        print(f"  Hidden:    {summary['terminated_hidden']} TERMINATED "
              f"(use --include-terminated)")
    print("-" * 78 + "\n")

    summary.update({"by_state": by_state, "by_shape": by_shape, "by_region": by_region})
    return summary


def run_instances(compartment_id: str = COMPARTMENT_ID, region: str | None = REGION,
                  auth_mode: str = "config", profile: str = OCI_CONFIG_PROFILE,
                  recursive: bool = True, clients: dict | None = None,
                  all_regions: bool = False, tenancy_id: str = TENANCY_ID,
                  include_terminated: bool = False, show_empty: bool = False,
                  with_ips: bool = False, out_csv: str | None = None,
                  snapshot: dict | None = None) -> dict:
    """List compute instances across the scanned compartments. Pass
    `snapshot` to reuse an already-built inventory."""
    clients = clients or get_clients(auth_mode, profile, region)

    if snapshot is None:
        _reset_skips()

    target_regions = None
    if all_regions:
        target_regions = list_subscribed_regions(clients["identity"], tenancy_id)
        if target_regions:
            log.info("Scanning %d subscribed region(s): %s",
                     len(target_regions), ", ".join(target_regions))

    if snapshot is None:
        if target_regions:
            snapshot = build_inventory_multi_region(
                target_regions, compartment_id, recursive, auth_mode, profile)
        else:
            snapshot = build_inventory(clients, compartment_id, recursive)
            for res in snapshot["resources"].values():
                res.setdefault("region", region)

    inventory = snapshot["resources"]
    compartments = snapshot.get("compartments", {})
    subnets = {rid: r for rid, r in inventory.items()
               if r.get("resource_type") == "subnet"}

    vnics = {}
    if with_ips:
        log.info("Resolving VNICs / IP addresses")
        # IPs are regional too; only resolve in the home region unless a
        # single region was scanned.
        vnics = fetch_instance_vnics(clients["compute"], clients["network"],
                                     list(compartments))

    summary = print_instance_report(inventory, compartments, vnics,
                                    include_terminated, show_empty, subnets)
    report_skips()

    if out_csv:
        rows = [(rid, r) for rid, r in inventory.items()
                if r.get("resource_type") == "compute_instance"
                and (include_terminated or r.get("lifecycle_state") != "TERMINATED")]
        with open(out_csv, "w", newline="") as f:
            w = csv.writer(f)
            w.writerow(["display_name", "lifecycle_state", "shape", "ocpus",
                        "vcpus", "memory_gb", "operating_system", "os_version",
                        "image_name", "image_id", "boot_volume_gb",
                        "processor", "gpus", "region", "availability_domain",
                        "fault_domain", "compartment", "compartment_id",
                        "private_ip", "public_ip", "instance_id"])
            for rid, r in sorted(rows, key=lambda kv: kv[1].get("display_name") or ""):
                sc = r.get("shape_config") or {}
                v = vnics.get(rid, {})
                w.writerow([
                    r.get("display_name"), r.get("lifecycle_state"), r.get("shape"),
                    sc.get("ocpus"), sc.get("vcpus") or (_vcpus(r) or None),
                    sc.get("memory_in_gbs"),
                    r.get("operating_system"), r.get("operating_system_version"),
                    r.get("image_name"), r.get("image_id"),
                    r.get("boot_volume_size_in_gbs"),
                    sc.get("processor_description"), sc.get("gpus"),
                    r.get("region"),
                    r.get("availability_domain"), r.get("fault_domain"),
                    compartments.get(r.get("compartment_id"), {}).get("name"),
                    r.get("compartment_id"), v.get("private_ip"), v.get("public_ip"), rid,
                ])
        print(f"Instance list saved to {out_csv}\n")

    return summary




# ---------------------------------------------------------------------------
# Object Storage read/write
# ---------------------------------------------------------------------------

def load_previous_snapshot(object_storage_client, namespace: str, bucket: str):
    for name in (LATEST_OBJECT_NAME,) + (LEGACY_OBJECT_NAMES[0],):
        try:
            resp = object_storage_client.get_object(namespace, bucket, name)
            data = json.loads(resp.data.content.decode())
            if name != LATEST_OBJECT_NAME:
                log.info("Read baseline from the legacy path %s; this run "
                         "writes to %s.", name, LATEST_OBJECT_NAME)
            log.info("Loaded previous snapshot %s (collected %s)",
                     name, data.get("collected_at"))
            return data
        except oci.exceptions.ServiceError as e:
            if e.status == 404:
                continue
            raise
    log.info("No previous snapshot found; treating this as the first run.")
    return None


# ---------------------------------------------------------------------------
# Knowledge-base summary
# ---------------------------------------------------------------------------

# Generative AI Agent rejects user messages over 24000 characters. Leave
# headroom for the instruction wrapper around the report.
AGENT_MAX_CHARS = 24000
AGENT_REPORT_BUDGET = 22000


_INST_PLACEHOLDER = "<<<INSTANCE_LINES>>>"


def _fmt_val(v) -> str:
    """Render an old/new diff value compactly and readably."""
    if v is None:
        return "nothing"
    if isinstance(v, bool):
        return "true" if v else "false"
    if isinstance(v, dict):
        inner = ", ".join(f"{k}={_fmt_val(x)}" for k, x in list(v.items())[:6] if x is not None)
        return f"({inner})" if inner else "nothing"
    if isinstance(v, list):
        return ", ".join(_fmt_val(x) for x in v[:6]) if v else "nothing"
    return f"\"{v}\""


def _num(v) -> float:
    """Coerce to a number for summing. Missing shape configs are common on
    fixed shapes and must not blow up an aggregate."""
    try:
        return float(v) if v is not None else 0.0
    except (TypeError, ValueError):
        return 0.0


def _g(v) -> str:
    """Format a number without a trailing .0, leaving None readable."""
    if v is None:
        return "unknown"
    try:
        return f"{float(v):g}"
    except (TypeError, ValueError):
        return str(v)


def _vcpus(r: dict) -> float:
    """vCPU count for an instance.

    Prefer the API's own value; fall back to 2 x OCPU, which holds for
    every current x86 shape (one OCPU = one core = two hardware threads).
    Ampere A1 reports vcpus == ocpus and the API supplies it directly, so
    the fallback is never used there.
    """
    sc = r.get("shape_config") or {}
    if sc.get("vcpus"):
        return _num(sc["vcpus"])
    return _num(sc.get("ocpus")) * 2


def _os_label(r: dict) -> str:
    """Human-readable OS for grouping, however the instance was launched."""
    osname = " ".join(x for x in [r.get("operating_system"),
                                  r.get("operating_system_version")] if x)
    if osname:
        return osname
    if r.get("source_type") == "bootVolume":
        return "launched from boot volume (no image)"
    return "unknown"


def build_summary_markdown_compact(snapshot: dict, report: dict,
                                   diff: dict | None = None,
                                   budget: int = AGENT_REPORT_BUDGET) -> str:
    """Summary trimmed to fit the agent's input limit.

    Truncating the full report at a character count would cut the tail,
    which is where the compute and drift sections live, and could halve a
    sentence mid-number. Instead this drops the parts that scale with
    resource count -- the compartment name list, the per-subnet and
    per-instance lines -- while always keeping the counts, the overlap
    findings and the drift summary intact, since those are what the agent
    is actually asked about.
    """
    full = build_summary_markdown(snapshot, report, diff)
    if len(full) <= budget:
        return full

    c = report["counts"]
    oc = report["overlap_counts"]
    comps = report.get("compartments") or {}
    total_c = c.get("compartments")
    read_c = c.get("compartments_readable")
    incomplete = total_c is not None and read_c is not None and read_c < total_c
    when = snapshot.get("collected_at", "")

    L = [f"# OCI Tenancy Report - {when.split('T')[0]}", "",
         f"Snapshot collected at {when}.", "",
         f"What is the report format version: {REPORT_VERSION}. "
         f"This is report format version {REPORT_VERSION}, generated at "
         f"{when}.", ""]

    L.append("## Scale")
    L.append("")
    if incomplete:
        L.append(f"THESE COUNTS ARE INCOMPLETE: {total_c} compartments exist, "
                 f"only {read_c} were readable. Treat every count below as a "
                 f"lower bound, not a total.")
    else:
        L.append(f"How many compartments are there: {total_c}.")
    L.append("")
    q = "at least " if incomplete else ""
    L.append(f"- How many compartments: {q}{total_c}")
    L.append(f"- How many VCNs are there: {q}{c['vcns']} "
             f"({c['vcn_cidr_blocks']} CIDR blocks)")
    L.append(f"- How many subnets: {q}{c['subnets']}")
    L.append(f"- How many instances are there: {q}{c.get('compute_instances', 0)}")
    L.append(f"- Block volumes: {c.get('block_volumes', 0)}, "
             f"boot volumes: {c.get('boot_volumes', 0)}, "
             f"attachments: {c.get('volume_attachments', 0)}")
    L.append(f"- Local peering gateways: {c['local_peering_gateways']}, "
             f"DRGs: {c['drgs']}, DRG attachments: {c['drg_attachments']}")
    L.append("")

    # VCN list without the per-subnet nesting, which is what blows the budget.
    vcns = report.get("vcns") or {}
    if vcns:
        L.append("## VCNs and their address space")
        L.append("")
        for vid, v in sorted(vcns.items(), key=lambda kv: kv[1].get("display_name") or ""):
            cidrs = ", ".join(v.get("cidr_blocks") or []) or "no CIDR available"
            comp = comps.get(v.get("compartment_id"), {}).get("name", "unknown")
            L.append(f"- \"{v.get('display_name')}\": {cidrs} (compartment {comp})")
        L.append("")

    # Instances survive the trim too, one dense line each. Dropping them
    # entirely was why a large tenancy could answer "how many instances"
    # but not "how much memory does web-01 have".
    insts = [(rid, r) for rid, r in snapshot["resources"].items()
             if r.get("resource_type") == "compute_instance"
             and r.get("lifecycle_state") != "TERMINATED"]
    inst_lines = []
    if insts:
        L.append("## Compute instances (CPU, memory, image)")
        L.append("")
        L.append(f"Total: {sum(_num((r.get('shape_config') or {}).get('ocpus')) for _, r in insts):g} "
                 f"OCPU, {sum(_vcpus(r) for _, r in insts):g} vCPU, "
                 f"{sum(_num((r.get('shape_config') or {}).get('memory_in_gbs')) for _, r in insts):g} GB RAM.")
        L.append("")
        # Held back and fitted to whatever budget is left after the
        # fixed-size sections, rather than appended here and then chopped
        # mid-list by the character cut at the bottom of this function.
        L.append(_INST_PLACEHOLDER)
        L.append("")
        for rid, r in sorted(insts, key=lambda kv: kv[1].get("display_name") or ""):
            sc = r.get("shape_config") or {}
            comp = comps.get(r.get("compartment_id"), {}).get("name", "unknown")
            inst_lines.append(
                f"- {r.get('display_name')}: {r.get('lifecycle_state')}, "
                f"shape {r.get('shape')}, CPU {_g(sc.get('ocpus'))} OCPU / "
                f"{_g(_vcpus(r) or None)} vCPU, memory "
                f"{_g(sc.get('memory_in_gbs'))} GB, OS {_os_label(r)}, "
                f"image {r.get('image_name') or 'n/a'}, boot volume "
                f"{_g(r.get('boot_volume_size_in_gbs_actual') or r.get('boot_volume_size_in_gbs'))}"
                f" GB, compartment {comp}.")

    # Overlaps always survive: this is the analysis nothing else provides.
    L.append("## Network CIDR overlap analysis")
    L.append("")
    if not report.get("has_overlaps"):
        if incomplete:
            L.append(f"Is there any network overlap: None found among the "
                     f"{c['vcns']} VCN(s) visible. Not a clean bill of health "
                     f"- {total_c - read_c} compartments were unreadable.")
        else:
            L.append(f"Is there any network overlap: No. All {c['vcns']} VCN(s) "
                     f"and {c['subnets']} subnet(s) use distinct, "
                     f"non-overlapping address space.")
    else:
        pairs = [f"{o['a']['name']} ({o['a']['cidr']}) with "
                 f"{o['b']['name']} ({o['b']['cidr']})"
                 for o in report["overlaps"]]
        L.append(f"Is there any network overlap: YES. {oc['total']} overlap(s): "
                 f"{oc['vcn_vcn']} VCN-to-VCN and {oc['subnet_subnet']} "
                 f"cross-VCN subnet. {oc['live']} are LIVE CONFLICTS where the "
                 f"VCNs are already connected, so routing between them is "
                 f"broken or ambiguous. "
                 f"What network overlap do I have: " + "; ".join(pairs) + ". "
                 f"Which networks overlap: " + "; ".join(pairs) + ".")
        L.append("")
        for n, o in enumerate(sorted(report["overlaps"],
                                     key=lambda x: (not x["peered"], x["kind"])), 1):
            tag = "LIVE CONFLICT" if o["peered"] else "latent"
            L.append(f"Network overlap {n} of {oc['total']} [{tag}]: "
                     f"{o['a']['name']} ({o['a']['cidr']}) overlaps "
                     f"{o['b']['name']} ({o['b']['cidr']}), {o['relation']}.")
    L.append("")

    if diff is not None:
        L.append("## Changes since the previous snapshot")
        L.append("")
        if not diff.get("has_changes"):
            L.append("What changed: nothing. No changes detected since the "
                     "previous run.")
        else:
            L.append(f"What changed: {len(diff['added'])} added, "
                     f"{len(diff['removed'])} removed, "
                     f"{len(diff['modified'])} modified.")
            for r in (diff["added"][:15]):
                L.append(f"Change - added: {r['resource_type']} "
                         f"\"{r['display_name']}\" was created.")
            for r in (diff["removed"][:15]):
                L.append(f"Change - removed: {r['resource_type']} "
                         f"\"{r['display_name']}\" was deleted.")
            for r in (diff["modified"][:15]):
                for field, ch in list((r.get("changes") or {}).items())[:4]:
                    L.append(f"Change - modified: {r['resource_type']} "
                             f"\"{r.get('display_name')}\" {field} changed "
                             f"from {_fmt_val(ch.get('old'))} to "
                             f"{_fmt_val(ch.get('new'))}.")
            extra = (len(diff["added"]) + len(diff["removed"])
                     + len(diff["modified"])) - 45
            if extra > 0:
                L.append(f"...and {extra} more change(s) not listed here.")
        L.append("")

    skeleton = "\n".join(L)

    # Fit as many whole instance lines as the leftover room allows. Each
    # line is self-contained, so dropping the tail of the list costs whole
    # instances, never half a number.
    room = budget - len(skeleton) + len(_INST_PLACEHOLDER)
    kept, used = [], 0
    for line in inst_lines:
        if used + len(line) + 1 > room - 80:  # 80 chars reserved for the note
            break
        kept.append(line)
        used += len(line) + 1
    if len(kept) < len(inst_lines):
        kept.append(f"- ...and {len(inst_lines) - len(kept)} more instance(s) "
                    f"not listed; see instances.csv for the full list.")
    block = "\n".join(kept) if kept else "(instance list omitted for length)"
    out = skeleton.replace(_INST_PLACEHOLDER, block)

    if len(out) > budget:
        # Last resort: cut at a line boundary so no sentence is left dangling.
        out = out[:budget].rsplit("\n", 1)[0]
        out += "\n\n[Report truncated to fit the agent's input limit.]"
    return out


def build_summary_markdown(snapshot: dict, report: dict, diff: dict | None = None) -> str:
    """Render the run as prose for the Generative AI Agent knowledge base.

    The raw snapshot JSON is machine-shaped: a vector search over it can't
    answer "how many compartments" (counting keys isn't retrieval) and has
    nothing at all to say about CIDR overlaps, which are computed at report
    time and never stored. This writes the same facts as sentences, with
    the question phrasing people actually use ("how many VCNs", "is there
    any network overlap") appearing near the answer so retrieval hits it.
    """
    c = report["counts"]
    oc = report["overlap_counts"]
    when = snapshot.get("collected_at", datetime.now(timezone.utc).isoformat())
    date_only = when.split("T")[0]

    total_c = c.get("compartments")
    read_c = c.get("compartments_readable")

    L = []
    L.append(f"# OCI Tenancy Report - {date_only}")
    L.append("")
    L.append(f"Snapshot collected at {when}.")
    L.append("")
    L.append(f"What is the report format version: {REPORT_VERSION}. "
             f"This is report format version {REPORT_VERSION}, generated at "
             f"{when}. If you are asked which version of this report is "
             f"indexed, the answer is {REPORT_VERSION}.")
    L.append("")

    # --- Compartments ---
    L.append("## Compartments")
    L.append("")
    partial_count = len([r for r in snapshot["resources"].values()
                         if r.get("partial")])
    incomplete = total_c is not None and read_c is not None and read_c < total_c

    if incomplete:
        L.append(f"IMPORTANT - THESE COUNTS ARE INCOMPLETE. There are "
                 f"{total_c} compartments in the tenancy, but only {read_c} "
                 f"could be read with the current permissions. The other "
                 f"{total_c - read_c} returned NotAuthorizedOrNotFound and "
                 f"were skipped. Every VCN, subnet and instance count below "
                 f"is therefore a LOWER BOUND, not a total: there are "
                 f"almost certainly more resources in the compartments that "
                 f"could not be read. Do not state these numbers as the "
                 f"complete tenancy inventory. To get complete counts, the "
                 f"scan needs read access across the whole tenancy.")
    else:
        L.append(f"There are {total_c} compartments in the tenancy. "
                 f"How many compartments are there: {total_c}.")
    L.append("")

    comps = report.get("compartments") or {}
    if comps:
        names = [m.get("name") for m in comps.values() if m.get("name")]
        if names:
            joined = ", ".join(sorted(names))
            L.append(f"List the compartments: {joined}. "
                     f"What are the compartment names: {joined}. "
                     f"Compartment names: {joined}.")
            L.append("")
            # Also one line each, so a long tenancy still answers per
            # compartment even when the joined line is chunked away.
            for cid, m in sorted(comps.items(),
                                 key=lambda kv: kv[1].get("name") or ""):
                if not m.get("name"):
                    continue
                nres = len([r for r in snapshot["resources"].values()
                            if r.get("compartment_id") == cid])
                L.append(f"Compartment \"{m['name']}\" contains {nres} "
                         f"tracked resource(s)"
                         + ("" if m.get("accessible", True)
                            else " and could NOT be read with current permissions")
                         + ".")
            L.append("")

    # --- Networking ---
    L.append("## Virtual Cloud Networks (VCNs)")
    L.append("")
    qualifier = "at least " if incomplete else ""
    L.append(f"How many VCNs are there: {qualifier}{c['vcns']}. "
             f"{'At least' if incomplete else 'The tenancy has'} "
             f"{c['vcns']} VCN(s) and {c['subnets']} subnet(s) "
             f"{'were found' if incomplete else 'exist'}, "
             f"spanning {c['vcn_cidr_blocks']} CIDR block(s)."
             + (" More may exist in compartments that could not be read."
                if incomplete else ""))
    L.append("")

    vcns = report.get("vcns") or {}
    subnets = report.get("subnets") or {}
    if vcns:
        subnets_by_vcn = {}
        for s in subnets.values():
            subnets_by_vcn.setdefault(s.get("vcn_id"), []).append(s)
        # Real tenancies reuse VCN names across compartments; an answer that
        # does not say which one is being described is worse than useless.
        dup_vcn_names = {}
        for v in vcns.values():
            n = v.get("display_name")
            dup_vcn_names[n] = dup_vcn_names.get(n, 0) + 1

        L.append("List the VCN names: "
                 + ", ".join(sorted(v.get("display_name") or "unnamed"
                                    for v in vcns.values())) + ".")
        L.append("")

        for vid, v in sorted(vcns.items(), key=lambda kv: kv[1].get("display_name") or ""):
            cidrs = ", ".join(v.get("cidr_blocks") or []) or "no CIDR"
            comp = comps.get(v.get("compartment_id"), {}).get("name", "unknown compartment")
            vn = v.get('display_name')
            L.append(f"What is the CIDR range of {vn}: {cidrs}. "
                     f"VCN \"{vn}\" uses CIDR {cidrs} and lives in "
                     f"compartment {comp}. The CIDR block of {vn} is {cidrs}. "
                     f"{vn} address range: {cidrs}."
                     + (f" NOTE: more than one VCN is named \"{vn}\"; this "
                        f"one is the one in compartment {comp}."
                        if dup_vcn_names.get(vn, 0) > 1 else ""))
            for s in sorted(subnets_by_vcn.get(vid, []),
                            key=lambda x: x.get("cidr_block") or ""):
                access = "private" if s.get("prohibit_public_ip_on_vnic") else "public"
                scope = s.get("availability_domain") or "regional"
                L.append(f"  - Subnet \"{s.get('display_name')}\" "
                         f"({s.get('cidr_block')}), {access}, {scope}, "
                         f"belongs to VCN \"{v.get('display_name')}\".")
        L.append("")
    else:
        L.append("No VCNs were found in the readable compartments.")
        L.append("")

    L.append(f"Gateways and peering: {c['local_peering_gateways']} local "
             f"peering gateway(s), {c['drgs']} dynamic routing gateway(s), "
             f"{c['drg_attachments']} DRG attachment(s).")
    L.append("")

    # --- Overlaps: the whole reason this file exists ---
    L.append("## Network CIDR overlap analysis")
    L.append("")
    if not report.get("has_overlaps"):
        if incomplete:
            L.append(f"Is there any network overlap: None found among the "
                     f"{c['vcns']} VCN(s) and {c['subnets']} subnet(s) that "
                     f"were visible. This is NOT a clean bill of health - "
                     f"{total_c - read_c} compartments could not be read, and "
                     f"overlaps cannot be ruled out for VCNs that were not "
                     f"seen. A complete answer needs tenancy-wide read access.")
        else:
            L.append(f"Is there any network overlap: No. There are no "
                     f"overlapping CIDR ranges in this tenancy. All "
                     f"{c['vcns']} VCN(s) and {c['subnets']} subnet(s) use "
                     f"distinct, non-overlapping address space. No VCN-to-VCN "
                     f"overlap and no cross-VCN subnet overlap was detected.")
    else:
        pairs = [f"{o['a']['name']} ({o['a']['cidr']}) with "
                 f"{o['b']['name']} ({o['b']['cidr']})"
                 for o in report["overlaps"]]
        # The list goes in the SAME paragraph as the yes/no answer. Split
        # across a sentence and a bullet list below it, a retriever can
        # return the "Yes" chunk without the detail chunk -- which is how
        # "is there any overlap" gets answered while "what overlap do I
        # have" comes back unsure.
        L.append(f"Is there any network overlap: Yes. {oc['total']} "
                 f"overlapping CIDR range(s) were found: {oc['vcn_vcn']} "
                 f"VCN-to-VCN overlap(s) and {oc['subnet_subnet']} "
                 f"subnet-to-subnet overlap(s) across different VCNs. "
                 f"{oc['live']} of these involve VCNs that are already "
                 f"connected by a peering gateway or a shared DRG, which "
                 f"means routing between them is currently broken or "
                 f"ambiguous. "
                 f"What network overlap do I have: " + "; ".join(pairs) + ". "
                 f"Which networks overlap: " + "; ".join(pairs) + ". "
                 f"The overlapping CIDR ranges are: "
                 + ", ".join(sorted({o['a']['cidr'] for o in report["overlaps"]}
                                    | {o['b']['cidr'] for o in report["overlaps"]}))
                 + ".")
        L.append("")

        # Each line repeats the subject so it stands alone if chunked away
        # from the heading and the sentence above.
        for n, o in enumerate(sorted(report["overlaps"],
                                     key=lambda x: (not x["peered"], x["kind"])), 1):
            severity = ("LIVE CONFLICT - these VCNs are already connected, "
                        "so routing between them is broken"
                        if o["peered"] else
                        "Latent - harmless today, but peering these two "
                        "will fail")
            kind = ("VCN-to-VCN" if o["kind"] == "vcn_vcn"
                    else "cross-VCN subnet")
            L.append(f"Network overlap {n} of {oc['total']}: "
                     f"{o['a']['name']} ({o['a']['cidr']}) overlaps with "
                     f"{o['b']['name']} ({o['b']['cidr']}). This is a "
                     f"{kind} overlap. Relationship: {o['relation']}. "
                     f"{severity}. This is one of the network overlaps in "
                     f"this tenancy.")
    L.append("")

    # --- Compute ---
    L.append("## Compute instances")
    L.append("")
    n_inst = c.get("compute_instances", 0)
    L.append(f"How many instances are there: {qualifier}{n_inst}. "
             f"{n_inst} compute instance(s) were found"
             + (" (more may exist in unreadable compartments), " if incomplete
                else " in the tenancy, ") + 
             f"{c.get('block_volumes', 0)} block volume(s), "
             f"{c.get('boot_volumes', 0)} boot volume(s) and "
             f"{c.get('volume_attachments', 0)} volume attachment(s).")
    L.append("")

    all_instances = [(rid, r) for rid, r in snapshot["resources"].items()
                     if r.get("resource_type") == "compute_instance"]
    instances = [(rid, r) for rid, r in all_instances
                 if r.get("lifecycle_state") != "TERMINATED"]

    # Lifecycle states. A question like "is there any terminated instance"
    # cannot be answered by retrieval unless the answer -- including "no"
    # -- is written down as a sentence. Filtering terminated instances out
    # of the report left nothing for that query to match against.
    by_state: dict[str, list] = {}
    for rid, r in all_instances:
        by_state.setdefault(r.get("lifecycle_state") or "UNKNOWN", []).append(r)

    L.append("### Instance lifecycle states")
    L.append("")
    if all_instances:
        L.append("Instance states: "
                 + ", ".join(f"{st} ({len(v)})"
                             for st, v in sorted(by_state.items())) + ".")
    term = by_state.get("TERMINATED", [])
    if term:
        L.append(f"Is there any instance which is terminated: Yes. "
                 f"{len(term)} instance(s) are in the TERMINATED state: "
                 + ", ".join(f"\"{t.get('display_name')}\"" for t in term) + ". "
                 f"These have been deleted; OCI keeps them visible for a "
                 f"while afterwards. Terminated instances: "
                 + ", ".join(f"{t.get('display_name')}" for t in term) + ".")
    else:
        L.append("Is there any instance which is terminated: No. There are "
                 "no instances in the TERMINATED state in this snapshot. "
                 "Zero terminated instances were found. No instance has "
                 "been terminated or deleted.")

    stopped = by_state.get("STOPPED", []) + by_state.get("STOPPING", [])
    if stopped:
        L.append(f"Is there any instance which is stopped: Yes. "
                 f"{len(stopped)} stopped instance(s): "
                 + ", ".join(f"\"{s.get('display_name')}\"" for s in stopped)
                 + ". These still incur storage cost but no compute cost.")
    else:
        L.append("Is there any instance which is stopped: No. No instances "
                 "are in the STOPPED state; zero stopped instances.")
    L.append("")

    if instances:
        # Aggregates first: "how much CPU is deployed" is a sum, and a
        # vector search cannot add numbers spread across separate lines.
        tot_ocpu = sum(_num((r.get("shape_config") or {}).get("ocpus")) for _, r in instances)
        tot_vcpu = sum(_vcpus(r) for _, r in instances)
        tot_mem = sum(_num((r.get("shape_config") or {}).get("memory_in_gbs")) for _, r in instances)
        L.append(f"Total capacity across all running instances: "
                 f"{tot_ocpu:g} OCPU ({tot_vcpu:g} vCPU) and {tot_mem:g} GB of memory. "
                 f"How much CPU and memory in total: {tot_ocpu:g} OCPUs, "
                 f"{tot_vcpu:g} vCPUs, {tot_mem:g} GB RAM.")
        L.append("")

        os_tally: dict[str, int] = {}
        shape_tally: dict[str, int] = {}
        for _, r in instances:
            osname = _os_label(r)
            os_tally[osname] = os_tally.get(osname, 0) + 1
            shape_tally[r.get("shape") or "unknown"] = \
                shape_tally.get(r.get("shape") or "unknown", 0) + 1
        L.append("Operating systems in use: "
                 + ", ".join(f"{k} ({v} instance(s))"
                             for k, v in sorted(os_tally.items())) + ".")
        L.append("Shapes in use: "
                 + ", ".join(f"{k} ({v} instance(s))"
                             for k, v in sorted(shape_tally.items())) + ".")
        L.append("")

        L.append("### Per-instance detail")
        L.append("")
        for rid, r in sorted(instances, key=lambda kv: kv[1].get("display_name") or ""):
            name = r.get("display_name")
            sc = r.get("shape_config") or {}
            comp = comps.get(r.get("compartment_id"), {}).get("name", "unknown compartment")

            L.append(f"#### Instance {name}")
            L.append("")
            L.append(f"Instance \"{name}\" is {r.get('lifecycle_state')}, "
                     f"shape {r.get('shape')}, in compartment {comp}"
                     + (f", region {r.get('region')}" if r.get("region") else "")
                     + (f", availability domain {r.get('availability_domain')}"
                        if r.get("availability_domain") else "")
                     + (f", fault domain {r.get('fault_domain')}"
                        if r.get("fault_domain") else "") + ".")

            # CPU. Spelled out with every phrasing people ask in, because
            # this is retrieved by wording, not by field name.
            ocpu, vcpu = sc.get("ocpus"), _vcpus(r) or None
            if ocpu or vcpu:
                cpu_line = (f"How much CPU does {name} have: "
                            f"{_g(ocpu)} OCPU(s), which is {_g(vcpu)} vCPUs "
                            f"(virtual CPUs / cores / threads). "
                            f"{name} CPU: {_g(ocpu)} OCPU, {_g(vcpu)} vCPU.")
                if sc.get("baseline_ocpu_utilization"):
                    cpu_line += (f" This is a burstable instance with baseline "
                                 f"OCPU utilization {sc['baseline_ocpu_utilization']}, "
                                 f"so it is limited to a fraction of that OCPU "
                                 f"under sustained load.")
                if sc.get("processor_description"):
                    cpu_line += f" Processor: {sc['processor_description']}."
                L.append(cpu_line)
            else:
                L.append(f"How much CPU does {name} have: not reported by the "
                         f"API for shape {r.get('shape')} (fixed-size shapes "
                         f"do not return a shape configuration; the CPU and "
                         f"memory are those of the shape itself).")

            # Memory.
            if sc.get("memory_in_gbs"):
                L.append(f"How much memory / RAM does {name} have: "
                         f"{_g(sc['memory_in_gbs'])} GB. "
                         f"{name} memory: {_g(sc['memory_in_gbs'])} GB RAM.")

            # Image / OS -- the question this report previously could not
            # answer at all, because the image was never collected.
            if r.get("image_name") or r.get("operating_system"):
                osver = " ".join(x for x in [r.get("operating_system"),
                                             r.get("operating_system_version")] if x)
                L.append(f"What image is {name} running: "
                         f"\"{r.get('image_name') or 'unnamed'}\". "
                         f"What operating system is {name} running: "
                         f"{osver or 'unknown OS'}. "
                         f"What OS does {name} use: {osver}. "
                         f"{name} OS: {osver}. {name} image: "
                         f"{r.get('image_name')} (image OCID {r.get('image_id')}).")
            elif r.get("source_type") == "bootVolume":
                L.append(f"What image is {name} running: none. It was launched "
                         f"from an existing boot volume, not from an image, so "
                         f"there is no image or OS recorded for it.")
            elif r.get("image_id"):
                L.append(f"What image is {name} running: image OCID "
                         f"{r.get('image_id')}. The image name and operating "
                         f"system could not be read (the image may be deleted "
                         f"or in an unreadable compartment).")
            else:
                L.append(f"What image is {name} running: not recorded in this "
                         f"snapshot.")

            # Boot volume. The attached volume's current size wins over the
            # size requested at launch, which can be stale or missing.
            bsize = r.get("boot_volume_size_in_gbs_actual") or r.get("boot_volume_size_in_gbs")
            if bsize:
                bname = r.get("boot_volume_name")
                L.append(f"What is the boot volume of {name}: "
                         + (f"\"{bname}\", " if bname else "")
                         + f"{_g(bsize)} GB. "
                         f"What is the size of the boot volume of {name}: "
                         f"{_g(bsize)} GB. "
                         f"How big is the boot volume of {name}: {_g(bsize)} GB. "
                         f"{name} boot volume size: {_g(bsize)} GB"
                         + (f", boot volume named \"{bname}\"" if bname else "")
                         + (f", {_g(r.get('boot_volume_vpus_per_gb'))} VPUs per GB"
                            if r.get("boot_volume_vpus_per_gb") is not None else "")
                         + ".")
            else:
                L.append(f"What is the boot volume of {name}, and what is its "
                         f"size: not available in this snapshot. No attached "
                         f"boot volume was readable for this instance.")

            abv = r.get("attached_block_volumes") or []
            if abv:
                L.append(f"Block volumes attached to {name}: "
                         + "; ".join(f"\"{b['name']}\" ({_g(b.get('size_in_gbs'))} GB)"
                                     for b in abv)
                         + f". Total attached block storage for {name}: "
                         f"{sum(_num(b.get('size_in_gbs')) for b in abv):g} GB.")
            else:
                L.append(f"Block volumes attached to {name}: none. "
                         f"{name} has no additional block storage beyond its "
                         f"boot volume.")

            # Networking. Previously absent from the summary entirely.
            if r.get("private_ip") or r.get("subnet_name"):
                L.append(f"What is the IP address of {name}: private IP "
                         f"{r.get('private_ip') or 'unknown'}"
                         + (f", public IP {r['public_ip']}" if r.get("public_ip")
                            else ", no public IP")
                         + f". {name} is in subnet "
                         f"\"{r.get('subnet_name') or 'unknown'}\" "
                         f"({r.get('subnet_cidr') or 'unknown CIDR'}) of VCN "
                         f"\"{r.get('vcn_name') or 'unknown'}\". "
                         + (f"{name} is internet-facing: it has a public IP."
                            if r.get("public_ip")
                            else f"{name} is not internet-facing: it has no "
                                 f"public IP."))

            # Networking and storage shape attributes.
            extras = []
            if sc.get("networking_bandwidth_in_gbps"):
                extras.append(f"network bandwidth {_g(sc['networking_bandwidth_in_gbps'])} Gbps")
            if sc.get("max_vnic_attachments"):
                extras.append(f"up to {sc['max_vnic_attachments']} VNIC(s)")
            if sc.get("gpus"):
                extras.append(f"{sc['gpus']} GPU(s)"
                              + (f" ({sc['gpu_description']})"
                                 if sc.get("gpu_description") else ""))
            if sc.get("local_disks"):
                extras.append(f"{sc['local_disks']} local NVMe disk(s), "
                              f"{_g(sc.get('local_disks_total_size_in_gbs'))} GB total")
            if extras:
                L.append(f"Other hardware for {name}: " + ", ".join(extras) + ".")

            ac = r.get("agent_config") or {}
            lo = r.get("launch_options") or {}
            cfg = []
            if ac.get("is_monitoring_disabled") is not None:
                cfg.append("monitoring "
                           + ("disabled" if ac["is_monitoring_disabled"] else "enabled"))
            if ac.get("is_management_disabled") is not None:
                cfg.append("management agent "
                           + ("disabled" if ac["is_management_disabled"] else "enabled"))
            if lo.get("firmware"):
                cfg.append(f"firmware {lo['firmware']}")
            if lo.get("network_type"):
                cfg.append(f"network type {lo['network_type']}")
            if lo.get("is_pv_encryption_in_transit_enabled") is not None:
                cfg.append("in-transit encryption "
                           + ("on" if lo["is_pv_encryption_in_transit_enabled"] else "off"))
            if cfg:
                L.append(f"Configuration for {name}: " + ", ".join(cfg) + ".")

            if r.get("time_created"):
                L.append(f"{name} was created at {r['time_created']}.")
            if r.get("time_maintenance_reboot_due"):
                L.append(f"{name} has a maintenance reboot due at "
                         f"{r['time_maintenance_reboot_due']}.")
            if r.get("freeform_tags"):
                L.append(f"Tags on {name}: "
                         + ", ".join(f"{k}={v}" for k, v in r["freeform_tags"].items())
                         + ".")
            L.append(f"OCID of {name}: {rid}.")
            L.append("")
    else:
        L.append("No running compute instances were found.")
        L.append("")

    # --- Connectivity and security ---
    res_all = snapshot["resources"]

    def _of(t):
        return [(rid, r) for rid, r in res_all.items()
                if r.get("resource_type") == t]

    L.append("## Internet connectivity and gateways")
    L.append("")
    igws, ngws, sgws = _of("internet_gateway"), _of("nat_gateway"), _of("service_gateway")
    L.append(f"Gateways: {len(igws)} internet gateway(s), {len(ngws)} NAT "
             f"gateway(s), {len(sgws)} service gateway(s), "
             f"{c['local_peering_gateways']} local peering gateway(s), "
             f"{c['drgs']} DRG(s).")
    if not igws:
        L.append("Do I have an internet gateway: No. There are no internet "
                 "gateways in this tenancy, so no subnet has direct inbound "
                 "internet access through one.")
    else:
        for rid, g in igws:
            state = "enabled" if g.get("is_enabled") is not False else "disabled"
            L.append(f"Internet gateway \"{g.get('display_name')}\" is "
                     f"{state} and attached to VCN "
                     f"\"{g.get('vcn_name') or 'unknown'}\". Do I have an "
                     f"internet gateway: yes, \"{g.get('display_name')}\".")
    for rid, g in ngws:
        L.append(f"NAT gateway \"{g.get('display_name')}\" serves VCN "
                 f"\"{g.get('vcn_name') or 'unknown'}\""
                 + (f" with public IP {g['nat_ip']}" if g.get("nat_ip") else "")
                 + ". It gives private subnets outbound-only internet access.")
    for rid, g in sgws:
        L.append(f"Service gateway \"{g.get('display_name')}\" serves VCN "
                 f"\"{g.get('vcn_name') or 'unknown'}\", giving private access "
                 f"to Oracle services without traversing the internet.")
    L.append("")

    rts = _of("route_table")
    if rts:
        L.append(f"There are {len(rts)} route table(s).")
        for rid, rt in sorted(rts, key=lambda kv: kv[1].get("display_name") or ""):
            dests = ", ".join(r["destination"] for r in rt.get("route_rules", [])
                              if r.get("destination")) or "no rules"
            L.append(f"Route table \"{rt.get('display_name')}\" in VCN "
                     f"\"{rt.get('vcn_name') or 'unknown'}\" has "
                     f"{rt.get('rule_count', 0)} rule(s) routing to: {dests}. "
                     + ("It has a default route (0.0.0.0/0) to the internet."
                        if rt.get("has_default_route")
                        else "It has no default 0.0.0.0/0 route."))
        L.append("")

    L.append("## Security rules and internet exposure")
    L.append("")
    sls, nsgs = _of("security_list"), _of("network_security_group")
    open_all = [(rid, r) for rid, r in sls + nsgs if r.get("open_rules")]
    L.append(f"There are {len(sls)} security list(s) and {len(nsgs)} network "
             f"security group(s).")
    if not open_all:
        L.append("Is anything open to the internet: No. No security list or "
                 "network security group has an ingress rule allowing "
                 "0.0.0.0/0. Nothing is exposed to the whole internet.")
    else:
        L.append(f"Is anything open to the internet: YES. "
                 f"{len(open_all)} security rule set(s) allow inbound traffic "
                 f"from 0.0.0.0/0 (the entire internet). "
                 f"What is exposed to the internet: "
                 + "; ".join(f"\"{r.get('display_name')}\" in VCN "
                             f"\"{r.get('vcn_name') or 'unknown'}\""
                             for _, r in open_all) + ".")
        for rid, r in open_all:
            kind = ("security list" if r["resource_type"] == "security_list"
                    else "network security group")
            detail = ", ".join(f"{o['protocol']} {o['ports']}"
                               for o in r["open_rules"])
            L.append(f"The {kind} \"{r.get('display_name')}\" in VCN "
                     f"\"{r.get('vcn_name') or 'unknown'}\" allows inbound "
                     f"traffic from 0.0.0.0/0 on: {detail}. This is open to "
                     f"the entire internet.")
    L.append("")

    # --- Storage ---
    # Every volume gets its own self-contained sentence carrying BOTH the
    # name and the size. Previously the summary held only counts, so the
    # volume name reached the index (via the raw snapshot or a diff line)
    # while the size did not, and "what is the boot volume of X" could be
    # answered while "what is the size of that boot volume" could not.
    vols = [(rid, r) for rid, r in snapshot["resources"].items()
            if r.get("resource_type") in ("boot_volume", "block_volume")]
    L.append("## Block and boot volumes (storage sizes)")
    L.append("")
    if vols:
        boot = [v for _, v in vols if v.get("resource_type") == "boot_volume"]
        blk = [v for _, v in vols if v.get("resource_type") == "block_volume"]
        L.append(f"Total storage: {len(boot)} boot volume(s) totalling "
                 f"{sum(_num(v.get('size_in_gbs')) for v in boot):g} GB, and "
                 f"{len(blk)} block volume(s) totalling "
                 f"{sum(_num(v.get('size_in_gbs')) for v in blk):g} GB.")
        L.append("")
        orphans = [v for _, v in vols if not v.get("attached_instance_name")]
        if orphans:
            L.append(f"Are there any unattached or orphaned volumes: Yes. "
                     f"{len(orphans)} volume(s) are not attached to any "
                     f"instance and are still being billed: "
                     + ", ".join(f"\"{v.get('display_name')}\" "
                                 f"({_g(v.get('size_in_gbs'))} GB)"
                                 for v in orphans) + ".")
        else:
            L.append("Are there any unattached or orphaned volumes: No. "
                     "Every volume is attached to an instance.")
        L.append("")

        for rid, v in sorted(vols, key=lambda kv: kv[1].get("display_name") or ""):
            vname = v.get("display_name")
            kind = ("boot volume" if v.get("resource_type") == "boot_volume"
                    else "block volume")
            owner = v.get("attached_instance_name")
            comp = comps.get(v.get("compartment_id"), {}).get("name", "unknown compartment")
            attach = (f"It is attached to the instance {owner}. "
                      f"The {kind} of {owner} is \"{vname}\". "
                      f"What is the size of the boot volume of {owner}: "
                      f"{_g(v.get('size_in_gbs'))} GB. "
                      f"How big is the {kind} of {owner}: "
                      f"{_g(v.get('size_in_gbs'))} GB. "
                      if owner and v.get("resource_type") == "boot_volume"
                      else (f"It is attached to the instance {owner}. "
                            if owner else "It is not attached to any instance. "))
            L.append(f"The {kind} \"{vname}\" is "
                     f"{_g(v.get('size_in_gbs'))} GB in size. "
                     f"What is the size of \"{vname}\": "
                     f"{_g(v.get('size_in_gbs'))} GB. "
                     f"Size of {vname}: {_g(v.get('size_in_gbs'))} GB"
                     + (f", {_g(v.get('vpus_per_gb'))} VPUs per GB"
                        if v.get("vpus_per_gb") is not None else "")
                     + f". State {v.get('lifecycle_state')}, "
                     f"availability domain {v.get('availability_domain') or 'unknown'}, "
                     f"compartment {comp}. " + attach)
    else:
        L.append("No block or boot volumes were found in the readable "
                 "compartments. Zero volumes.")
    L.append("")

    # --- Drift ---
    if diff is not None:
        L.append("## Changes since the previous snapshot")
        L.append("")
        if not diff.get("has_changes"):
            L.append("What changed: nothing. No changes were detected since "
                     "the previous run. Nothing was added, removed or "
                     "modified in this tenancy.")
        else:
            L.append(f"What changed: {len(diff['added'])} resource(s) added, "
                     f"{len(diff['removed'])} removed, "
                     f"{len(diff['modified'])} modified.")
            L.append("")
            for r in diff["added"]:
                L.append(f"Change - added: a new {r['resource_type']} named "
                         f"\"{r['display_name']}\" was created. It did not "
                         f"exist in the previous snapshot.")
            for r in diff["removed"]:
                L.append(f"Change - removed: the {r['resource_type']} named "
                         f"\"{r['display_name']}\" was deleted. It existed in "
                         f"the previous snapshot and is now gone.")
            for r in diff["modified"]:
                # Field names alone ("shape changed") do not answer "what
                # changed"; the old and new values do, and the diff has
                # been carrying them all along.
                for field, ch in (r.get("changes") or {}).items():
                    L.append(f"Change - modified: the {r['resource_type']} "
                             f"\"{r.get('display_name')}\" had its {field} "
                             f"changed from {_fmt_val(ch.get('old'))} to "
                             f"{_fmt_val(ch.get('new'))}.")
        L.append("")

    return "\n".join(L)


def list_data_sources(agent_mgmt_client, knowledge_base_id: str) -> list:
    """Data sources under a knowledge base, so the OCID can be looked up
    rather than hunted for in the console."""
    items = _safe_list(agent_mgmt_client.list_data_sources,
                       knowledge_base_id=knowledge_base_id)
    return [{"id": d.id, "name": d.display_name,
             "state": d.lifecycle_state} for d in items]


def trigger_ingestion(agent_mgmt_client, data_source_id: str,
                      compartment_id: str, wait: bool = True,
                      timeout_s: int = 900) -> dict | None:
    """Re-index the knowledge base after a summary upload.

    Writing latest-summary.md to the bucket does NOT update the agent. The
    agent answers from a vector index, and that index is only rebuilt when
    a data ingestion job runs. Without this call the bucket holds a current
    report while the agent keeps answering from whenever ingestion last
    ran, which looks exactly like the script failing to collect the data.
    """
    job = agent_mgmt_client.create_data_ingestion_job(
        create_data_ingestion_job_details=(
            oci.generative_ai_agent.models.CreateDataIngestionJobDetails(
                data_source_id=data_source_id,
                compartment_id=compartment_id,
                display_name=f"oci-agent-{datetime.now(timezone.utc):%Y%m%dT%H%M%SZ}",
            )
        )
    ).data
    log.info("Started ingestion job %s", job.id)
    if not wait:
        return {"id": job.id, "state": job.lifecycle_state}

    import time
    deadline = time.time() + timeout_s
    terminal = {"SUCCEEDED", "FAILED", "DELETED"}
    state = job.lifecycle_state
    while state not in terminal and time.time() < deadline:
        time.sleep(15)
        try:
            state = agent_mgmt_client.get_data_ingestion_job(job.id).data.lifecycle_state
        except oci.exceptions.ServiceError as e:
            log.warning("Could not poll ingestion job: %s %s", e.status, e.code)
            break
        log.info("Ingestion job %s: %s", job.id, state)

    if state == "SUCCEEDED":
        log.info("Knowledge base re-indexed; the agent now sees this run.")
    elif state == "FAILED":
        log.error("Ingestion FAILED. The agent is still answering from the "
                  "previous index. Check the job log in the console.")
    elif state not in terminal:
        log.warning("Ingestion still %s after %ds; not waiting further. The "
                    "agent will pick it up once the job finishes.",
                    state, timeout_s)
    return {"id": job.id, "state": state}


def verify_pipeline(clients: dict, args) -> int:
    """Check script -> bucket -> index end to end and name the stale stage.

    Three things must all be current for an answer to be right, and when
    one is stale the symptom is identical to a collection bug: the agent
    says it cannot find something the script demonstrably collects. This
    compares the version stamp at each stage so the failure is located
    rather than guessed at.
    """
    import re

    print("\n" + "=" * 68)
    print("PIPELINE CHECK: script -> bucket -> knowledge base index")
    print("=" * 68)

    print(f"\n1. SCRIPT      report format version {REPORT_VERSION}")

    # --- Stage 2: what is actually in the bucket ---
    bucket_ver, bucket_when = None, None
    bucket_exists = False
    try:
        resp = clients["object_storage"].get_object(
            args.namespace, args.bucket, LATEST_SUMMARY_NAME)
        text = resp.data.content.decode("utf-8")
        bucket_exists = True
        m = re.search(r"report format version:?\s*(\d+)", text, re.I)
        bucket_ver = int(m.group(1)) if m else None
        m2 = re.search(r"Snapshot collected at (\S+?)\.", text)
        bucket_when = m2.group(1) if m2 else None
        print(f"2. BUCKET      {LATEST_SUMMARY_NAME}: version "
              f"{bucket_ver if bucket_ver is not None else 'UNSTAMPED (pre-v7)'}"
              f", collected {bucket_when or 'unknown'}, {len(text)} chars")
    except oci.exceptions.ServiceError as e:
        if e.status == 404:
            print(f"2. BUCKET      {LATEST_SUMMARY_NAME} DOES NOT EXIST.")
            print("               The script has not written the new layout yet.")
        else:
            print(f"2. BUCKET      error {e.status} {e.code}")

    # --- Stage 3: what the agent's index actually holds ---
    agent_ver = None
    try:
        session_id = create_session(clients["agent"], args.agent_endpoint_id)
        answer, _ = ask(clients["agent"], args.agent_endpoint_id, session_id,
                        "What is the report format version, and when was the "
                        "snapshot collected?")
        m = re.search(r"version[^\d]{0,20}(\d+)", answer, re.I)
        agent_ver = int(m.group(1)) if m else None
        print(f"3. INDEX       agent says version "
              f"{agent_ver if agent_ver is not None else 'unknown'}")
        print(f"               (\"{answer.strip()[:160]}\")")
    except ContentModerationRejected:
        print("3. INDEX       blocked by the content moderation guardrail")
    except oci.exceptions.ServiceError as e:
        print(f"3. INDEX       error {e.status} {e.code}")

    # --- Verdict ---
    print("\n" + "-" * 68)
    if not bucket_exists:
        print("VERDICT: the bucket has no current summary. Run:")
        print("    python3 oci_agent.py --full")
    elif bucket_ver is None or bucket_ver < REPORT_VERSION:
        shown = f"v{bucket_ver}" if bucket_ver is not None else "an UNSTAMPED pre-v7 report"
        print(f"VERDICT: the BUCKET is stale. It holds {shown}, the script is "
              f"v{REPORT_VERSION}.\n  The new script has not been run against "
              f"this bucket yet. Run:")
        print("    python3 oci_agent.py --full --data-source-id <ocid>")
    elif agent_ver is None:
        print("VERDICT: the bucket is current, but the agent could not report "
              "a version.\n  Either the data source does not point at the "
              f"{KB_PREFIX} prefix, or no\n  ingestion job has run since the "
              "upload. Check both:")
        print("    python3 oci_agent.py bucket-audit")
        print("    python3 oci_agent.py --full --data-source-id <ocid>")
    elif agent_ver < bucket_ver:
        print(f"VERDICT: the INDEX is stale. The bucket has v{bucket_ver}, the "
              f"agent is answering\n  from v{agent_ver}. The upload happened; "
              "re-indexing did not. Run an ingestion job:")
        print("    python3 oci_agent.py --full --data-source-id <ocid>")
    else:
        print(f"VERDICT: all three stages are at v{agent_ver}. The agent is "
              f"answering from the\n  current report. Any question it still "
              f"cannot answer is a genuine coverage gap --\n  add a row to "
              f"test_coverage.py.")
    print("-" * 68 + "\n")
    return 0


def audit_bucket(object_storage_client, namespace: str, bucket: str,
                 prune: bool = False, keep: int = 10) -> dict:
    """Report what is in the bucket and which objects poison the index.

    Anything outside kb/ that a data source is allowed to see will be
    chunked and retrieved alongside the prose. Raw snapshot JSON is the
    worst offender: it contains every resource name, so it answers "list
    the VCNs" convincingly while being unable to answer anything that
    needs two fields together.
    """
    objs = []
    start = None
    while True:
        resp = object_storage_client.list_objects(
            namespace, bucket, start=start, fields="name,size,timeCreated")
        objs.extend(resp.data.objects)
        start = resp.data.next_start_with
        if not start:
            break

    indexed, polluters, archive = [], [], []
    for o in objs:
        if o.name.startswith(KB_PREFIX):
            indexed.append(o)
        elif o.name in LEGACY_OBJECT_NAMES or o.name.startswith(LEGACY_PREFIXES):
            polluters.append(o)
        elif o.name.startswith(STATE_PREFIX):
            archive.append(o)
        else:
            polluters.append(o)

    print(f"\nBucket {bucket}: {len(objs)} object(s)\n")
    print(f"  Indexed prefix ({KB_PREFIX}) - point the data source HERE:")
    for o in indexed:
        print(f"    {o.name}  ({o.size} bytes)")
    if not indexed:
        print("    (empty - run a snapshot first)")

    print(f"\n  Archive ({STATE_PREFIX}) - keep, but do NOT index: "
          f"{len(archive)} object(s)")

    if polluters:
        print(f"\n  INDEX POLLUTERS at the bucket root: {len(polluters)} object(s)")
        print("  These are from the old layout. If the data source covers the")
        print("  whole bucket, these are being indexed and are the reason the")
        print("  agent can list resource names but not their attributes:")
        for o in polluters[:20]:
            print(f"    {o.name}  ({o.size} bytes)")
        if len(polluters) > 20:
            print(f"    ...and {len(polluters) - 20} more")
        if not prune:
            print("\n  Re-run with --prune to delete them.")
    else:
        print("\n  No index polluters found.")

    deleted = 0
    if prune:
        for o in polluters:
            try:
                object_storage_client.delete_object(namespace, bucket, o.name)
                deleted += 1
            except oci.exceptions.ServiceError as e:
                log.warning("Could not delete %s: %s", o.name, e.code)
        # Trim the archive too, oldest first.
        for group in (f"{STATE_PREFIX}history/", f"{STATE_PREFIX}summaries/"):
            old = sorted([o for o in archive if o.name.startswith(group)],
                         key=lambda o: o.name)[:-keep or None]
            for o in old:
                try:
                    object_storage_client.delete_object(namespace, bucket, o.name)
                    deleted += 1
                except oci.exceptions.ServiceError as e:
                    log.warning("Could not delete %s: %s", o.name, e.code)
        print(f"\n  Deleted {deleted} object(s).")

    print(f"\n  Data source should be: bucket {bucket}, prefix {KB_PREFIX}\n")
    return {"total": len(objs), "indexed": len(indexed),
            "archive": len(archive), "polluters": len(polluters),
            "deleted": deleted}


def save_summary(object_storage_client, namespace: str, bucket: str,
                 summary_md: str, collected_at: str) -> str:
    """Write the prose summary next to the snapshot, as Markdown.

    latest-summary.md is overwritten each run (point the knowledge base
    data source at it for current state); summaries/<timestamp>.md keeps
    the history so the agent can answer questions about past runs too.
    """
    body = summary_md.encode("utf-8")
    ts = collected_at.replace(":", "-")

    object_storage_client.put_object(
        namespace, bucket, LATEST_SUMMARY_NAME, body,
        content_type="text/markdown")
    # Archived OUTSIDE the indexed prefix on purpose: an old summary in the
    # index competes with the current one and lets the agent state facts
    # that were true weeks ago.
    hist_name = f"{STATE_PREFIX}summaries/{ts}.md"
    object_storage_client.put_object(
        namespace, bucket, hist_name, body,
        content_type="text/markdown")

    log.info("Saved knowledge-base summary to %s (indexed) and %s (archive)",
             LATEST_SUMMARY_NAME, hist_name)
    return hist_name


def save_snapshot(object_storage_client, namespace: str, bucket: str, snapshot: dict) -> str:
    """Overwrite latest.json (next run's diff baseline) and archive an
    immutable, timestamped copy under history/."""
    body = json.dumps(snapshot, indent=2).encode("utf-8")

    object_storage_client.put_object(namespace, bucket, LATEST_OBJECT_NAME, body)

    ts = snapshot["collected_at"].replace(":", "-")
    history_name = f"{STATE_PREFIX}history/{ts}.json"
    object_storage_client.put_object(namespace, bucket, history_name, body)

    log.info("Saved snapshot to %s and %s", LATEST_OBJECT_NAME, history_name)
    return history_name


# ---------------------------------------------------------------------------
# Diff logic
# ---------------------------------------------------------------------------

def _checksum(resource: dict) -> str:
    return hashlib.sha256(json.dumps(resource, sort_keys=True).encode()).hexdigest()


def _filter_compute(resources: dict) -> dict:
    """Keep only resources the diff reports on (compute + network)."""
    return {
        rid: r for rid, r in resources.items()
        if r.get("resource_type") in TRACKED_RESOURCE_TYPES
    }


def diff_snapshots(old_snapshot, new_snapshot: dict) -> dict:
    old_resources = _filter_compute(old_snapshot["resources"]) if old_snapshot else {}
    new_resources = _filter_compute(new_snapshot["resources"])

    old_ids = set(old_resources)
    new_ids = set(new_resources)

    added = sorted(new_ids - old_ids)
    removed = sorted(old_ids - new_ids)
    common = old_ids & new_ids

    modified = []
    for rid in sorted(common):
        old_r, new_r = old_resources[rid], new_resources[rid]
        if _checksum(old_r) != _checksum(new_r):
            changed_fields = {}
            for key in set(old_r) | set(new_r):
                if old_r.get(key) != new_r.get(key):
                    changed_fields[key] = {"old": old_r.get(key), "new": new_r.get(key)}
            modified.append({"id": rid, "resource_type": new_r.get("resource_type"),
                             "display_name": new_r.get("display_name"),
                             "changes": changed_fields})

    result = {
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "added": [{"id": rid, "resource_type": new_resources[rid]["resource_type"],
                   "display_name": new_resources[rid].get("display_name")} for rid in added],
        "removed": [{"id": rid, "resource_type": old_resources[rid]["resource_type"],
                     "display_name": old_resources[rid].get("display_name")} for rid in removed],
        "modified": modified,
    }
    result["has_changes"] = bool(result["added"] or result["removed"] or result["modified"])
    return result


# ---------------------------------------------------------------------------
# Notification
# ---------------------------------------------------------------------------

def notify(ons_client, topic_id: str, diff: dict) -> None:
    lines = [
        f"OCI change detected at {diff['generated_at']}",
        f"  Added:    {len(diff['added'])}",
        f"  Removed:  {len(diff['removed'])}",
        f"  Modified: {len(diff['modified'])}",
        "",
    ]
    for r in diff["added"]:
        lines.append(f"[+] {r['resource_type']} {r['display_name']} ({r['id']})")
    for r in diff["removed"]:
        lines.append(f"[-] {r['resource_type']} {r['display_name']} ({r['id']})")
    for r in diff["modified"]:
        lines.append(f"[~] {r['resource_type']} {r.get('display_name')} ({r['id']}) "
                     f"changed fields: {list(r['changes'])}")

    ons_client.publish_message(
        topic_id,
        oci.ons.models.MessageDetails(
            title="OCI Resource Change Detected",
            body="\n".join(lines),
        ),
    )
    log.info("Published notification to topic %s", topic_id)


# ---------------------------------------------------------------------------
# Reusable snapshot entry point (CLI, chat command, and Functions handler)
# ---------------------------------------------------------------------------

def run_snapshot(compartment_id: str = COMPARTMENT_ID, bucket: str = BUCKET,
                 namespace: str = NAMESPACE, region: str | None = REGION,
                 auth_mode: str = "config", profile: str = OCI_CONFIG_PROFILE,
                 notification_topic_id: str | None = None,
                 recursive: bool = False, clients: dict | None = None,
                 return_snapshot: bool = False):
    """Run one full snapshot+diff cycle and return the diff dict. Pass an
    existing `clients` dict to reuse clients (the chat loop does this).
    With return_snapshot=True, returns (diff, snapshot) so callers can
    reuse the inventory instead of fetching it all over again."""
    clients = clients or get_clients(auth_mode, profile, region)

    new_snapshot = build_inventory(clients, compartment_id, recursive)
    old_snapshot = load_previous_snapshot(clients["object_storage"], namespace, bucket)
    diff = diff_snapshots(old_snapshot, new_snapshot)

    save_snapshot(clients["object_storage"], namespace, bucket, new_snapshot)

    if diff["has_changes"]:
        log.info("CHANGES DETECTED: +%d added, -%d removed, ~%d modified",
                 len(diff["added"]), len(diff["removed"]), len(diff["modified"]))
        if notification_topic_id:
            notify(clients["ons"], notification_topic_id, diff)
    else:
        log.info("No changes detected since last run.")

    return (diff, new_snapshot) if return_snapshot else diff


def summarize_with_agent(clients: dict, agent_endpoint_id: str, session_id: str,
                         snapshot: dict, report: dict, diff: dict | None = None):
    """Ask the agent to interpret THIS run's data.

    The agent is retrieval-backed: given a bare JSON blob it tends to
    search its knowledge base instead of reading the prompt, then answers
    "no information available in the provided references". Two changes fix
    that: send the prose summary rather than raw JSON (it reads as a
    document, not a data structure), and say explicitly that the report
    below is the authoritative source for this question.
    """
    summary_md = build_summary_markdown_compact(snapshot, report, diff)

    prompt = (
        "Below is a live report generated from my OCI tenancy just now. "
        "Answer using ONLY the report below - it is more current and more "
        "authoritative than anything in your knowledge base, so do not "
        "search for or rely on other documents.\n\n"
        "Based on the report, tell me:\n"
        "1. The scale of the tenancy: how many compartments, VCNs, "
        "subnets and compute instances.\n"
        "2. Whether there are any overlapping CIDR ranges, and if so "
        "which ones are an active problem versus a future one.\n"
        "3. Anything that changed since the last run that looks risky "
        "or unintended.\n"
        "4. What I should look at next.\n\n"
        "--- BEGIN REPORT ---\n"
        f"{summary_md}\n"
        "--- END REPORT ---"
    )
    return ask(clients["agent"], agent_endpoint_id, session_id, prompt)


def summarize_diff_with_agent(clients: dict, agent_endpoint_id: str,
                              session_id: str, diff: dict):
    """Kept for the chat loop's 'explain' command, which has a diff but no
    full report to hand."""
    payload = json.dumps(diff, indent=2)
    if len(payload) > AGENT_REPORT_BUDGET:
        # Keep the shape of the change rather than every OCID.
        trimmed = {
            "generated_at": diff.get("generated_at"),
            "has_changes": diff.get("has_changes"),
            "counts": {"added": len(diff.get("added", [])),
                       "removed": len(diff.get("removed", [])),
                       "modified": len(diff.get("modified", []))},
            "added": diff.get("added", [])[:25],
            "removed": diff.get("removed", [])[:25],
            "modified": [{"display_name": m.get("display_name"),
                          "resource_type": m.get("resource_type"),
                          "changed_fields": list(m.get("changes", {}))}
                         for m in diff.get("modified", [])[:25]],
            "note": "Truncated to the first 25 of each category.",
        }
        payload = json.dumps(trimmed, indent=2)[:AGENT_REPORT_BUDGET]
    prompt = (
        "Below is a resource change diff generated from my OCI tenancy "
        "just now. Answer using ONLY this diff - it is current and "
        "authoritative, so do not search your knowledge base.\n\n"
        "Summarise what changed, flag anything risky or unintended, and "
        "say what I should check.\n\n"
        "--- BEGIN DIFF ---\n"
        f"{payload}\n"
        "--- END DIFF ---"
    )
    return ask(clients["agent"], agent_endpoint_id, session_id, prompt)


# ---------------------------------------------------------------------------
# Local answers (used when the agent is unavailable or refuses the input)
# ---------------------------------------------------------------------------

# Set by build_inventory so the chat loop can answer from the run it just
# did without another round of API calls.
_LAST_SNAPSHOT: dict | None = None
_LAST_NETWORK: dict | None = None


def _norm(s: str) -> str:
    """Fold the separators people mix up in resource names."""
    return "".join(ch for ch in (s or "").lower() if ch.isalnum())


def _find_instances_by_name(snapshot: dict, question: str) -> list:
    """Instances whose display name appears in the question.

    Matched on alphanumerics only, so "Blinkit_spoke_instance",
    "blinkit-spoke-instance" and "Blinkit spoke instance" all hit the same
    resource.
    """
    q = _norm(question)
    hits = []
    for rid, r in snapshot.get("resources", {}).items():
        if r.get("resource_type") != "compute_instance":
            continue
        name = r.get("display_name")
        if name and len(_norm(name)) >= 4 and _norm(name) in q:
            hits.append((rid, r))
    return hits


def _instance_fact_sheet(rid: str, r: dict, snapshot: dict) -> str:
    comps = snapshot.get("compartments", {}) or {}
    sc = r.get("shape_config") or {}
    comp = comps.get(r.get("compartment_id"), {}).get("name", "unknown")
    bsize = r.get("boot_volume_size_in_gbs_actual") or r.get("boot_volume_size_in_gbs")
    lines = [
        f"{r.get('display_name')}",
        f"  state          {r.get('lifecycle_state')}",
        f"  shape          {r.get('shape')}",
        f"  CPU            {_g(sc.get('ocpus'))} OCPU / {_g(_vcpus(r) or None)} vCPU"
        + (f"  ({sc['processor_description']})" if sc.get("processor_description") else ""),
        f"  memory         {_g(sc.get('memory_in_gbs'))} GB",
        f"  OS             {_os_label(r)}",
        f"  image          {r.get('image_name') or 'n/a'}",
        f"  boot volume    {_g(bsize)} GB"
        + (f"  ({r['boot_volume_name']})" if r.get("boot_volume_name") else ""),
        f"  compartment    {comp}",
        f"  region / AD    {r.get('region') or '?'} / {r.get('availability_domain') or '?'}",
        f"  created        {r.get('time_created')}",
        f"  OCID           {rid}",
    ]
    return "\n".join(lines)


def _overlap_answer(network: dict | None) -> str | None:
    if not network:
        return None
    ov = network.get("overlaps") or []
    if not ov:
        return (f"No network overlaps were found. All "
                f"{network['counts'].get('vcns')} VCN(s) and "
                f"{network['counts'].get('subnets')} subnet(s) use distinct "
                f"address space.")
    oc = network.get("overlap_counts", {})
    lines = [f"{oc.get('total')} overlap(s): {oc.get('vcn_vcn')} VCN-to-VCN, "
             f"{oc.get('subnet_subnet')} cross-VCN subnet, "
             f"{oc.get('live')} live conflict(s)."]
    for n, o in enumerate(sorted(ov, key=lambda x: (not x["peered"], x["kind"])), 1):
        tag = "LIVE CONFLICT" if o["peered"] else "latent"
        lines.append(f"  {n}. [{tag}] {o['a']['name']} ({o['a']['cidr']}) "
                     f"overlaps {o['b']['name']} ({o['b']['cidr']}) "
                     f"- {o['relation']}")
    return "\n".join(lines)


def answer_locally(snapshot: dict | None, question: str) -> str | None:
    """Answer straightforward inventory questions from the snapshot.

    Deliberately narrow: it handles per-instance attribute lookups and
    lifecycle-state questions, which are exactly the ones that fail when
    the knowledge base is stale or the guardrail rejects the question.
    Returns None when the question is outside that scope, so the caller
    can report the original failure rather than guess.
    """
    if not snapshot or not snapshot.get("resources"):
        return None
    q = question.lower()

    if "overlap" in q or ("overlapping" in q and "cidr" in q):
        ans = _overlap_answer(_LAST_NETWORK)
        if ans:
            return ans

    named = _find_instances_by_name(snapshot, question)
    if named:
        return "\n\n".join(_instance_fact_sheet(rid, r, snapshot)
                           for rid, r in named[:5])

    # Volume named directly, e.g. "how big is Hub_instance (Boot Volume)".
    qn = _norm(question)
    vhits = [v for v in snapshot["resources"].values()
             if v.get("resource_type") in ("boot_volume", "block_volume")
             and v.get("display_name")
             and len(_norm(v["display_name"])) >= 4
             and _norm(v["display_name"]) in qn]
    if vhits:
        return "\n".join(
            f"{v['display_name']}: {_g(v.get('size_in_gbs'))} GB"
            + (f", {_g(v.get('vpus_per_gb'))} VPUs/GB" if v.get("vpus_per_gb") is not None else "")
            + f", {v.get('lifecycle_state')}"
            + (f", attached to {v['attached_instance_name']}"
               if v.get("attached_instance_name") else ", not attached")
            for v in vhits[:5])

    insts = [(rid, r) for rid, r in snapshot["resources"].items()
             if r.get("resource_type") == "compute_instance"]
    if not insts:
        return None

    for state, words in (("TERMINATED", ("terminated", "deleted")),
                         ("STOPPED", ("stopped", "shut down", "powered off")),
                         ("RUNNING", ("running", "live", "up"))):
        if any(w in q for w in words) and "instance" in q:
            match = [r for _, r in insts if r.get("lifecycle_state") == state]
            if not match:
                return (f"No. There are no instances in the {state} state "
                        f"in the snapshot from {snapshot.get('collected_at')}.")
            return (f"Yes - {len(match)} instance(s) in the {state} state:\n"
                    + "\n".join(f"  - {r.get('display_name')} "
                                f"({r.get('shape')})" for r in match))

    if "how many" in q and "instance" in q:
        live = [r for _, r in insts if r.get("lifecycle_state") != "TERMINATED"]
        return (f"{len(live)} instance(s), excluding terminated "
                f"({len(insts)} including them), as of "
                f"{snapshot.get('collected_at')}.")
    return None



def chat_loop(clients: dict, args, session_id: str | None = None,
              last_diff: dict | None = None) -> int:
    """Interactive prompt. Pass session_id/last_diff to continue an existing
    session (the 'all' command does this so the agent keeps the context)."""
    if session_id is None:
        session_id = create_session(clients["agent"], args.agent_endpoint_id)
    print(f"\nSession started ({session_id})")
    print(f"Agent endpoint: {args.agent_endpoint_id}")
    print(f"Region: {args.region}   Compartment: {args.compartment_id}")
    print("Commands: snapshot | explain | network | explain network | "
          "instances | resources | exit\n")

    last_network = None

    if args.question:
        answer, citations = ask(clients["agent"], args.agent_endpoint_id,
                                session_id, args.question)
        print_answer(answer, citations)
        return 0

    while True:
        try:
            question = input("You: ").strip()
        except (EOFError, KeyboardInterrupt):
            print("\nBye!")
            break

        if not question:
            continue
        if question.lower() in ("exit", "quit"):
            break

        low = question.lower()

        if low in ("snapshot", "diff", "changes"):
            try:
                last_diff = run_snapshot(
                    compartment_id=args.compartment_id,
                    bucket=args.bucket,
                    namespace=args.namespace,
                    region=args.region,
                    notification_topic_id=args.notification_topic_id,
                    recursive=args.recursive,
                    clients=clients,
                )
                print(json.dumps(last_diff, indent=2))
                print("\n(type 'explain' to have the agent summarise this)\n")
            except oci.exceptions.ServiceError as e:
                print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        if low == "explain":
            if not last_diff:
                print("No diff yet -- run 'snapshot' first.\n")
                continue
            try:
                answer, citations = summarize_diff_with_agent(
                    clients, args.agent_endpoint_id, session_id, last_diff)
                print_answer(answer, citations)
            except oci.exceptions.ServiceError as e:
                print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        if low in ("network", "overlap", "overlaps", "vcns", "compartments"):
            try:
                last_network = run_network(
                    compartment_id=args.compartment_id,
                    region=args.region,
                    recursive=args.recursive,
                    clients=clients,
                    out_json=args.network_json,
                    all_regions=args.all_regions,
                    tenancy_id=args.tenancy_id,
                    profile=args.profile,
                    auth_mode=getattr(args, "auth_mode", "config"),
                )
                print("(type 'explain network' to have the agent interpret this)\n")
            except oci.exceptions.ServiceError as e:
                print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        if low in ("explain network", "explain overlaps"):
            if not last_network:
                print("No network report yet -- run 'network' first.\n")
                continue
            try:
                answer, citations = summarize_network_with_agent(
                    clients, args.agent_endpoint_id, session_id, last_network)
                print_answer(answer, citations)
            except oci.exceptions.ServiceError as e:
                print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        if low in ("instances", "compute", "list instances", "vms"):
            try:
                run_instances(
                    compartment_id=args.compartment_id,
                    region=args.region,
                    recursive=args.recursive,
                    clients=clients,
                    all_regions=args.all_regions,
                    tenancy_id=args.tenancy_id,
                    include_terminated=args.include_terminated,
                    show_empty=args.show_empty,
                    with_ips=args.with_ips,
                    out_csv=args.instances_csv,
                    profile=args.profile,
                    auth_mode=getattr(args, "auth_mode", "config"),
                )
            except oci.exceptions.ServiceError as e:
                print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        if low in ("resources", "list resources"):
            try:
                print_and_save_resources(list_all_resources(clients["search"]), args.out)
            except oci.exceptions.ServiceError as e:
                print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        try:
            answer, citations = ask(clients["agent"], args.agent_endpoint_id,
                                    session_id, question)
        except ContentModerationRejected as e:
            local = answer_locally(_LAST_SNAPSHOT, question)
            print(f"\nThe agent endpoint's content moderation guardrail "
                  f"rejected that message ({e}). This fires on ordinary "
                  f"infrastructure wording -- underscored resource names, "
                  f"OCIDs, IPs -- and is a false positive here.")
            if local:
                print("\nAnswering from the local snapshot instead:\n")
                print(local + "\n")
            else:
                print("Run 'snapshot' first and I can answer instance "
                      "questions locally, or turn off input moderation on "
                      "the agent endpoint (Agent Endpoint > Edit > "
                      "Content moderation).\n")
            continue
        except oci.exceptions.ServiceError as e:
            print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        # The knowledge base only knows what the last summary upload told
        # it. When it says so, fall back to the snapshot in memory, which
        # is current by definition.
        if answer and "unsure about the answer" in answer.lower():
            local = answer_locally(_LAST_SNAPSHOT, question)
            if local:
                print("\nThe knowledge base could not answer that. From the "
                      "local snapshot:\n")
                print(local + "\n")
                continue

        print_answer(answer, citations)

    return 0


def run_network(compartment_id: str = COMPARTMENT_ID, region: str | None = REGION,
                auth_mode: str = "config", profile: str = OCI_CONFIG_PROFILE,
                recursive: bool = True, clients: dict | None = None,
                out_json: str | None = None, all_regions: bool = False,
                tenancy_id: str = TENANCY_ID, regions: list | None = None,
                snapshot: dict | None = None) -> dict:
    """Report compartment/VCN/subnet counts and every CIDR overlap.
    Read-only: touches no Object Storage. Pass `snapshot` to reuse an
    inventory that was already built, instead of re-fetching everything."""
    clients = clients or get_clients(auth_mode, profile, region)

    if snapshot is not None:
        report = analyze_network(snapshot["resources"], snapshot.get("compartments"))
        print_network_report(report)
        if out_json:
            with open(out_json, "w") as f:
                json.dump(report, f, indent=2)
            print(f"Network report saved to {out_json}\n")
        return report

    _reset_skips()
    if regions:
        target_regions = regions
    elif all_regions:
        target_regions = list_subscribed_regions(clients["identity"], tenancy_id)
        if target_regions:
            log.info("Tenancy is subscribed to %d region(s): %s",
                     len(target_regions), ", ".join(target_regions))
    else:
        target_regions = None

    if target_regions and len(target_regions) > 0:
        snapshot = build_inventory_multi_region(
            target_regions, compartment_id, recursive, auth_mode, profile)
    else:
        snapshot = build_inventory(clients, compartment_id, recursive)
        for res in snapshot["resources"].values():
            res.setdefault("region", region)

    report = analyze_network(snapshot["resources"], snapshot.get("compartments"))
    print_network_report(report)
    report_skips()

    if out_json:
        with open(out_json, "w") as f:
            json.dump(report, f, indent=2)
        print(f"Network report saved to {out_json}\n")

    return report


def summarize_network_with_agent(clients: dict, agent_endpoint_id: str,
                                 session_id: str, report: dict):
    """Ask the agent about the topology and any overlaps."""
    slim = {
        "counts": report["counts"],
        "overlap_counts": report["overlap_counts"],
        "overlaps": report["overlaps"],
        "vcns": [{"name": v.get("display_name"), "cidrs": v.get("cidr_blocks"),
                  "compartment_id": v.get("compartment_id")}
                 for v in report["vcns"].values()],
        "subnets": [{"name": s.get("display_name"), "cidr": s.get("cidr_block"),
                     "vcn_id": s.get("vcn_id"),
                     "private": s.get("prohibit_public_ip_on_vnic")}
                    for s in report["subnets"].values()],
    }
    payload = json.dumps(slim, indent=2)
    if len(payload) > AGENT_REPORT_BUDGET:
        # Drop the per-resource lists; keep counts and the overlap findings.
        slim.pop("subnets", None)
        slim["vcns"] = slim.get("vcns", [])[:40]
        slim["note"] = "Per-subnet detail omitted to fit the input limit."
        payload = json.dumps(slim, indent=2)[:AGENT_REPORT_BUDGET]
    prompt = (
        "Below is the live network topology of my OCI tenancy, generated "
        "just now, including any overlapping CIDR ranges. Answer using "
        "ONLY this report - it is current and authoritative, so do not "
        "search your knowledge base for other documents.\n\n"
        "Tell me how many compartments, VCNs and subnets I have, explain "
        "which overlaps are an active problem versus merely latent, and "
        "what I should do about them.\n\n"
        "--- BEGIN REPORT ---\n"
        f"{payload}\n"
        "--- END REPORT ---"
    )
    return ask(clients["agent"], agent_endpoint_id, session_id, prompt)


# ---------------------------------------------------------------------------
# 'all' - run every stage in one pass
# ---------------------------------------------------------------------------

def run_all(clients: dict, args) -> int:
    """Everything in one pass. The inventory is fetched ONCE and reused by
    the snapshot diff, the network report and the instance report -- these
    used to re-fetch it three times over, which at tenancy scope meant
    three times the API calls for identical data."""
    _reset_skips()
    diff = None
    net_report = None
    snapshot = None

    # ---- Stage 1: build the inventory (the only expensive part) ----------
    print("\n" + "=" * 70)
    print("[1/6] COLLECTING INVENTORY")
    print("=" * 70)
    regions = None
    if args.all_regions:
        regions = list_subscribed_regions(clients["identity"], args.tenancy_id)
        if regions:
            log.info("Subscribed region(s): %s", ", ".join(regions))
    try:
        if regions and len(regions) > 1:
            snapshot = build_inventory_multi_region(
                regions, args.compartment_id, args.recursive,
                args.auth_mode, args.profile)
        else:
            snapshot = build_inventory(clients, args.compartment_id, args.recursive)
            for res in snapshot["resources"].values():
                res.setdefault("region", args.region)
    except oci.exceptions.ServiceError as e:
        print(f"OCI service error: {e.status} {e.code} - {e.message}")
        return 1

    # ---- Stage 2: diff against the stored baseline -----------------------
    print("\n" + "=" * 70)
    print("[2/6] SNAPSHOT + DIFF")
    print("=" * 70)
    if args.skip_snapshot:
        print("  Skipped (--skip-snapshot): no Object Storage read/write.\n")
    else:
        try:
            old = load_previous_snapshot(clients["object_storage"],
                                         args.namespace, args.bucket)
            diff = diff_snapshots(old, snapshot)
            save_snapshot(clients["object_storage"], args.namespace,
                          args.bucket, snapshot)
            if diff["has_changes"]:
                log.info("CHANGES: +%d added, -%d removed, ~%d modified",
                         len(diff["added"]), len(diff["removed"]),
                         len(diff["modified"]))
                if args.notification_topic_id:
                    notify(clients["ons"], args.notification_topic_id, diff)
            else:
                log.info("No changes detected since last run.")
            print(json.dumps(diff, indent=2))
        except oci.exceptions.ServiceError as e:
            print(f"OCI service error: {e.status} {e.code} - {e.message}")
            print("  (bucket missing or no access -- continuing; "
                  "use --skip-snapshot to silence this)\n")

    # ---- Stage 3: network topology + overlaps ----------------------------
    print("\n" + "=" * 70)
    print("[3/6] NETWORK TOPOLOGY + CIDR OVERLAPS")
    print("=" * 70)
    net_report = run_network(clients=clients, out_json=args.network_json,
                             snapshot=snapshot)

    # Prose summary for the Generative AI Agent knowledge base. Written
    # after the network report because it needs the overlap findings,
    # which exist nowhere in the raw snapshot.
    if not args.skip_snapshot and net_report is not None:
        try:
            summary_md = build_summary_markdown(snapshot, net_report, diff)
            save_summary(clients["object_storage"], args.namespace,
                         args.bucket, summary_md, snapshot["collected_at"])
            if args.summary_out:
                with open(args.summary_out, "w") as f:
                    f.write(summary_md)
                print(f"  Summary also written to {args.summary_out}")

            # The upload alone changes nothing the agent can see.
            if args.data_source_id and not args.no_ingest:
                trigger_ingestion(clients["agent_mgmt"], args.data_source_id,
                                  args.compartment_id, wait=not args.no_wait_ingest)
            elif not args.data_source_id:
                print("  NOTE: summary uploaded, but the knowledge base was "
                      "NOT re-indexed. The agent will keep answering from "
                      "its previous index until a data ingestion job runs. "
                      "Pass --data-source-id (or set DATA_SOURCE_ID) to "
                      "trigger it automatically.")
        except oci.exceptions.ServiceError as e:
            print(f"  Could not save summary: {e.status} {e.code}")

    # ---- Stage 4: instances by compartment -------------------------------
    print("\n" + "=" * 70)
    print("[4/6] COMPUTE INSTANCES BY COMPARTMENT")
    print("=" * 70)
    vnics = {}
    if args.with_ips:
        log.info("Resolving VNICs / IP addresses")
        try:
            vnics = fetch_instance_vnics(clients["compute"], clients["network"],
                                         list(snapshot.get("compartments", {})))
        except oci.exceptions.ServiceError as e:
            print(f"OCI service error resolving VNICs: {e.code}")
    subnets = {rid: r for rid, r in snapshot["resources"].items()
               if r.get("resource_type") == "subnet"}
    print_instance_report(snapshot["resources"], snapshot.get("compartments", {}),
                          vnics, args.include_terminated, args.show_empty, subnets)
    if args.instances_csv:
        run_instances(clients=clients, snapshot=snapshot,
                      include_terminated=args.include_terminated,
                      show_empty=args.show_empty, out_csv=args.instances_csv)

    # ---- Stage 5: everything else via Resource Search --------------------
    print("=" * 70)
    print("[5/6] FULL TENANCY RESOURCE INVENTORY (all resource types)")
    print("=" * 70)
    try:
        print_and_save_resources(list_all_resources(clients["search"]), args.out)
    except oci.exceptions.ServiceError as e:
        print(f"OCI service error: {e.status} {e.code} - {e.message}")

    report_skips()

    # ---- Stage 6: hand it to the agent, then chat ------------------------
    print("=" * 70)
    print("[6/6] ASK THE AGENT")
    print("=" * 70)
    session_id = create_session(clients["agent"], args.agent_endpoint_id)
    try:
        if net_report is not None:
            # One grounded call covering counts, overlaps and drift,
            # instead of two blob-pastes that the agent answered from its
            # knowledge base rather than from the data.
            answer, citations = summarize_with_agent(
                clients, args.agent_endpoint_id, session_id,
                snapshot, net_report, diff)
            print_answer(answer, citations)
        if args.question:
            answer, citations = ask(clients["agent"], args.agent_endpoint_id,
                                    session_id, args.question)
            print_answer(answer, citations)
    except oci.exceptions.ServiceError as e:
        print(f"OCI service error: {e.status} {e.code} - {e.message}")

    if args.no_chat:
        print("Done.\n")
        return 0

    print("=" * 70)
    print("INTERACTIVE CHAT")
    print("=" * 70)
    return chat_loop(clients, args, session_id=session_id, last_diff=diff)


# ---------------------------------------------------------------------------
# CLI
# ---------------------------------------------------------------------------

def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        description="OCI Generative AI Agent chat + compute change detection")
    parser.add_argument("command", nargs="?", default="chat",
                        choices=["all", "chat", "snapshot", "network",
                                 "instances", "resources", "bucket-audit",
                                 "verify"],
                        help="what to run (default: chat). 'all' runs "
                             "snapshot, network, instances, resources, then "
                             "the agent, then opens the chat prompt.")

    parser.add_argument("-q", "--question", default=None,
                        help="ask one question non-interactively and exit")
    parser.add_argument("--no-chat", action="store_true",
                        help="with 'all': skip the interactive prompt at the "
                             "end (use for cron / CI)")

    parser.add_argument("--agent-endpoint-id", default=AGENT_ENDPOINT_ID)
    parser.add_argument("--agent-id", default=AGENT_ID,
                        help="informational; runtime calls use the endpoint")
    parser.add_argument("--tenancy-id", default=TENANCY_ID)
    parser.add_argument("--compartment-id", default=COMPARTMENT_ID)
    parser.add_argument("--bucket", default=BUCKET)
    parser.add_argument("--namespace", default=NAMESPACE,
                        help="Object Storage namespace")
    parser.add_argument("--data-source-id", default=DATA_SOURCE_ID,
                        help="Knowledge base data source OCID. Uploading the "
                             "summary does not update the agent; supplying "
                             "this re-indexes it so the agent sees this run.")
    parser.add_argument("--prune", action="store_true",
                        help="with 'bucket-audit': delete index-polluting "
                             "objects and trim the archive")
    parser.add_argument("--keep", type=int, default=10,
                        help="archive files to keep when pruning (default 10)")
    parser.add_argument("--no-ingest", action="store_true",
                        help="upload the summary but skip re-indexing")
    parser.add_argument("--no-wait-ingest", action="store_true",
                        help="start the ingestion job but do not wait for it")
    parser.add_argument("--list-data-sources", metavar="KNOWLEDGE_BASE_ID",
                        help="print the data source OCIDs under a knowledge "
                             "base and exit")
    parser.add_argument("--region", default=REGION)
    parser.add_argument("--out", default="resources.csv",
                        help="CSV path for the 'resources' inventory")
    parser.add_argument("--summary-out", default=None,
                        help="also write the knowledge-base summary "
                             "Markdown to this local path")
    parser.add_argument("--network-json", default=None,
                        help="also write the network/overlap report to this "
                             "JSON path")

    parser.add_argument("--instance-principal", action="store_true",
                        help="use instance principal auth (OCI Compute instance)")
    parser.add_argument("--resource-principal", action="store_true",
                        help="use resource principal auth (OCI Functions)")
    parser.add_argument("--profile", default=OCI_CONFIG_PROFILE,
                        help="~/.oci/config profile name")

    parser.add_argument("--notification-topic-id", default=None,
                        help="ONS topic OCID to publish change alerts to")
    parser.add_argument("--full", action="store_true",
                        help="ONE-SHOT EVERYTHING: implies 'all' over the "
                             "whole tenancy, recursive, with IPs, terminated "
                             "instances shown, empty compartments listed, "
                             "every subscribed region, and no chat prompt. "
                             "Writes resources.csv, instances.csv and "
                             "network.json.")
    parser.add_argument("--skip-snapshot", action="store_true",
                        help="with 'all': skip the Object Storage "
                             "read/write/diff stage (use when you have no "
                             "bucket, or just want a read-only report)")
    parser.add_argument("--include-terminated", action="store_true",
                        help="with 'instances': also show TERMINATED "
                             "instances (hidden by default)")
    parser.add_argument("--show-empty", action="store_true",
                        help="with 'instances': also list compartments that "
                             "hold no instances")
    parser.add_argument("--with-ips", action="store_true",
                        help="with 'instances': resolve each instance's "
                             "primary VNIC private/public IP and subnet "
                             "(extra API calls)")
    parser.add_argument("--instances-csv", default=None,
                        help="with 'instances': also write the list to this "
                             "CSV path")
    parser.add_argument("--all-regions", action="store_true",
                        help="scan every region the tenancy is subscribed to "
                             "(compute and networking are regional, so a "
                             "single-region scan misses everything else)")
    parser.add_argument("--tenancy", action="store_true",
                        help="scan the WHOLE tenancy: sets the root "
                             "compartment to --tenancy-id and forces "
                             "--recursive (overrides --compartment-id)")
    parser.add_argument("--recursive", action="store_true",
                        help="also scan sub-compartments of --compartment-id")
    return parser


def main() -> int:
    args = build_parser().parse_args()

    if args.resource_principal:
        auth_mode = "resource_principal"
    elif args.instance_principal:
        auth_mode = "instance_principal"
    else:
        auth_mode = "config"

    if "REPLACE_WITH" in args.agent_endpoint_id:
        print("Set AGENT_ENDPOINT (env var) or --agent-endpoint-id first.")
        return 1

    args.auth_mode = auth_mode

    if args.full:
        args.command = "all"
        args.tenancy = True
        args.recursive = True
        args.all_regions = True
        args.with_ips = True
        args.include_terminated = True
        args.show_empty = True
        args.no_chat = True
        args.network_json = args.network_json or "network.json"
        args.instances_csv = args.instances_csv or "instances.csv"
        args.summary_out = args.summary_out or "summary.md"
        log.info("--full: tenancy-wide, all regions, all detail, no chat")

    if args.tenancy:
        if not args.tenancy_id:
            print("--tenancy needs --tenancy-id (or the TENANCY_ID env var).")
            return 1
        args.compartment_id = args.tenancy_id
        args.recursive = True
        log.info("Tenancy-wide scan: root=%s", args.tenancy_id)

    if _is_tenancy_ocid(args.compartment_id) and not args.recursive:
        log.warning("Root is the tenancy but --recursive is off: only the "
                    "root compartment will be scanned. Add --recursive "
                    "(or --tenancy) to include every sub-compartment.")

    clients = get_clients(auth_mode, args.profile, args.region)

    if args.list_data_sources:
        for d in list_data_sources(clients["agent_mgmt"], args.list_data_sources):
            print(f"{d['state']:<10} {d['name']}\n           {d['id']}")
        return 0

    if args.command == "all":
        return run_all(clients, args)

    if args.command == "snapshot":
        diff = run_snapshot(
            compartment_id=args.compartment_id,
            bucket=args.bucket,
            namespace=args.namespace,
            region=args.region,
            notification_topic_id=args.notification_topic_id,
            recursive=args.recursive,
            clients=clients,
        )
        print(json.dumps(diff, indent=2))
        return 0

    if args.command == "network":
        report = run_network(
            compartment_id=args.compartment_id,
            region=args.region,
            recursive=args.recursive,
            clients=clients,
            out_json=args.network_json,
            all_regions=args.all_regions,
            tenancy_id=args.tenancy_id,
            profile=args.profile,
            auth_mode=auth_mode,
        )
        return 0

    if args.command == "instances":
        run_instances(
            compartment_id=args.compartment_id,
            region=args.region,
            recursive=args.recursive,
            clients=clients,
            all_regions=args.all_regions,
            tenancy_id=args.tenancy_id,
            include_terminated=args.include_terminated,
            show_empty=args.show_empty,
            with_ips=args.with_ips,
            out_csv=args.instances_csv,
            profile=args.profile,
            auth_mode=auth_mode,
        )
        return 0

    if args.command == "verify":
        return verify_pipeline(clients, args)

    if args.command == "bucket-audit":
        audit_bucket(clients["object_storage"], args.namespace, args.bucket,
                     prune=args.prune, keep=args.keep)
        return 0

    if args.command == "resources":
        print_and_save_resources(list_all_resources(clients["search"]), args.out)
        return 0

    return chat_loop(clients, args)


# ---------------------------------------------------------------------------
# OCI Functions handler
# ---------------------------------------------------------------------------

def function_handler(ctx=None, data=None):
    """Entry point for OCI Functions.

    Functions authenticate with RESOURCE principals (not instance
    principals), which is what the `resource.type = 'fnfunc'` rule in a
    dynamic group matches. Deployed under a dynamic group holding
    `read all-resources in tenancy`, this sees the whole tenancy -- every
    compartment, VCN and instance -- without needing any user policy.

    Config values are read from the Function's configuration (set with
    `fn config function <app> <fn> KEY VALUE`), falling back to the
    module-level defaults.

    Returns a JSON summary: compartment/VCN/subnet/instance counts, the
    CIDR overlap findings, and the diff against the stored baseline.
    """
    cfg = {}
    try:
        cfg = dict(ctx.Config()) if ctx is not None else {}
    except Exception:  # noqa: BLE001 - ctx shape varies by fdk version
        cfg = {}

    tenancy_id = cfg.get("TENANCY_ID", TENANCY_ID)
    compartment_id = cfg.get("COMPARTMENT_ID", tenancy_id)
    bucket = cfg.get("BUCKET", BUCKET)
    namespace = cfg.get("NAMESPACE", NAMESPACE)
    region = cfg.get("OCI_REGION", REGION)
    topic_id = cfg.get("NOTIFICATION_TOPIC_ID") or None
    skip_snapshot = str(cfg.get("SKIP_SNAPSHOT", "false")).lower() == "true"

    _reset_skips()
    clients = get_clients("resource_principal", region=region)

    # One inventory pass, reused by every report below.
    snapshot = build_inventory(clients, compartment_id, recursive=True)
    for res in snapshot["resources"].values():
        res.setdefault("region", region)

    net_report = analyze_network(snapshot["resources"], snapshot.get("compartments"))

    diff = None
    summary_md = None
    if not skip_snapshot:
        try:
            old = load_previous_snapshot(clients["object_storage"], namespace, bucket)
            diff = diff_snapshots(old, snapshot)
            save_snapshot(clients["object_storage"], namespace, bucket, snapshot)

            # Prose summary for the knowledge base to ingest. The raw
            # snapshot can't answer counting or overlap questions; this can.
            summary_md = build_summary_markdown(snapshot, net_report, diff)
            save_summary(clients["object_storage"], namespace, bucket,
                         summary_md, snapshot["collected_at"])

            ds_id = cfg.get("DATA_SOURCE_ID", DATA_SOURCE_ID)
            if ds_id:
                trigger_ingestion(clients["agent_mgmt"], ds_id,
                                  compartment_id, wait=False)

            if diff["has_changes"] and topic_id:
                notify(clients["ons"], topic_id, diff)
        except oci.exceptions.ServiceError as e:
            log.error("Snapshot stage failed: %s %s", e.status, e.code)

    instances = [
        {
            "name": r.get("display_name"),
            "state": r.get("lifecycle_state"),
            "shape": r.get("shape"),
            "compartment": snapshot.get("compartments", {})
                                   .get(r.get("compartment_id"), {}).get("name"),
            "region": r.get("region"),
            "id": rid,
        }
        for rid, r in snapshot["resources"].items()
        if r.get("resource_type") == "compute_instance"
        and r.get("lifecycle_state") != "TERMINATED"
    ]

    result = {
        "collected_at": snapshot["collected_at"],
        "counts": net_report["counts"],
        "overlap_counts": net_report["overlap_counts"],
        "overlaps": net_report["overlaps"],
        "vcns": [
            {"name": v.get("display_name"), "cidrs": v.get("cidr_blocks"),
             "compartment": snapshot.get("compartments", {})
                                    .get(v.get("compartment_id"), {}).get("name")}
            for v in net_report["vcns"].values()
        ],
        "instances": instances,
        "diff": diff,
        "summary_written": bool(summary_md),
        "summary_object": LATEST_SUMMARY_NAME if summary_md else None,
        "skipped_calls": _SKIPPED["auth"] + _SKIPPED["notfound"],
    }
    return json.dumps(result, indent=2)


# fdk wiring. Kept in a try/except so the module still imports as a plain
# CLI script on a machine without the Functions SDK installed.
try:  # pragma: no cover
    import io
    from fdk import response as _fdk_response

    def handler(ctx, data: io.BytesIO = None):
        body = function_handler(ctx, data)
        return _fdk_response.Response(
            ctx, response_data=body,
            headers={"Content-Type": "application/json"},
        )
except ImportError:  # pragma: no cover
    pass


if __name__ == "__main__":
    sys.exit(main())
```
