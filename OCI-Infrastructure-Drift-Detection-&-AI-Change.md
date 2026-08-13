# Overview

This project provides an automated OCI infrastructure monitoring and change intelligence solution. It continuously captures infrastructure snapshots, detects configuration changes, generates human-readable summaries using OCI Generative AI, and stores both raw and summarized outputs in OCI Object Storage.

The solution can run natively on Oracle Cloud Infrastructure (OCI) or independently from any Linux machine with access to OCI APIs.

## Let's run snapshot.py python script to fetch data from object storage

```
export COMPARTMENT_ID=$(oci iam compartment list --query "data[0].id" --raw-output)
export NAMESPACE=$(oci os ns get --raw-output)
export BUCKET_NAME="agent-change-log"
```
<img width="1915" height="502" alt="image" src="https://github.com/user-attachments/assets/18465cc4-3b47-4edb-b670-6ebf12467572" />

Create a directory where we'll keep our snapshot.py file which will directly read data from object storage and give me output.

Why does the agent need a bucket? Our agent performs change detection by comparing:

Current OCI state (instances, volumes, configurations)
Previous OCI state (last snapshot)

```
mkdir -p ~/oci-agent && cd ~/oci-agent
```
```
oci os bucket create --compartment-id $COMPARTMENT_ID --name $BUCKET_NAME
```
<img width="1551" height="709" alt="image" src="https://github.com/user-attachments/assets/8597cc31-b97a-4d93-a1a5-4fd3095ee89f" />

After creating our python script snapshot.py, lets run the below mentioned command to validate it.

```
python3 snapshot.py \
--compartment-id ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq \
--bucket oci-change-tracker \
--namespace idsna7fjvtua \
--recursive
```
<img width="1039" height="463" alt="image" src="https://github.com/user-attachments/assets/719f83ea-6989-4b33-8d65-d9d8e1ed214b" />
<img width="1158" height="607" alt="image" src="https://github.com/user-attachments/assets/8d621b40-1cc8-4e3f-8cd6-57cfc6391b8f" />

## Now, let's create OCI Function which will act as schedular for our object-storage bucket.

Follow the below mentioned steps to create function.

<img width="1908" height="904" alt="image" src="https://github.com/user-attachments/assets/0b520677-d40d-493b-8a9d-46d68a1fbd51" />
<img width="1540" height="768" alt="image" src="https://github.com/user-attachments/assets/039ba66b-7a95-48d2-b608-a502095371ed" />
<img width="1513" height="781" alt="image" src="https://github.com/user-attachments/assets/6a2ef20e-5062-4234-a8c7-285364001f22" />
<img width="1495" height="633" alt="image" src="https://github.com/user-attachments/assets/db4f6099-3d09-4f6c-a1f1-4f0bb178c31e" />
<img width="1309" height="487" alt="image" src="https://github.com/user-attachments/assets/b7d6336f-3e34-41e1-a795-08b55de29440" />
<img width="1180" height="501" alt="image" src="https://github.com/user-attachments/assets/40d189f6-4b2e-4070-9795-23dc1e4d8267" />
<img width="859" height="468" alt="image" src="https://github.com/user-attachments/assets/e28c2e37-23ce-4ae8-8f25-bd6c96cbed5d" />

As we can see our function is created now we have to schedule it to run in every 15 min

<img width="1431" height="858" alt="image" src="https://github.com/user-attachments/assets/67381708-ff7a-44ab-845c-a9c9dfa97aaa" />
<img width="1495" height="963" alt="image" src="https://github.com/user-attachments/assets/fe12dc46-27d6-4aab-b8b6-cbca00391c81" />

Found it — the issue is that any cron expression that fires more than once per hour gets rejected, even */30 or 0,30 (both mean "twice per hour"). The system requires the cron to resolve to exactly one firing per hour — a single minute value, not a list or step value.

So to hit a 15-minute cadence, you need four separate schedules, each firing once per hour at a different fixed minute:

<img width="1042" height="343" alt="image" src="https://github.com/user-attachments/assets/b23a4fe6-01cd-4682-a15d-7797b77094ce" />
<img width="1606" height="816" alt="image" src="https://github.com/user-attachments/assets/b74bb34b-b922-4f86-a091-e13e387571cb" />

Create chat bot using generative AI, to answer our questions

