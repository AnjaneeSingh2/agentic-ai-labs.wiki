# OCI Certificates – Create a Private CA and Issue a TLS Certificate

This lab creates a **private Certificate Authority (CA)** in OCI and uses it to issue a **TLS certificate**, using only the OCI Console.

**What we build**

| Resource | Name | Compartment |
|---|---|---|
| Vault | `demo-vault` | Hub_Compartment |
| Master encryption key (HSM, RSA 2048) | `demo-ca-key` | Hub_Compartment |
| Dynamic group rule + policy | `genai-dg` / `genai-policy` | root |
| Root Certificate Authority | `demo-root-ca-01` | Hub_Compartment |
| Certificate (TLS Server or Client) | `demo-cert` (CN `demo.example.com`) | Hub_Compartment |

Region: US East (Ashburn)

**Flow:** Vault + HSM key → IAM permissions for the CA → Root CA → Certificate → API Gateway

---

## Part 1 – Create a Vault and an HSM asymmetric key

A CA needs an **HSM-protected asymmetric key** (RSA or ECDSA) stored in an OCI Vault. AES keys will not show up in the CA wizard.

Step 1 - Go to **Identity & Security → Key Management & Secret Management → Vault**, select the compartment and click **Create Vault**.

<img width="1150" height="762" alt="1-01-vaults-page" src="https://github.com/user-attachments/assets/ef2c2851-e082-4fb0-a193-daab7d7b9bd0" />

Step 2 - The Create Vault panel opens.

<img width="1150" height="762" alt="1-02-create-vault-form" src="https://github.com/user-attachments/assets/d67669b2-621f-4931-855c-189dae8813d6" />

Step 3 - Enter the name `demo-vault`. Leave **Make it a virtual private vault** off (a shared vault is enough for this lab). Click **Create Vault**.

<img width="1150" height="762" alt="1-03-create-vault-filled" src="https://github.com/user-attachments/assets/242fa350-5b90-4fec-9623-851efcc205fb" />

Step 4 - The vault starts in **Creating** state.

<img width="1150" height="762" alt="1-04-vault-creating" src="https://github.com/user-attachments/assets/faa76d62-2a9b-4098-9ed9-ee534f44e78c" />

Step 5 - After about a minute the vault becomes **Active**.

<img width="1150" height="762" alt="1-05-vault-active" src="https://github.com/user-attachments/assets/5fe2ebc4-b2ff-46c7-97b7-0465595ac2e0" />

Step 6 - Open the **Master encryption keys** tab and click **Create Key**.

<img width="1536" height="770" alt="1-06-master-keys-tab" src="https://github.com/user-attachments/assets/89e9e491-7a10-43ab-8713-1bbe36cc2846" />

Step 7 - The Create Key panel defaults to **AES**, which cannot be used for a CA.

<img width="1536" height="770" alt="1-07-create-key-form" src="https://github.com/user-attachments/assets/aace361f-cf17-4326-a4d0-01a1582ecd3d" />

Step 8 - Fill in:
- Protection Mode: **HSM**
- Name: `demo-ca-key`
- Key Shape: Algorithm: **RSA (Asymmetric key used for Encrypt, Decrypt, Sign and Verify)**
- Key Shape: Length: **2048 bits**

Click **Create Key**.

<img width="1536" height="770" alt="1-08-create-key-rsa-filled" src="https://github.com/user-attachments/assets/c243d7a6-e760-4716-9c2f-01a0a7d6e5cb" />

Step 9 - The key shows **Creating**.

<img width="1536" height="770" alt="1-09-key-creating" src="https://github.com/user-attachments/assets/ab0b1174-0df2-4188-8476-9d7f593b6290" />

Step 10 - After a refresh the key is **Enabled**.

<img width="1536" height="770" alt="1-10-key-enabled" src="https://github.com/user-attachments/assets/76d90c7f-1ab8-43da-a096-a82ebd38d896" />

---

## Part 2 – IAM: allow the CA to use the Vault key

> **Why?** On my first try, CA creation failed with
> `Authorization failed or requested resource not found: Key Id ocid1.key...` (see Part 3, Step 14).
> The Certificates service, acting as the CA resource, needs permission to use the key.

### 2a. Add the CA resource type to a dynamic group

I reused the existing dynamic group **genai-dg** (Identity → Domains → Default → Dynamic groups).

Step 1 - Open the dynamic group → **Matching rules** tab → **Edit all matching rules**.

