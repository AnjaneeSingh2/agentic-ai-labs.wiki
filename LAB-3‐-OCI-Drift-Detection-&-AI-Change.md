## Phase 1 - Let's create or object storage bucket and try to extract tenancy data using python file.

Step 1- Export the path for our tenancy, bucket and region.

```
export COMPARTMENT_ID="ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq"
```
```
export BUCKET_NAME="oci-change-tracker"
```
```
export OCI_REGION="us-ashburn-1"                       # your region
```
<img width="545" height="45" alt="image" src="https://github.com/user-attachments/assets/ada1399e-fbc9-41b2-9af2-24e570720017" />

Step 2- Create our object storage bucket 

```
 oci os bucket create --compartment-id $COMPARTMENT_ID --name $BUCKET_NAME
```
<img width="512" height="340" alt="image" src="https://github.com/user-attachments/assets/8e32e91c-f100-4f6a-8d67-7e7e20cc151c" />

* Validate our python file (Snapshot.py) file is able to fetch data ?

Step 3- Let's give read,write,execute privilege to our python file (Snapshot.py) 

```
chmod +x snapshot.py
```
Step 4- Let's validate the python file 

```
python3 snapshot.py \
--compartment-id ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq \
--bucket oci-change-tracker \
--namespace idsna7fjvtua \
--recursive
```
<img width="452" height="308" alt="image" src="https://github.com/user-attachments/assets/061643b3-3ebc-48ae-b432-6dbf91b0f476" />
<img width="1158" height="607" alt="image" src="https://github.com/user-attachments/assets/290d545b-63b0-4c27-a763-d4ce270cf435" />

## Phase 2- Create a function and make it act as scheduler which shall run every 15 min and read data from our python file (Snapshot.py)

Step 1- Navigate to Developer Services and then select function

<img width="943" height="394" alt="image" src="https://github.com/user-attachments/assets/5f8c19de-80ec-44c4-bab7-743cdbd46201" />

Step 2- Click on create application and select our root compartment

<img width="950" height="341" alt="image" src="https://github.com/user-attachments/assets/de36004f-db49-4a3c-8de1-4e0de4a44d8d" />
<img width="959" height="446" alt="image" src="https://github.com/user-attachments/assets/d4cf1008-308a-423c-a977-e963ab7b6f3c" />


Step 3- To create function follow the cloud set up guidelines.

<img width="794" height="398" alt="image" src="https://github.com/user-attachments/assets/38ceb9d3-ba66-45cb-a1c3-b3bf544e0a6d" />
<img width="767" height="398" alt="image" src="https://github.com/user-attachments/assets/1e0af279-aadc-4c5d-a90b-af8606f72679" />

In cloud shell

<img width="626" height="213" alt="image" src="https://github.com/user-attachments/assets/29afaba4-9546-41f0-9827-93d2c1d1a6ec" />

Step 4- Create, deploy, and invoke your function

<img width="334" height="72" alt="image" src="https://github.com/user-attachments/assets/c5a8312a-1c56-4e89-a5a3-e1d4e3e1b36e" />

Our function has been deployed

<img width="482" height="378" alt="image" src="https://github.com/user-attachments/assets/b2d42751-1fca-4432-bbaf-819ee285879e" />
<img width="521" height="340" alt="image" src="https://github.com/user-attachments/assets/4c8ea51d-a105-41d0-873d-290713e2206f" />

Our function has been invoked

<img width="493" height="40" alt="image" src="https://github.com/user-attachments/assets/54bc271c-0053-42b2-8d3b-8ecc060cd8cc" />

Step 5- Let's schedule our job to run every 15 minutes

<img width="951" height="479" alt="image" src="https://github.com/user-attachments/assets/5a98eedc-2aa3-4cc3-82b8-282db3aaa318" />
<img width="1495" height="963" alt="image" src="https://github.com/user-attachments/assets/211839a4-4109-4789-a455-52d971d74113" />

 >! The issue is that any cron expression that fires more than once per hour gets rejected, even */30 or 0,30 (both mean "twice per hour"). The system  requires the cron to resolve to exactly one firing per hour — a single minute value, not a list or step value.

> ! So to hit a 15-minute cadence, you need four separate schedules, each firing once per hour at a different fixed minute:

<img width="1042" height="343" alt="image" src="https://github.com/user-attachments/assets/4166c23c-725b-4a9e-92cf-f84336de1808" />