Lets create knowledge base and agent and connect via endpoint.

<img width="1317" height="720" alt="image" src="https://github.com/user-attachments/assets/9c9290f7-ec4d-4283-804f-eb94547a6d20" />
<img width="1476" height="831" alt="image" src="https://github.com/user-attachments/assets/a2e07bec-2565-451c-9bb5-3f20f96d6994" />
<img width="1882" height="826" alt="image" src="https://github.com/user-attachments/assets/a9dfcb18-d625-441c-8e17-4906d2c7a6db" />
<img width="1911" height="535" alt="image" src="https://github.com/user-attachments/assets/67abe593-71c9-4e25-b26c-f05bcb0f8630" />

Let's create agent

<img width="1309" height="783" alt="image" src="https://github.com/user-attachments/assets/2286566f-6573-493c-8b36-f5325c81137f" />
<img width="1018" height="118" alt="image" src="https://github.com/user-attachments/assets/fd83575b-5162-4a91-ab37-991d46f0af61" />

What "routing" costs on top of that

The routing LLM choice you asked about earlier also carries its own separate cost, since it's a model call:

Default (Llama 3.3 70B): billed as on-demand inferencing under "Oracle Cloud Infrastructure Generative AI - Large Meta," at a rate per 10,000 transactions, where a transaction = 1 character of prompt + response.
Generative AI model: same on-demand, per-character billing, but the rate depends on which model you pick (Cohere, other Meta models, Grok, Gemini, GPT-oss, etc. — each has its own per-token/per-character rate).
Generative AI endpoint: if it's a dedicated AI cluster, you're charged by the unit-hour rather than by transaction, with a minimum commitment of 1 unit-hour per cluster for hosting

<img width="1462" height="747" alt="image" src="https://github.com/user-attachments/assets/f05ddbf8-c74f-4d33-b4ed-666bc09580a7" />
<img width="1491" height="841" alt="image" src="https://github.com/user-attachments/assets/9f959d33-9a07-4b37-be45-5a91e9a4e1dc" />
<img width="1684" height="477" alt="image" src="https://github.com/user-attachments/assets/da37d9fb-1494-445d-b9b6-ee95269d4c63" />
<img width="1615" height="640" alt="image" src="https://github.com/user-attachments/assets/016e6974-d195-4553-9c4e-daae6e9f5c67" />
<img width="1494" height="652" alt="image" src="https://github.com/user-attachments/assets/28854a35-17df-4493-87b7-63bec3ef9a4c" />
<img width="1494" height="652" alt="image" src="https://github.com/user-attachments/assets/087425cc-208a-473c-bb64-48ce158787a2" />
<img width="1890" height="907" alt="image" src="https://github.com/user-attachments/assets/6d9a6f43-b21e-4294-bd0a-93051714e99f" />
<img width="1918" height="688" alt="image" src="https://github.com/user-attachments/assets/b7b5a175-4bbe-43cc-89a4-a03d836160c2" />

Finally bot answers my questions...

<img width="982" height="208" alt="image" src="https://github.com/user-attachments/assets/13c9c22c-1c86-466f-a31d-ff08cd57ee34" />
<img width="1114" height="196" alt="image" src="https://github.com/user-attachments/assets/15a714fa-ac9f-41f3-8841-e87c189fcbab" />

## Let's go console less and run our python file independently to get output from our linux machine.


1. Create directory

```
mkdir -p ~/.oci && chmod 700 ~/.oci
```

2. Generate a new key pair

```
openssl genrsa -out oci_api_key.pem 2048
chmod 600 oci_api_key.pem
openssl rsa -pubout -in oci_api_key.pem -out oci_api_key_public.pem
```
3. Compute the fingerprint

```
openssl rsa -pubout -outform DER -in ~/.oci/oci_api_key.pem 2>/dev/null | openssl md5 -c
```
4. Register the public key in Console

```
cat ~/.oci/oci_api_key_public.pem
```
<img width="1510" height="672" alt="image" src="https://github.com/user-attachments/assets/6b799128-ef12-4c27-8841-f82ce0be29bc" />

5. Write the config file

