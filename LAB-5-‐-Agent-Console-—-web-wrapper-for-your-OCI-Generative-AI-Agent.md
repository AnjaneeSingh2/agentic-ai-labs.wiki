## Web wrapper for your OCI Generative AI Agent

This turns independent_query_oci_agent.py into a small web app instead of a CLI tool. Open a browser at http://<instance-ip>:5000, and you get the same chat you had on the terminal, with replies (and citations) printed in the page instead of stdout.

Files
* app.py — Flask backend. Same OCI SDK calls as your CLI script (create_session + chat), exposed as /api/chat.
* templates/index.html — the chat page (plain HTML/CSS/JS, no build step).
* requirements.txt — flask, oci, gunicorn.

1. Put this on your instance

```
vi app.py
```
<img width="678" height="532" alt="image" src="https://github.com/user-attachments/assets/4a50cc97-cc36-4c01-b11e-1bd2462faa0b" />

```
vi requirements.txt
```
<img width="586" height="61" alt="image" src="https://github.com/user-attachments/assets/ab51aa4e-c3d5-417a-b50f-9f66be72306a" />

2. Install dependencies

```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
<img width="545" height="26" alt="image" src="https://github.com/user-attachments/assets/ba6877f0-3a9f-4ffc-9aa6-3b7d681cd59a" />
<img width="797" height="393" alt="image" src="https://github.com/user-attachments/assets/8474de85-96f7-4a19-bcdd-0d9627ca3200" />
<img width="946" height="409" alt="image" src="https://github.com/user-attachments/assets/77eb78fa-9cd6-4abd-8760-96c04160a11b" />

3. Set the agent endpoint

```
export AGENT_ENDPOINT_ID="ocid1.genaiagentendpoint.oc1.eu-frankfurt-1.amaaaaaabjoaylqadtqievgf46kgqrcacvllcgj2ehnp7jeip5xwlzczu3yq"
```
<img width="951" height="44" alt="image" src="https://github.com/user-attachments/assets/6254ccf8-cdf7-49cb-9bf7-05f2939804f5" />

4. Open the port on the instance

Two firewalls need to allow the port (5000, or whatever you set PORT to):

a) OCI Security List / Network Security Group (in the OCI console, on the subnet/VNIC your instance uses): add an ingress rule for your port, TCP, source 0.0.0.0/0 (or your IP range) — same place you'd open 22 or 443.

b) The instance's own OS firewall, e.g. on Oracle Linux:

```
sudo firewall-cmd --permanent --add-port=5000/tcp
sudo firewall-cmd --reload
```

5. Run it

quick test :

```
python3 app.py
```
<img width="759" height="107" alt="image" src="https://github.com/user-attachments/assets/a6903133-c574-404a-9f89-475424bc15a7" />

```
index.html
```
<img width="745" height="541" alt="image" src="https://github.com/user-attachments/assets/35e294f3-480e-413a-815d-6670b5c2d9ed" />

For anything longer-lived than a terminal session, run it under gunicorn and keep it alive with nohup or a systemd unit:
```
nohup gunicorn --bind 0.0.0.0:5000 --workers 2 instance_host_app:app > gunicorn.log 2>&1 &
```
(-w 2 = 2 worker processes; since the OCI chat session is currently held in-process per worker, keep this small unless you extend app.py to share session state, e.g. in a file or Redis, across workers.)

6. Open it.

<img width="947" height="531" alt="image" src="https://github.com/user-attachments/assets/84bf0e42-f947-41ce-b007-770831eaeedd" />

As we can see it's not working let's check if an ingress rule allowing TCP port 5000 from source 0.0.0.0/0

<img width="959" height="454" alt="image" src="https://github.com/user-attachments/assets/6cb61031-96f8-4202-9d92-ffae3c5b701e" />

Check the instance's own OS firewall

<img width="576" height="77" alt="image" src="https://github.com/user-attachments/assets/d5ab6762-39f4-49d8-b52e-ec24da5518fc" />

all seems fine let's curl our server and see

```
curl -m 10 -v http://130.61.169.194:5000/api/health
```
check if any locking session present under app.py

```
pkill -f "app.py"
```
<img width="671" height="79" alt="image" src="https://github.com/user-attachments/assets/0be65d28-c88d-4695-8097-b19a391d1b57" />

let's kill it and rerun python3 app.py

Now go to your browser and open:

```
http://130.61.169.194:5000
```
We can see it opened

<img width="959" height="532" alt="image" src="https://github.com/user-attachments/assets/58487d80-1ae6-4dad-a67c-b62cc7af2612" />

We can see our web bot is answering.

<img width="959" height="532" alt="image" src="https://github.com/user-attachments/assets/e57d966f-b5a9-40f6-9154-12e882a130b1" />

Now, I currently have a Flask-based web application running on a VM. The application consists of an app.py backend and an HTML frontend. The Flask application acts as a wrapper around my AI Agent endpoint, and users can access the chatbot through the VM's public IP address.

Now that the Python wrapper has been successfully tested, I want to migrate it from the standalone VM to OCI Functions. Instead of hosting and managing the Flask application on a server, I would like the wrapper logic to run serverlessly as an OCI Function.

The OCI Function should be exposed through an HTTP endpoint and invoked via an OCI Public API Gateway. In this architecture, the API Gateway will act as the public-facing entry point and route incoming requests to the OCI Function, which will then interact with the Agent endpoint and return the response to the client.

```
User / Frontend
       │
       ▼