To make the schedular run we have to add below mentioned dynamic group rules

```
ALL {
  resource.type='resourceschedule',
  resource.compartment.id='ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq'
}
```
<img width="954" height="466" alt="image" src="https://github.com/user-attachments/assets/0ae6f6d0-8189-41fd-ad9e-dbe333af8439" />

Add policy

<img width="792" height="317" alt="image" src="https://github.com/user-attachments/assets/8e658298-bbe3-4115-84b2-9496157524f9" />

We can see schedular is running successfully

<img width="797" height="357" alt="image" src="https://github.com/user-attachments/assets/c3b37ee7-c241-429c-af89-d1888342a06c" />

## PHASE 3- Create a CHAT BOT using GenAI

Step 1- Create Knowledge Base

<img width="550" height="318" alt="image" src="https://github.com/user-attachments/assets/92d76971-dbbe-4a54-8794-c051edbfbc6a" />

Create it's data source

<img width="762" height="442" alt="image" src="https://github.com/user-attachments/assets/ed4e5376-e67b-4959-a6af-261afe50294d" />
<img width="959" height="390" alt="image" src="https://github.com/user-attachments/assets/c878ef94-fa21-4d91-9a36-8c3e05193b1c" />
<img width="953" height="195" alt="image" src="https://github.com/user-attachments/assets/a2ab2525-5d3b-4c70-a594-4ad87dd77bf2" />

Our Knowledge base has been created

<img width="958" height="247" alt="image" src="https://github.com/user-attachments/assets/076d38c1-c193-41e2-b8f9-7cf83c6effba" />

Step 2 - Create an agent

<img width="732" height="443" alt="image" src="https://github.com/user-attachments/assets/e136d3f1-e8c4-48a8-9b48-bb26d8ef7c62" />
<img width="652" height="439" alt="image" src="https://github.com/user-attachments/assets/e9577850-0da8-4c52-82b5-ea7bdc0b86d1" />

In OCI Generative AI Agents, the Routing LLM decides which tool, knowledge base, or action should handle a user's query. The options in your screenshot determine what model is used for that routing decision.

1. **Default (Llama 3.3 70B)**

* Oracle-managed routing model.
* No additional endpoint management required.
* Good balance of accuracy, performance, and cost.
* Automatically determines whether to:
  * Answer directly
  * Search the knowledge base
  * Invoke tools/actions
  * Route to other agents

Use when: You're building a standard knowledge-based assistant like your OCI Change Tracker Agent.

2. **Generative AI Model**

* Uses a model available within OCI Generative AI service.
* You explicitly choose a model instead of the Oracle default.
* Gives more control over routing behavior.

Use when: Your organization has standardized on a specific OCI-hosted foundation model.

3. **Generative AI Endpoint**

* Uses a dedicated model endpoint that you deploy and manage.
* Can point to:
   * Fine-tuned models
   * Custom-hosted models
   * Specialized routing models

Use when:

* You need custom routing logic.
* You have a fine-tuned model.
* Enterprise governance requires use of specific approved endpoints.

Add a tool

<img width="758" height="349" alt="image" src="https://github.com/user-attachments/assets/abe76cd4-0c50-4196-afe5-3e4366e7ff28" />
<img width="746" height="323" alt="image" src="https://github.com/user-attachments/assets/2ad5a9d6-c1d6-4cb0-81f6-78a11e305de9" />
<img width="736" height="280" alt="image" src="https://github.com/user-attachments/assets/74f48463-0b22-4531-bef2-1d6ed6e407ad" />
<img width="879" height="251" alt="image" src="https://github.com/user-attachments/assets/7896efc3-51c7-4900-a082-f97ef2b97ad0" />

Setup agent endpoint

<img width="959" height="448" alt="image" src="https://github.com/user-attachments/assets/3a8cf00d-718f-4845-bf3f-e0031d28898f" />
<img width="941" height="299" alt="image" src="https://github.com/user-attachments/assets/1a124334-6984-44ef-ace8-aa52c6184467" />
<img width="946" height="414" alt="image" src="https://github.com/user-attachments/assets/107d76e0-2dd7-4f6b-ab54-b49aeff1f613" />
<img width="958" height="484" alt="image" src="https://github.com/user-attachments/assets/72b4eb89-4afc-41b0-b728-e4e23e4daa50" />

