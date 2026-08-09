```
┌─────────────┐     ┌──────────────┐     ┌───────────────────┐
│ OCI APIs    │────▶│ snapshot.py  │────▶│ Object Storage     │
│ Compute     │     │ - fetch      │     │ latest.json (state)│
│ BlockVolume │     │ - diff       │     │ history/*.json     │
│ BootVolume  │     │ - notify     │     │ diffs/*.json        │
└─────────────┘     └──────┬───────┘     └───────────────────┘
                            │
                            ▼
                   ┌────────────────┐
                   │ OCI Notifications│ (optional, on change)
                   └────────────────┘
```
Let's set up the API Connectivity

<img width="431" height="218" alt="image" src="https://github.com/user-attachments/assets/1391dfd1-c14a-4ed2-b229-a5829f801986" />

<img width="668" height="334" alt="image" src="https://github.com/user-attachments/assets/56755cc7-67b3-4f14-b2b4-9d307050b743" />

Now, downloaded snapshot.py from claude and uploaded on cloud shell.

vi snapshot.py


```
#!/usr/bin/env python3
"""
snapshot.py
============
End-to-end OCI change-detection agent.

What it does, every run:
  1. Authenticates to OCI (instance principal or local config file).
  2. Fetches current state of:
       - Compute instances
       - Block volumes
       - Boot volumes
       - Volume attachments (which volume is on which instance)
     for a given compartment (optionally recursive into sub-compartments).
  3. Downloads the last known state ("latest.json") from an Object Storage
     bucket. If none exists, this run just becomes the baseline.
  4. Diffs old vs new state -> added / removed / modified resources.
  5. Uploads the new state back to Object Storage as:
       - latest.json                (always overwritten -> current truth)
       - history/<timestamp>.json   (immutable snapshot archive)
       - diffs/<timestamp>.json     (only written if something changed)
  6. Optionally publishes a summary to an OCI Notifications topic if
     changes were detected.

Usage:
  python3 snapshot.py \
      --compartment-id ocid1.compartment.oc1..xxxx \
      --bucket oci-change-tracker \
      --namespace mynamespace \
      [--region us-ashburn-1] \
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


# --------------------------------------------------------------------------
# Auth / client setup
# --------------------------------------------------------------------------

def get_clients(use_instance_principal: bool, profile: str, region: str | None):
    """Build all OCI SDK clients using one of two auth methods."""
    if use_instance_principal:
        log.info("Authenticating via Instance Principal")
        signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
        config = {}
        if region:
            config["region"] = region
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
    if not recursive:
        return [root_compartment_id]
    comps = [root_compartment_id]
    response = oci.pagination.list_call_get_all_results(
        identity_client.list_compartments,
        root_compartment_id,
        compartment_id_in_subtree=True,
        lifecycle_state="ACTIVE",
    )
    comps.extend(c.id for c in response.data)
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
    log.info("Enumerating compartments (recursive=%s)", recursive)
    compartment_ids = list_compartments(clients["identity"], root_compartment_id, recursive)
    log.info("Scanning %d compartment(s)", len(compartment_ids))

    tenancy_id = None
    # tenancy id needed for AD listing; derive from root compartment's identity call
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

LATEST_OBJECT_NAME = "latest.json"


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
    body = json.dumps(snapshot, indent=2).encode("utf-8")

    # Overwrite the "current truth" pointer.
    object_storage_client.put_object(namespace, bucket, LATEST_OBJECT_NAME, body)

    # Archive an immutable, timestamped copy.
    ts = snapshot["collected_at"].replace(":", "-")
    history_name = f"history/{ts}.json"
    object_storage_client.put_object(namespace, bucket, history_name, body)

    log.info("Saved snapshot to %s and %s", LATEST_OBJECT_NAME, history_name)
    return history_name


def save_diff(object_storage_client, namespace, bucket, diff: dict, timestamp: str):
    body = json.dumps(diff, indent=2).encode("utf-8")
    name = f"diffs/{timestamp.replace(':', '-')}.json"
    object_storage_client.put_object(namespace, bucket, name, body)
    log.info("Saved diff report to %s", name)
    return name


# --------------------------------------------------------------------------
# Diff logic
# --------------------------------------------------------------------------

def _checksum(resource: dict) -> str:
    return hashlib.sha256(json.dumps(resource, sort_keys=True).encode()).hexdigest()


def diff_snapshots(old_snapshot, new_snapshot):
    old_resources = old_snapshot["resources"] if old_snapshot else {}
    new_resources = new_snapshot["resources"]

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
        lines.append(f"[~] {r['resource_type']} {r['id']} changed fields: {list(r['changes'])}")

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
# Main
# --------------------------------------------------------------------------

def main():
    parser = argparse.ArgumentParser(description="OCI change-detection snapshot agent")
    parser.add_argument("--compartment-id", required=True)
    parser.add_argument("--bucket", required=True)
    parser.add_argument("--namespace", required=True, help="Object Storage namespace")
    parser.add_argument("--region", default=None)
    parser.add_argument("--instance-principal", action="store_true",
                         help="Use instance principal auth instead of a config file")
    parser.add_argument("--profile", default="DEFAULT", help="~/.oci/config profile name")
    parser.add_argument("--notification-topic-id", default=None,
                         help="OCID of an ONS topic to publish change alerts to")
    parser.add_argument("--recursive", action="store_true",
                         help="Also scan sub-compartments of --compartment-id")
    args = parser.parse_args()

    clients = get_clients(args.instance_principal, args.profile, args.region)

    new_snapshot = build_inventory(clients, args.compartment_id, args.recursive)
    old_snapshot = load_previous_snapshot(clients["object_storage"], args.namespace, args.bucket)
    diff = diff_snapshots(old_snapshot, new_snapshot)

    save_snapshot(clients["object_storage"], args.namespace, args.bucket, new_snapshot)

    if diff["has_changes"]:
        log.info("CHANGES DETECTED: +%d added, -%d removed, ~%d modified",
                  len(diff["added"]), len(diff["removed"]), len(diff["modified"]))
        save_diff(clients["object_storage"], args.namespace, args.bucket, diff, diff["generated_at"])
        if args.notification_topic_id:
            notify(clients["ons"], args.notification_topic_id, diff)
    else:
        log.info("No changes detected since last run.")

    print(json.dumps(diff, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Now, lets run the snapshot.py command to run and validate our script

<img width="525" height="278" alt="image" src="https://github.com/user-attachments/assets/fb1fcba0-daf2-41e5-96f8-0ec70b9199e6" />

```
python3 snapshot.py \
--compartment-id ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq \
--bucket oci-change-tracker \
--namespace idsna7fjvtua \
--recursive
```
I spinned up stork-instance and verified from cloud shell it's created

<img width="520" height="232" alt="image" src="https://github.com/user-attachments/assets/2f08a443-845d-48eb-82de-e0ba02f95795" />

Current OCPU and Memory of instance

<img width="761" height="397" alt="image" src="https://github.com/user-attachments/assets/b4362d50-c790-42f3-a50f-45cdecf096e3" />

We have now updated OCPU and Memory of instane

<img width="728" height="235" alt="image" src="https://github.com/user-attachments/assets/0e99428e-1b88-424d-b4ea-cce6358e5a61" />

Now, let's verify from cloudshell.

<img width="579" height="304" alt="image" src="https://github.com/user-attachments/assets/20aef3d7-268e-43b0-aec5-957456e6c5cc" />
<img width="584" height="308" alt="image" src="https://github.com/user-attachments/assets/2ada25d5-c169-46e3-911f-1e1d2edf9f85" />

Now let,s schedule it

Let's create function 

 1. Network — no VCN exists; a function needs a subnet. Console wizard, or CLI in a collapsed section.
 2. Create snapshot-app — the Functions application.
 3. Auth token — OCIR push needs one, not your password. I did not run this; it prints a secret shown only once, so generate it yourself.
 4. Configure fn CLI — your context exists but registry is empty. Docker login is idsna7fjvtua/www.anjanee@gmail.com (I checked you're not federated, so no domain prefix).
 5. fn -v deploy --app snapshot-app — and capture FUNC_OCID.
 6. fn config function ... — including RETENTION_DAYS=7, the history window.
 7. Dynamic group + policy — the function runs as a resource principal.
 8. fn invoke manually — before touching schedules.
 9. The four schedules — 0/15/30/45 * * * *, action START_RESOURCE.
 10. Policy per schedule — using the OCIDs from step 9.
 11. Verify the cadence via work requests and bucket timestamps.
 12. Mirror logs locally with fetch_logs.py.

 Plus troubleshooting and undo sections.

 Three things that will bite you

 Step 8 before step 9. Test fn invoke manually first. An IAM failure and a scheduling failure produce very different symptoms, and debugging both at once is miserable.

 Step 10 is the classic failure. Each schedule acts under its own principal, so that policy needs the schedule OCIDs and can't be written until step 9 finishes. Skip it and the schedules show ACTIVE, fire exactly on time, and every invocation is silently rejected
  — no error anywhere obvious.

  inspect compartments in tenancy is needed even for a non-recursive scan. Boot volumes are listed per availability domain, and the AD lookup requires it. Easy to omit as "recursive-only".

 One caveat on my policy statements: I scoped them to in tenancy to keep the guide working in your root compartment. That's broader than ideal — for production, create a dedicated compartment and scope to it.

 deploy.sh still automates steps 5, 6, 9 and prints step 10's statements, if you'd rather not do those by hand.

func.py — this is the actual entry point OCI Functions calls. When someone (or the scheduler) invokes your function, OCI runs handler(ctx, data) inside this file. It's the "front door." Your snapshot.py has no idea it's running inside OCI Functions — func.py is the adapter that receives the invocation, calls your snapshot.py logic, and returns a response in the format Functions expects.

requirements.txt — this tells the build process which Python packages to pip install into the container image. Docker builds a fresh, isolated environment — none of the packages installed in your Cloud Shell session carry over. If snapshot.py does something like import oci or import requests and that package isn't listed here, the function will deploy fine (build doesn't check your code) but crash at runtime with ModuleNotFoundError the moment it actually runs snapshot.py.

func.yaml — metadata: function name, runtime, entrypoint, memory/timeout config. Fn CLI generated this automatically; you usually don't need to touch it unless you want to change memory limits or timeout.

snapshot.py — your actual business logic, untouched. It's just sitting in the folder so it gets copied into the image and becomes importable by func.py.