<img width="1510" height="812" alt="2-01-dg-matching-rules" src="https://github.com/user-attachments/assets/558be958-be7c-401f-adec-d76ce26f159d" />

<img width="1536" height="770" alt="2-02-dg-edit-rules" src="https://github.com/user-attachments/assets/e7265597-1e4a-413c-923a-61eda6ef13db" />

Step 2 - Click **Additional rule** and add:

```
ALL {resource.type='certificateauthority'}
```

<img width="1536" height="770" alt="2-03-dg-add-ca-rule" src="https://github.com/user-attachments/assets/4ba001e0-d6cc-49c6-ac97-efe81f7cf4ac" />

Step 3 - Click **Submit**. The group now has 4 matching rules.

<img width="1536" height="770" alt="2-04-dg-rules-updated" src="https://github.com/user-attachments/assets/f0183fd2-4f69-4c7a-8ccc-6a05447ca741" />

### 2b. Add a policy statement

Step 4 - Open **Identity → Policies → genai-policy** (root compartment) → **Statements** tab → **Edit Policy Statements**.

<img width="1536" height="770" alt="2-05-policy-statements" src="https://github.com/user-attachments/assets/32358cec-d7e0-400d-a57b-754d14e2c89d" />

<img width="1536" height="770" alt="2-06-edit-policy-statements" src="https://github.com/user-attachments/assets/86b5774e-738c-4d86-a9fa-d47abb20f336" />

Step 5 - Click **Additional rule** and add:

```
Allow dynamic-group genai-dg to use keys in compartment Hub_Compartment
```

<img width="1536" height="770" alt="2-07-add-use-keys-statement" src="https://github.com/user-attachments/assets/bca20365-139b-410f-9728-845d6e08de75" />

> `genai-policy` already had `manage object-family in tenancy` for this group. If you use a new dynamic group, also add
> `Allow dynamic-group <your-dg> to manage objects in compartment Hub_Compartment` (needed for CRL publishing to Object Storage).

Step 6 - Click **Save changes**. The new statement appears at the end of the list.

<img width="1536" height="770" alt="2-08-policy-saved" src="https://github.com/user-attachments/assets/75702c0e-2006-42bd-ab64-ece6cad0d975" />

---

## Part 3 – Create the Root Certificate Authority

Step 1 - Go to **Identity & Security → Certificates → Certificate Authorities** and click **Create certificate authority**.

<img width="1150" height="762" alt="3-01-create-ca-basic-info" src="https://github.com/user-attachments/assets/ef6dfd4b-12d1-408d-936b-64a78dbc3572" />

Step 2 - **Basic Information**: enter a Name and Description and select the compartment (`Hub_Compartment`).

<img width="1150" height="762" alt="3-02-ca-basic-info-filled" src="https://github.com/user-attachments/assets/975e2468-b45f-4686-8c0e-e4c6f7b0df2b" />

Step 3 - Certificate Authority Type: **Root Certificate Authority**. Click **Next**.

<img width="1150" height="762" alt="3-03-ca-type-root" src="https://github.com/user-attachments/assets/393eaa8b-5010-4d3e-8a89-8a21bb693527" />

Step 4 - **Subject Information**: enter the Common Name (same as the CA name). Click **Next**.

<img width="1150" height="762" alt="3-04-ca-subject-info" src="https://github.com/user-attachments/assets/e7a54f45-a254-4f97-96e1-f0a48e63a303" />

Step 5 - **Authority Configuration**: leave Not Valid Before empty (starts now). The default Not Valid After is 10 years.

<img width="1150" height="762" alt="3-05-ca-authority-config" src="https://github.com/user-attachments/assets/1521e5fa-53f4-4f6b-86c8-fc37eebe8499" />

Step 6 - Select the Vault `demo-vault` and the Key `demo-ca-key` (both in Hub_Compartment).
**Important:** change **Signature Algorithm** to **SHA256_WITH_RSA**. The default is `SHA256_WITH_ECDSA`, which does not match an RSA key. Click **Next**.

<img width="1150" height="762" alt="3-06-ca-vault-key-selected" src="https://github.com/user-attachments/assets/4c1cc826-88de-4cd4-aea3-d0099b5b2580" />

Step 7 - **Rules → Expiry rule**: keep the defaults (90 days max for certificates, 3650 days for subordinate CAs).