Our agent has been created

<img width="956" height="245" alt="image" src="https://github.com/user-attachments/assets/2ea1cbce-49de-4248-b2f2-afe406eaca34" />

in Func configure

```
fn config function Oracle_Application oracle-func DATA_SOURCE_ID ocid1.genaiagentdatasource.oc1.iad.amaaaaaah2vcsdqav4spacykmfysyywvxw6mvcrxj4p533gan3msog36ijsa
```
```
fn config function Oracle_Application oracle-func AGENT_COMPARTMENT_ID ocid1.compartment.oc1..aaaaaaaamcz6yw4hx3ld5tg26amea6gr2lacarkp2jqresgoke6kw5b6ex5q
```
Step 3- Let's connect our chat with our agent and endpoint

<img width="696" height="483" alt="image" src="https://github.com/user-attachments/assets/efded7b8-e968-49af-9108-770c07536445" />
<img width="956" height="481" alt="image" src="https://github.com/user-attachments/assets/597a8043-179d-49a5-a6cc-4d8f00904b95" />
<img width="953" height="411" alt="image" src="https://github.com/user-attachments/assets/075b6587-40bb-4d81-952c-2819a718781e" />


PHASE 4- Run the Python Script Directly on Linux and Generate Output Independently.

Step 1- Create directory

```
mkdir -p ~/.oci && chmod 700 ~/.oci
```
```
cd ~/.oci
```
Step 2- Generate a new key pair

```
openssl genrsa -out oci_api_key.pem 2048
```
```
chmod 600 oci_api_key.pem
```
```
openssl rsa -pubout -in oci_api_key.pem -out oci_api_key_public.pem
```
<img width="620" height="116" alt="image" src="https://github.com/user-attachments/assets/0faff859-08e4-4c22-927d-496c9d931def" />

Step 3- Compute the fingerprint

```
openssl rsa -pubout -outform DER -in ~/.oci/oci_api_key.pem 2>/dev/null | openssl md5 -c
```
<img width="719" height="163" alt="image" src="https://github.com/user-attachments/assets/899a547b-a405-41fc-a91e-b3f8d33149ed" />

Step 4- Register the public key in Console

```
cat ~/.oci/oci_api_key_public.pem
```

<img width="439" height="138" alt="image" src="https://github.com/user-attachments/assets/1644b398-42f8-41e1-9815-22f9fbbd5c49" />
<img width="725" height="301" alt="image" src="https://github.com/user-attachments/assets/fd90b36b-104e-4ba4-b1d0-18fc6524a0b9" />

Step 5- Write the config file

```
cat > ~/.oci/config << 'EOF'
[DEFAULT]
user=ocid1.user.oc1..aaaaaaaazzq35j3nxcncpmcl4upyj5etuzqor7qso2yemuptdgraf3qjpo6q
fingerprint=74:53:95:ee:02:bd:ae:41:37:09:45:d3:bb:47:3f:27
tenancy=ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq
region=us-ashburn-1
key_file=/root/.oci/oci_api_key.pem
EOF
```
```
chmod 600 ~/.oci/config
```
```
cat ~/.oci/config
```
<img width="543" height="194" alt="image" src="https://github.com/user-attachments/assets/e8a7fc4c-0e62-4b7b-9795-982e3fd88b32" />

Step 6- Test authentication

