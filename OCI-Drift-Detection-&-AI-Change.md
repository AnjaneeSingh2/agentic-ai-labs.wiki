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

## PHASE 3- Create a CHAT BOT using GenAI

Step 1- Create Knowledge Base

<img width="550" height="318" alt="image" src="https://github.com/user-attachments/assets/92d76971-dbbe-4a54-8794-c051edbfbc6a" />

Create it's data source

<img width="762" height="442" alt="image" src="https://github.com/user-attachments/assets/ed4e5376-e67b-4959-a6af-261afe50294d" />
<img width="959" height="390" alt="image" src="https://github.com/user-attachments/assets/c878ef94-fa21-4d91-9a36-8c3e05193b1c" />