<img width="1150" height="762" alt="3-07-ca-rules-expiry" src="https://github.com/user-attachments/assets/acc52da4-0706-4b55-b4c7-85b1436b86d6" />

Step 8 - **Issuance rule**: when enabled, a **Path length constraint** is required, so Next shows an error.

<img width="1150" height="762" alt="3-08-ca-issuance-rule-error" src="https://github.com/user-attachments/assets/0ada89ed-ace7-4f7b-8027-5b5bdcee4738" />

Step 9 - For this lab, turn **Enable issuance rule** off. Click **Next**.

<img width="1150" height="762" alt="3-09-ca-issuance-rule-off" src="https://github.com/user-attachments/assets/cb30577c-8a40-4ed1-8a9d-0afb1ebca8b6" />

Step 10 - **Revocation Configuration**: when enabled, it needs an Object Storage bucket for the CRL.

<img width="1150" height="762" alt="3-10-ca-revocation" src="https://github.com/user-attachments/assets/5c0b3b00-86e7-4e96-b414-01721cdd44d7" />

Step 11 - For this lab, turn **Enable revocation** off. Click **Next**.

<img width="1150" height="762" alt="3-11-ca-revocation-off" src="https://github.com/user-attachments/assets/7fedca69-556e-4999-8fa0-bb972e0cb6c1" />

Step 12 - **Summary**: review, then click **Create certificate authority**.

<img width="1150" height="762" alt="3-12-ca-summary" src="https://github.com/user-attachments/assets/63ceb64e-e10e-4edb-bf3f-175dde6761e7" />

Step 13 - The CA goes into **Creating** state.

<img width="1150" height="762" alt="3-13-ca-creating" src="https://github.com/user-attachments/assets/6c0279cf-a16b-480f-aaf7-c4bd44371ac9" />

### Troubleshooting – CA goes to *Failed*

Step 14 - Without the IAM setup from Part 2, the CA fails with:

```
Authorization failed or requested resource not found: Key Id ocid1.key.oc1.iad....
```

<img width="1150" height="762" alt="3-14-ca-failed-iam" src="https://github.com/user-attachments/assets/6ac4afa5-fdb2-49a6-9173-876abadcd930" />

**Fix:** do Part 2, then create the CA again. I named the new one `demo-root-ca-01`. You can delete the failed CA from **Actions → Delete**.

### Retry after the IAM fix

Step 15 - Same wizard as above. In the Summary, confirm the compartment, name and type.

<img width="1150" height="762" alt="3-15-ca-summary-retry" src="https://github.com/user-attachments/assets/816e3a4c-0563-4387-9620-cdd4e6acf1ed" />

Step 16 - Confirm the Signature Algorithm (`SHA256_WITH_RSA`), the validity, and the Vault/Key OCIDs. Click **Create certificate authority**.

<img width="1150" height="762" alt="3-16-ca-summary-vault-key" src="https://github.com/user-attachments/assets/548ad380-b27b-494f-b222-f8fe5768dc8a" />

Step 17 - **Creating**…

<img width="1150" height="762" alt="3-17-ca-creating" src="https://github.com/user-attachments/assets/3bb8f5b1-1385-4053-a09d-8c028f53ea9a" />

Step 18 - After about 30–60 seconds the CA is **Active**. ✅

<img width="1150" height="762" alt="3-18-ca-active" src="https://github.com/user-attachments/assets/602626fe-89de-4ca7-8c6f-b974707d9710" />

---

## Part 4 – Issue a certificate from the CA

Step 1 - Go to **Identity & Security → Certificates → Certificates** and click **Create certificate**.

<img width="1150" height="762" alt="4-01-certificates-page" src="https://github.com/user-attachments/assets/a7550b28-acb2-47c7-943b-69c7968dbaa1" />

<img width="1150" height="762" alt="4-02-create-cert-form" src="https://github.com/user-attachments/assets/19ea62b6-65e5-4f00-a7a5-f84f6082ba55" />

Step 2 - **Basic Information**: Name `demo-cert`, a description, compartment `Hub_Compartment`, Certificate Type **Issued by internal CA**. Click **Next**.

<img width="1150" height="762" alt="4-03-cert-basic-info" src="https://github.com/user-attachments/assets/83217bd5-870d-49df-939e-c93e4c1ba306" />

Step 3 - **Subject Information**: Common Name `demo.example.com`. Add a Subject Alternative Name of type **DNS Name** with value `demo.example.com`. Click **Next**.

