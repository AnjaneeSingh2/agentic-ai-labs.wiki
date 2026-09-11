## Web wrapper for your OCI Generative AI Agent

This turns independent_query_oci_agent.py into a small web app instead of a CLI tool. Open a browser at http://<instance-ip>:5000, and you get the same chat you had on the terminal, with replies (and citations) printed in the page instead of stdout.

**Refer to doc - "chatbot using FLASK app opening agent on web page.zip" present in Code section of this wiki**

Files
* instance_host_app — Flask backend. Same OCI SDK calls as your CLI script (create_session + chat), exposed as /api/chat.
* templates/index.html — the chat page (plain HTML/CSS/JS, no build step).
* requirements.txt — flask, oci, gunicorn.

## Create config file first

1. Create directory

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
Step 3- Compute the fingerprint

```
openssl rsa -pubout -outform DER -in ~/.oci/oci_api_key.pem 2>/dev/null | openssl md5 -c
```
Step 4- Register the public key in Console

```
cat ~/.oci/oci_api_key_public.pem
```
<img width="734" height="428" alt="image" src="https://github.com/user-attachments/assets/fcae5aaa-8215-480d-b069-72ef1663c40b" />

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
## Steps to launch web page using FLASK app on VM

1. Put this on your instance

```
vi instance_host_app.py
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

3. Set the agent endpoint or hard code it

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

<img width="1405" height="502" alt="image" src="https://github.com/user-attachments/assets/8bfccd59-5d14-44ff-88fb-879604058641" />

### If we want to restart

Suppose sometimes we have shutdown the VM restart then need to follow below mentioned process.

Step 1- Start our FLASK app

Go to location

```
/home/opc/oci_independent_agent
```
and run

```
python3 -m venv venv
```
```
source venv/bin/activate
```
<img width="1468" height="957" alt="image" src="https://github.com/user-attachments/assets/7ab09689-c1bd-4d10-a4d3-bcf9f01f0ebf" />