OCI API Gateway (Public Endpoint)
       │
       ▼
OCI Function (Python Wrapper)
       │
       ▼
OCI Generative AI Agent Endpoint
       │
       ▼
Response to User
```
Policies to add

Allow dynamic-group snapshot-scheduler-dg to use genai-agent-family in tenancy
Allow dynamic-group snapshot-schedular-dg to use virtual-network-family in tenancy
Allow service FaaS to use virtual-network-family in tenancy
Allow any-user to use functions-family in tenancy where request.principal.type='ApiGateway'

1. Create the Functions Application

<img width="955" height="460" alt="image" src="https://github.com/user-attachments/assets/53c97bf4-9ecd-4638-871b-d0726a19561b" />

2. Cloud shell setup

<img width="650" height="206" alt="image" src="https://github.com/user-attachments/assets/2f217e20-f346-40dd-ae13-abd94a07adc0" />
<img width="531" height="179" alt="image" src="https://github.com/user-attachments/assets/9bd75cab-a072-454c-ad2a-f469a9edcf0f" />
<img width="880" height="265" alt="image" src="https://github.com/user-attachments/assets/808109b9-097b-4245-a442-8ea39d7c41b9" />

Function has been created let's create API Gateway

1. Open API Gateway service

Console → hamburger menu (☰) → Developer Services → API Gateway

<img width="956" height="205" alt="image" src="https://github.com/user-attachments/assets/63c9c669-8b95-4e92-9028-4e84369c4f15" />

2. Create the Gateway

Click Gateways in the left nav → Create Gateway

Fill in:

* Name: chatbot-gateway
* Compartment: Hub_Compartment (same as your function app)
* Type: select Public
* Virtual cloud network: pick the VCN your function/subnet lives in
* Subnet: public subnet-HUB_NETWORK
* Leave Certificate as the default managed certificate

<img width="952" height="431" alt="image" src="https://github.com/user-attachments/assets/0456afdc-a91f-422b-81b1-a4b2b63c96a8" />
<img width="959" height="369" alt="image" src="https://github.com/user-attachments/assets/e144943f-14ed-49c3-a23d-f4b94c62bd7e" />

3. Create a Deployment on that gateway

Once Active, click into chatbot-gateway → left nav → Deployments → Create Deployment

<img width="959" height="442" alt="image" src="https://github.com/user-attachments/assets/cbd0aeaa-d3be-4464-b130-dafb2208bc42" />

Screen 1 — Basic Information:

* Name: chatbot-deployment
* Path prefix: /chat
* Compartment: Hub_Compartment
* Update CORS

<img width="958" height="466" alt="image" src="https://github.com/user-attachments/assets/8f005b3c-5386-411c-a4e5-e8ebdbc5bd25" />
<img width="768" height="447" alt="image" src="https://github.com/user-attachments/assets/8a31d9f0-7932-442c-b9e2-7a12f099bf90" />

Screen 2 — Authentication:

* Select None for now (you can lock this down later with API keys or OAuth)
* Click Next

<img width="959" height="361" alt="image" src="https://github.com/user-attachments/assets/f077a27d-5710-40be-a797-26700c3c2c01" />

Screen 3 — Route 1 (this is the actual routing rule):

* Path: /api/chat
* Methods: check POST
* Backend type: select Oracle Functions
* Application: my-flask-fn-app
* Function: chatbot-func
* Leave "Request/response policies" as-is for now, click Next

<img width="770" height="448" alt="image" src="https://github.com/user-attachments/assets/45a1d798-d108-47ca-b3b4-c5105641795a" />
<img width="919" height="279" alt="image" src="https://github.com/user-attachments/assets/084c35d0-1ec5-4ee5-afad-951d87bef1cc" />
<img width="952" height="397" alt="image" src="https://github.com/user-attachments/assets/7778f506-fe60-4224-9194-b71039180d3c" />
<img width="799" height="428" alt="image" src="https://github.com/user-attachments/assets/e54657b3-8c66-4661-8186-7f76f9da6070" />

Now, Let's upload our index.htm file to bucket.

<img width="806" height="449" alt="image" src="https://github.com/user-attachments/assets/899611a3-1e19-4ff1-a85c-4ffc1ec7f8c9" />
<img width="766" height="470" alt="image" src="https://github.com/user-attachments/assets/dbbd4799-c689-41a8-b4d4-2e3370b3b1df" />

My URL
```
https://objectstorage.eu-frankfurt-1.oraclecloud.com/n/froqh6dvllfq/b/chatbot-frontend/o/index.html
```
<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/3c009a5a-bce3-4730-961a-618c627932bd" />