```
cat > ~/.oci/config << 'EOF'
[DEFAULT]
user=ocid1.user.oc1..aaaaaaaazzq35j3nxcncpmcl4upyj5etuzqor7qso2yemuptdgraf3qjpo6q
fingerprint=72:83:c4:41:03:fa:e9:b1:a2:f0:6c:0b:5d:c8:6f:dc
tenancy=ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq
region=us-ashburn-1key_file=/root/.oci/oci_api_key.pem
EOF
```

```
chmod 600 ~/.oci/config
```
```
cat ~/.oci/config
```
6. Test authentication

```
python3 -c "
import oci
config = oci.config.from_file()
identity = oci.identity.IdentityClient(config)
user = identity.get_user(config['user']).data
print('Auth works. Logged in as:', user.name)
"
```
<img width="331" height="91" alt="image" src="https://github.com/user-attachments/assets/a2ec878d-4da8-4aa4-845a-8d9f1991a23a" />

7. Set up the script

```
"""
ask_oci_agent.py

Talk to an OCI Generative AI Agent (backed by your Knowledge Base) from the
command line. Handles session creation, multi-turn context, and streaming
off/on.

Prerequisites
-------------
1. pip install oci
2. A working OCI CLI config file at ~/.oci/config (or set OCI_CONFIG_PROFILE
   below), OR run on an OCI compute instance with Instance Principal auth
   enabled (see USE_INSTANCE_PRINCIPAL below).
3. The IAM policy allowing your user/group (or the instance principal) to
   use the agent endpoint, e.g.:
     allow group AgentUsers to use generative-ai-agent-family in compartment <name>
4. Your Agent Endpoint OCID (NOT the agent OCID, NOT the knowledge base OCID).
   Find it in OCI Console -> Analytics & AI -> Generative AI Agents ->
   Agents -> <your agent> -> Agent Endpoints -> <endpoint> -> OCID.

Usage
-----
    python ask_oci_agent.py

Then just type questions about your tenancy data. Type 'exit' or Ctrl+C to quit.

Special command: type 'resources' at the prompt to pull a live inventory of
every resource in your tenancy directly from OCI's Resource Search API
(bypasses the agent/knowledge base entirely - this always reflects what's
actually in your tenancy right now) and save it to resources.csv.
"""

import csv
import sys
import oci

# ---------------------------------------------------------------------------
# CONFIGURATION - edit these values for your tenancy
# ---------------------------------------------------------------------------

# The Agent Endpoint OCID (from Console: Generative AI Agents -> Agent Endpoints)
AGENT_ENDPOINT_ID = "ocid1.genaiagentendpoint.oc1.iad.amaaaaaah2vcsdqay2sgd4xeyndfc2b7p2fhz2f56gwladzeorqnb7rglamq"

# OCI config file profile to use (usually "DEFAULT" unless you set up multiple)
OCI_CONFIG_PROFILE = "DEFAULT"

# Set to True if running this from an OCI compute instance and want to use
# Instance Principal auth instead of a local config file/API key.
USE_INSTANCE_PRINCIPAL = False

# Set to True to stream the response token-by-token instead of waiting for
# the full answer.
SHOULD_STREAM = False

# Your tenancy OCID (Console -> Profile icon -> Tenancy: <name> -> copy OCID).
# Only needed for the 'resources' command below.
TENANCY_ID = "ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq"


# ---------------------------------------------------------------------------
# Client setup
# ---------------------------------------------------------------------------

def get_client():
    if USE_INSTANCE_PRINCIPAL:
        signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
        return oci.generative_ai_agent_runtime.GenerativeAiAgentRuntimeClient(
            config={}, signer=signer
        )
    else:
        config = oci.config.from_file(profile_name=OCI_CONFIG_PROFILE)
        return oci.generative_ai_agent_runtime.GenerativeAiAgentRuntimeClient(config)


def create_session(client, agent_endpoint_id):
    """Create a chat session so the agent keeps context across turns."""
    response = client.create_session(
        create_session_details=oci.generative_ai_agent_runtime.models.CreateSessionDetails(
            display_name="tenancy-qa-session",
            description="Session for asking questions about tenancy data",
        ),
        agent_endpoint_id=agent_endpoint_id,
    )
    return response.data.id


def ask(client, agent_endpoint_id, session_id, message):
    """Send one message to the agent and return the text answer."""
    chat_details = oci.generative_ai_agent_runtime.models.ChatDetails(
        user_message=message,
        session_id=session_id,
        should_stream=SHOULD_STREAM,
    )
    response = client.chat(
        agent_endpoint_id=agent_endpoint_id,
        chat_details=chat_details,
    )
    result = response.data

    # Pull out the plain-text answer
    answer_text = getattr(result, "message", None)
    if answer_text is not None and hasattr(answer_text, "content"):
        answer_text = getattr(answer_text.content, "text", None)
    if not answer_text:
        answer_text = str(result)

    # Optional: show citations / source documents used from the knowledge base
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


# ---------------------------------------------------------------------------
# Direct tenancy resource inventory (bypasses the agent/knowledge base)
# ---------------------------------------------------------------------------

def get_search_client():
    if USE_INSTANCE_PRINCIPAL:
        signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
        return oci.resource_search.ResourceSearchClient(config={}, signer=signer)
    else:
        config = oci.config.from_file(profile_name=OCI_CONFIG_PROFILE)
        return oci.resource_search.ResourceSearchClient(config)


def list_all_resources():
    """
    Query every resource across every compartment in the tenancy using the
    OCI Resource Search service. Requires a policy such as:
        allow group <YourGroup> to inspect all-resources in tenancy
    (use 'read' or 'use' instead of 'inspect' for more detail per resource type).
    """
    search_client = get_search_client()
    search_details = oci.resource_search.models.StructuredSearchDetails(
        query="query all resources",
        type="Structured",
    )

    resources = []
    response = search_client.search_resources(search_details)
    resources.extend(response.data.items)
    # Paginate through remaining pages
    while response.has_next_page:
        response = search_client.search_resources(
            search_details, page=response.next_page
        )
        resources.extend(response.data.items)

    return resources


def print_and_save_resources(resources, path="resources.csv"):
    print(f"\nFound {len(resources)} resources.\n")
    fields = ["display_name", "resource_type", "compartment_id",
              "lifecycle_state", "region", "identifier", "time_created"]

    with open(path, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(fields)
        for r in resources:
            row = [getattr(r, field, "") for field in fields]
            writer.writerow(row)
            print(f"  {row[1]:<28} {row[0]:<35} {row[3]:<12} {row[4]}")

    print(f"\nFull details saved to {path}\n")


# ---------------------------------------------------------------------------
# Main loop
# ---------------------------------------------------------------------------

def main():
    if "REPLACE_WITH_YOUR_ENDPOINT_OCID" in AGENT_ENDPOINT_ID:
        print("Set AGENT_ENDPOINT_ID at the top of this file to your agent's "
              "Agent Endpoint OCID before running.")
        sys.exit(1)

    client = get_client()
    session_id = create_session(client, AGENT_ENDPOINT_ID)
    print(f"Session started ({session_id}). Ask questions about your tenancy "
          f"data. Type 'exit' to quit.\n")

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

        if question.lower() in ("resources", "list resources"):
            if "REPLACE_WITH_YOUR_TENANCY_OCID" in TENANCY_ID:
                print("Set TENANCY_ID at the top of this file first "
                      "(Console -> Profile icon -> Tenancy -> copy OCID).\n")
                continue
            try:
                resources = list_all_resources()
                print_and_save_resources(resources)
            except oci.exceptions.ServiceError as e:
                print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        try:
            answer, citations = ask(client, AGENT_ENDPOINT_ID, session_id, question)
        except oci.exceptions.ServiceError as e:
            print(f"OCI service error: {e.status} {e.code} - {e.message}")
            continue

        print(f"\nAgent: {answer}\n")
        if citations:
            print("Sources:")
            for c in citations:
                print(f"  - {c}")
            print()


if __name__ == "__main__":
    main()
```
8. Install SDK and run

```
pip3 install oci
```
<img width="1884" height="861" alt="image" src="https://github.com/user-attachments/assets/1eba84f0-c9c8-43de-9299-208b0ff132f5" />

```
python3 ask_oci_agent.py
```

As we can see I'm able to run this python file on my vm

<img width="914" height="311" alt="image" src="https://github.com/user-attachments/assets/d55832d6-880b-49eb-a1ef-6ca3805ce334" />
<img width="904" height="125" alt="image" src="https://github.com/user-attachments/assets/85fda053-13c8-4a98-81c0-8082231a0552" />

