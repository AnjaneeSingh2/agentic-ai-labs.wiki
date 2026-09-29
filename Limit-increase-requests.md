# 📈 Limit Increase Requests (OCI)

## ❓ Why we needed this
While building our second Generative AI Agent (`OCI_API_RESOURCE_AGENT`), agent creation failed at the **Review and create** step. Our tenancy's default service limit for **Generative AI Agent → `agent-count`** in **us-ashburn-1** was **1**, and that one agent was already in use. To create more agents we had to raise a **service limit increase request**.

> 💡 **Limit vs. quota:** *Limits* are set by Oracle on the maximum resources a tenancy can use. *Quotas* are policies an admin sets to split those resources across compartments. You can change quotas yourself, but a limit can only be raised by a request to Oracle.

<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/bc686d97-014d-4436-be3d-414692fce6c5" />

---

## 🔍 Step 1 - Check the current limit
Go to **☰ Menu → Governance & Administration → Tenancy Management → Limits, quotas and usage**.

<img width="1917" height="887" alt="image" src="https://github.com/user-attachments/assets/a2f53183-4064-4a19-899d-4b5942b42da8" />

Click **Edit filters** and set:

| Filter | Value |
|---|---|
| Service | Generative AI Agent |
| Scope | us-ashburn-1 (your region) |
| Compartment | root compartment (`ociconnect (root)`) |

<img width="1527" height="922" alt="image" src="https://github.com/user-attachments/assets/a273d3be-857d-4020-a75d-c41dbdead8e1" />

<img width="1917" height="990" alt="image" src="https://github.com/user-attachments/assets/a970b160-aa55-4081-ab42-2c9d86e42839" />

The table now shows each limit with **Service Limit**, **Usage** and **Available**. For `agent-count` the limit was 1 and usage was 1, so no more agents could be created. 🚫

---

## 📝 Step 2 - Open a service limit increase request
On the same page click **Request a service limit increase** (top right).

<img width="1577" height="925" alt="image" src="https://github.com/user-attachments/assets/01b01838-3f14-47c2-a462-aa23dbe936ea" />

### 📋 General information
- **Request name:** `agent count increase`
- **Reason for request:** say what you are building and why the current limit blocks you. Ours was:
  > I am building multiple AI agents on OCI Generative AI Agents for development, testing and production use cases. My current agent limit allows only one agent, which blocks further work. Please increase the agent count limit to 5 in the US East (Ashburn) region.
- **Tags:** optional

<img width="1902" height="927" alt="image" src="https://github.com/user-attachments/assets/84f96eaa-843b-46e9-b9f9-a2a26cb2a4fe" />

---

## ➕ Step 3 - Add the requested item
Under **Requested items** click **Add**:
1. **Select service:** `Generative AI Agent`
2. **Select limit:** `agent-count - GenAI Agents count`
3. **Requested value in us-ashburn-1:** `5`

<img width="1907" height="927" alt="image" src="https://github.com/user-attachments/assets/f34d3cfc-97a4-4a53-a679-5097e369ff2d" />

<img width="1547" height="926" alt="image" src="https://github.com/user-attachments/assets/95e7dd0e-5904-4e5f-973f-6b8f8fa14af9" />

The item now shows in the list as `generative-ai-agent | agent-count | us-ashburn-1 | 5`. You can add more items (other limits or regions) to the same request.

<img width="1902" height="1005" alt="image" src="https://github.com/user-attachments/assets/25b0470e-965d-4fb8-a3c8-ee152ccd401e" />

---

## 👀 Step 4 - Review and create
Check the tags and requested items on the review page, then click **Create** to submit.

<img width="1915" height="917" alt="image" src="https://github.com/user-attachments/assets/2254c28b-bc23-451a-9f8f-d86dcc8fae86" />

---

## ⏳ Step 5 - Track the request
The request opens with status **In Progress**. You can find it later under **Governance & Administration → Support → Limit increase requests**. The details page shows the Request OCID, reason, created/updated/resolved dates, and a **Withdraw** button if you want to cancel it.

<img width="1587" height="900" alt="image" src="https://github.com/user-attachments/assets/c1908900-05a5-4417-a9fe-53f99c7ac494" />

| Field | Value |
|---|---|
| Created | Sep 26, 2026, 17:05:40 UTC |
| Status | In Progress |

---

## ✅ Step 6 - Approved
About 2.5 days later the status changed to **Approved** (resolved Sep 29, 2026, 01:18:26 UTC). A **Support** tab is added to the request, holding the related support ticket.

<img width="1917" height="922" alt="image" src="https://github.com/user-attachments/assets/b0f228d4-ca5b-4946-bc65-5a83fde90c7f" />

The **Requested items** tab confirms the new value:

| Service | Limit name | Scope | Current usage | Old value | Requested / new value |
|---|---|---|---|---|---|
| generative-ai-agent | agent-count | us-ashburn-1 | 1 | 1 | 5 |

<img width="1847" height="812" alt="image" src="https://github.com/user-attachments/assets/b967aa25-e596-4fec-8a39-36de64191834" />

🎉 We can now create up to **5 GenAI Agents** in us-ashburn-1.

---

## 🎯 Key takeaways
- 🔎 **Check limits first.** If a resource fails to create with a limit or "quota exceeded" error, look at *Limits, quotas and usage* before debugging anything else.
- 🌍 **Limits are per region.** Pick the correct scope. A raise in us-ashburn-1 does not apply to other regions.
- 🔐 **Admin rights are needed.** Only an administrator of an eligible (paid / upgraded) account can raise a request. Free-tier accounts may be refused.
- ✍️ **Write a clear reason.** Say what you are building, the current limit, and the exact value you need. This speeds up approval.
- 📦 **Ask for a bit of headroom** (e.g. 5 instead of 2) so you don't need a new request for every extra resource.
- ⏱️ **Plan for the wait.** Approval is not instant (ours took ~2.5 days), so raise requests early in a project.
- ⚠️ **Quotas can still block you.** Even after approval, a compartment quota policy can stop resource creation. Check *Quota policies* if it still fails.
- 🔁 The same steps work for other limits used in these labs (GenAI Agent knowledge bases/endpoints, Functions, API Gateway, Compute cores, etc.). Only the service and limit name change.