<img width="1150" height="762" alt="4-04-cert-subject" src="https://github.com/user-attachments/assets/c0323ee6-ca34-44cd-988f-9121257a38a6" />

Step 4 - **Certificate Configuration**:
- Profile: **TLS Server or Client**
- Issuer CA compartment: `Hub_Compartment`, Issuer certificate authority: `demo-root-ca-01`
- Key Algorithm: **RSA2048**

<img width="1150" height="762" alt="4-05-cert-config-default" src="https://github.com/user-attachments/assets/0c027a0a-be48-4f9a-a394-f69c385fa466" />

Step 5 - **Important:** set **Not Valid After** to a date **less than 90 days** from today (I used 1/1/2027).
The console default (today + 90 days at 00:00 UTC) can be a few hours over the CA's 90-day expiry rule. The create call then fails (see Step 8).

<img width="1150" height="762" alt="4-06-cert-config-date-fixed" src="https://github.com/user-attachments/assets/a2e47b18-4019-4371-8842-aadb2ed543ba" />

Step 6 - **Rules → Renewal Rule**: keep the defaults (renewal interval 90 days, advance renewal 30 days). Click **Next**.

<img width="1150" height="762" alt="4-07-cert-renewal-rule" src="https://github.com/user-attachments/assets/4ff6db27-e8ee-4ebd-8c59-17f0bff7f534" />

Step 7 - **Summary**: review and click **Create Certificate**.

<img width="1150" height="762" alt="4-08-cert-summary" src="https://github.com/user-attachments/assets/8bc51623-e02d-49a7-8706-3898ecfe2787" />

### Troubleshooting – validity period error

Step 8 - If you kept the default end date, you get:

```
API Error: The validity period 90 days, 7 hours, ... exceeds the maximum validity period allowed 90 days
```

<img width="1150" height="762" alt="4-09-cert-validity-error" src="https://github.com/user-attachments/assets/64b837bb-6120-463b-81ac-9e986a0d5743" />

**Fix:** go back to Certificate Configuration and pick an earlier **Not Valid After** date (Step 5).

Step 9 - After you fix the date and click **Create Certificate**, the certificate is **Creating**.

<img width="1150" height="762" alt="4-10-cert-creating" src="https://github.com/user-attachments/assets/e0981e1f-4d6d-4058-842a-c1137c9d796c" />

Step 10 - After about 30 seconds the certificate is **Active**. ✅

<img width="1150" height="762" alt="4-11-cert-active" src="https://github.com/user-attachments/assets/d159984d-578a-4b51-8cce-dff9c2ee2191" />

Step 11 - The **Versions** tab shows version 1 (Current), with its serial number and validity dates. From here you can **Renew certificate** or view/download the certificate PEM, chain and public key.

<img width="1150" height="762" alt="4-12-cert-versions" src="https://github.com/user-attachments/assets/5e1c5f59-fa5b-4b10-992e-b7137a15c168" />

---

## Part 5 – Attach the certificate to an existing API Gateway

Now we put `demo-cert` on the existing API Gateway **Web_Gateway** (Hub_Network_Compartment, public endpoint), replacing the default `*.oci.customer-oci.com` certificate.

> ⚠️ **Before you start**
> - A custom certificate means the gateway answers on the certificate's domain (`demo.example.com`). Clients calling the old `*.apigateway.us-ashburn-1.oci.customer-oci.com` hostname will get a certificate name mismatch.
> - `demo-cert` is signed by a **private** CA, so browsers and `curl` don't trust it unless you give them the CA certificate.
> - The certificate can live in a different compartment from the gateway (here: cert in Hub_Compartment, gateway in Hub_Network_Compartment). No extra IAM policy was needed.

Step 1 - Go to **Developer Services → API Management → Gateways** and open the gateway (`Web_Gateway`). Note the current hostname and the public IP (`129.80.43.54`).

<img width="1150" height="762" alt="5-01-gateway-details" src="https://github.com/user-attachments/assets/a4fe8703-7393-4db3-8db8-7cdf588a808c" />

Step 2 - Click **Actions → Edit**.

<img width="1150" height="762" alt="5-02-gateway-actions-edit" src="https://github.com/user-attachments/assets/c40a6121-ea9c-49ea-8c13-1ec510a6a290" />

Step 3 - The **Certificate** section shows the **Default (*.oci.customer-oci.com)** certificate.