```
python3 -c "
import oci
config = oci.config.from_file()
identity = oci.identity.IdentityClient(config)
user = identity.get_user(config['user']).data
print('Auth works. Logged in as:', user.name)
"
````
<img width="382" height="104" alt="image" src="https://github.com/user-attachments/assets/4fb6da0c-b06e-46bc-a1c5-a2be2a650f0a" />

Step 7- Install python package

```
dnf install -y python3-pip
```
<img width="950" height="451" alt="image" src="https://github.com/user-attachments/assets/d3907fb4-fa7e-469d-b9a8-ba8d0699af3a" />

Step 8- Run our independent python file to fetch data

```
export COMPARTMENT_ID="ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq"
```
```
export AGENT_ENDPOINT_ID=ocid1.genaiagentendpoint.oc1.iad.amaaaaaah2vcsdqa3x6hrkuj4lzla2piqeps4elhm36ryi7xxvcpr5ssfhxq
```
```
export agent=ocid1.genaiagent.oc1.iad.amaaaaaah2vcsdqacj4ggtb3avah7huglqi2uwpzij6goyfhs3h5mkykqirq
```

```
python3 ask_oci_agent.py
```

Our python file (ask_oci_agent.py) can independently fetch data

<img width="939" height="181" alt="image" src="https://github.com/user-attachments/assets/d69ea041-f43f-4365-b18e-ffbe42b9191c" />
<img width="419" height="50" alt="image" src="https://github.com/user-attachments/assets/29bed6bd-c8c3-4e61-bb35-16bd672a1b44" />
<img width="958" height="100" alt="image" src="https://github.com/user-attachments/assets/75438279-f5c8-4eed-992f-a8019ae11754" />
<img width="945" height="77" alt="image" src="https://github.com/user-attachments/assets/17b425f1-b71e-42ac-9e58-06adeb94e70f" />
<img width="944" height="130" alt="image" src="https://github.com/user-attachments/assets/166a2f98-463f-416f-92df-e9aa75b61174" />

## Phase 5- Save tokens from asking irrelevant questions

When managing **Oracle Cloud Infrastructure (OCI)** compute and storage through AI chatbots or LLM-driven tools (like OCI Generative AI, LangChain integrations, or custom CLI scripts), saving tokens is essential for operational precision, speed, and cost control.

* **Lower OCI Generative AI Costs**: When invoking OCI Generative AI models via OCI SDKs, REST APIs, or OCI Functions, charges are billed per transaction based on input and output token counts. Eliminating unnecessary chat buffer keeps your OCI service usage costs strictly tied to actual infrastructure tasks.
* **Higher Technical Precision for Complex Architectures**: OCI configurations require strict parameters (e.g., compartment OCIDs, VCN subnet IDs, IAM policy syntax, Block Volume IOPS settings). Irrelevant context increases prompt noise, which can lead to hallucinated CLI commands (oci compute instance launch), invalid policy syntax, or incorrect shape configurations (like misconfiguring OCI Flex shapes).
* **Faster Infrastructure Operations**: In automation workflows or real-time troubleshooting (e.g., diagnosing an unmounted Block Volume or adjusting an OCI Autoscaling group), long conversational contexts increase processing latency. Direct prompts yield faster responses, reducing execution delays in your deployment pipelines.

As I had given clear routing instruction to our agent it stopped answering irrelevant questions which can help us to safe token

```
You are a compute and storage assistant for this OCI compartment. Only answer questions about compute instances, block volumes, boot volumes, and volume attachments. If the knowledge base returns no relevant results for a question, or if the question is about any other topic (networking, VCNs, subnets, IAM, databases, load balancers, general OCI knowledge, or anything unrelated to compute/storage), do not use your own general knowledge or suggest CLI/API commands. Instead, respond only with: "This question is outside my supported scope, which is limited to compute instances and storage resources in your compartment." Do not attempt to be helpful beyond that boundary, even if you know the answer.
```
<img width="956" height="476" alt="image" src="https://github.com/user-attachments/assets/9f4e626d-c3fe-400c-8509-41215618a06b" />

Add customised instruction for Rag Tool as well.

<img width="764" height="448" alt="image" src="https://github.com/user-attachments/assets/ae94f287-de7c-4c49-b370-4b8ce37bf7bb" />

```
Only answer using content that directly and specifically addresses compute instances, block volumes, boot volumes, or volume attachments. If retrieved content is tangential, partial, or about a different resource type (networking, VCNs, subnets, IAM, databases, load balancers, pricing, or general OCI/cloud knowledge), do not use it. Do not supplement with general knowledge or standard practices. In that case, respond with exactly: '[your exact string]' — do not add caveats or explain what the references do or don't cover.
```
1. Let's verify from our chat bot if it works if we ask irrelevant questions ?

<img width="954" height="351" alt="image" src="https://github.com/user-attachments/assets/7811a376-5a1a-4ea8-b122-a4d0bdf9ff1a" />
<img width="949" height="460" alt="image" src="https://github.com/user-attachments/assets/3a28c7d2-c5ff-48e0-b3cd-6b0dd3cb47bc" />

We can see it's not answering

2. Let's try asking relevant questions

<img width="956" height="488" alt="image" src="https://github.com/user-attachments/assets/0cab0753-080c-4e89-af31-afc5a51508ca" />





