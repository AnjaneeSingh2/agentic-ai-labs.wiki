Now, I currently have a Flask-based web application running on a VM. The application consists of an app.py backend and an HTML frontend. The Flask application acts as a wrapper around my AI Agent endpoint, and users can access the chatbot through the VM's public IP address.

Now that the Python wrapper has been successfully tested, I want to migrate it from the standalone VM to OCI Functions. Instead of hosting and managing the Flask application on a server, I would like the wrapper logic to run serverlessly as an OCI Function.

The OCI Function should be exposed through an HTTP endpoint and invoked via an OCI Public API Gateway. In this architecture, the API Gateway will act as the public-facing entry point and route incoming requests to the OCI Function, which will then interact with the Agent endpoint and return the response to the client.

Our python files are present in codes sectio called `chatbot-wrapper-serverless.zip`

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

Function has been created, so let's schedule it.

<img width="955" height="395" alt="image" src="https://github.com/user-attachments/assets/0dbc4839-67c6-44c7-ac0b-ca02dbf1456e" />
<img width="957" height="318" alt="image" src="https://github.com/user-attachments/assets/32ab2f17-8f72-404c-bb0c-64234f727ebf" />

let's create API Gateway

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