<img width="1150" height="762" alt="5-03-edit-gateway-default-cert" src="https://github.com/user-attachments/assets/272d7276-d1b1-449e-a9dd-f4a236bab1a5" />

Step 4 - Change **Certificate compartment** to `Hub_Compartment`, where the certificate lives. Open the **Certificate** dropdown. `demo-cert` is listed under **Certificates service**.

<img width="1150" height="762" alt="5-04-select-demo-cert" src="https://github.com/user-attachments/assets/5444e611-fb5d-4013-8154-6f6c3b887c97" />

Step 5 - Select `demo-cert` and click **Update**.

<img width="1150" height="762" alt="5-05-demo-cert-selected" src="https://github.com/user-attachments/assets/c32b35a6-ea6c-415d-b0d6-f77533fe4eb1" />

Step 6 - The gateway goes to **Updating**, and OCI shows a reminder to create a DNS **A record** for the custom domain pointing at the gateway IP.

<img width="1150" height="762" alt="5-06-gateway-updating-dns-info" src="https://github.com/user-attachments/assets/1be2ac3d-0a4e-4429-aa8e-8cc66fb0d622" />

Step 7 - In the **Work requests** tab, **Update gateway** is **In progress**.

<img width="1150" height="762" alt="5-07-work-request-in-progress" src="https://github.com/user-attachments/assets/7303ff10-2e1c-4523-839a-e6824d3b9aba" />

Step 8 - After about 2–3 minutes the work request **Succeeded** and the gateway is **Active** again.

<img width="1150" height="762" alt="5-08-work-request-succeeded" src="https://github.com/user-attachments/assets/7eaed78a-40da-43c7-b26d-e26e1d49f150" />

Step 9 - **Details** now shows **Certificate: demo-cert**. ✅

<img width="1150" height="762" alt="5-09-gateway-certificate-demo-cert" src="https://github.com/user-attachments/assets/eab040a8-7c19-40f5-be7a-cfc23013a9d2" />

### Test it

1. Add DNS: an A record `demo.example.com → 129.80.43.54`. For a quick local test, add a hosts-file entry instead.
2. Download the CA certificate: **Certificate Authorities → demo-root-ca-01 → Versions → ⋯ → View content → Certificate PEM**. Save it as `demo-root-ca.pem`.
3. Call a deployment through the gateway:

```bash
# with the private CA trusted
curl --cacert demo-root-ca.pem https://demo.example.com/<deployment-path-prefix>/<route>

# without DNS: pin the name to the gateway IP
curl --cacert demo-root-ca.pem --resolve demo.example.com:443:129.80.43.54 \
     https://demo.example.com/<deployment-path-prefix>/<route>

# check which certificate the gateway serves
openssl s_client -connect 129.80.43.54:443 -servername demo.example.com </dev/null | openssl x509 -noout -subject -issuer -dates
```

**Roll back:** **Actions → Edit**, set the Certificate back to **Default (*.oci.customer-oci.com)**, then **Update**.

---

## Summary

| Item | Value |
|---|---|
| Vault | `demo-vault` (shared, Hub_Compartment) |
| Key | `demo-ca-key` – HSM, RSA 2048 |
| Dynamic group rule | `ALL {resource.type='certificateauthority'}` in `genai-dg` |
| Policy statement | `Allow dynamic-group genai-dg to use keys in compartment Hub_Compartment` |
| Root CA | `demo-root-ca-01` – SHA256_WITH_RSA, valid until Oct 02, 2036 |
| Certificate | `demo-cert` – CN/SAN `demo.example.com`, TLS Server or Client, RSA2048, expires Jan 01, 2027 |
| API Gateway | `Web_Gateway` (Hub_Network_Compartment, IP 129.80.43.54) now serves `demo-cert` |

**Gotchas**
1. The CA key must be **HSM + asymmetric** (RSA/ECDSA). AES keys can't be used.
2. Set the CA **Signature Algorithm** to match the key type (RSA key → `SHA256_WITH_RSA`).
3. The CA needs IAM permission: a dynamic group with `resource.type='certificateauthority'` plus `use keys`. Without it, the CA ends up **Failed**.
4. The certificate validity must be **≤ the CA's expiry rule** (90 days by default). Pick an end date slightly under 90 days.
5. When a gateway uses a custom certificate, clients must call it on the certificate's domain (DNS A record → gateway IP) and trust the private CA.
