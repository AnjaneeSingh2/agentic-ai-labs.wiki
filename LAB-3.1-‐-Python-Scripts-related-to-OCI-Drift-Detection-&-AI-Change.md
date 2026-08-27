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
