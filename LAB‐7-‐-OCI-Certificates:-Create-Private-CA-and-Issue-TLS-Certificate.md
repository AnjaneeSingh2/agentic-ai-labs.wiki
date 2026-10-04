# OCI Certificates – Create a Private CA and Issue a TLS Certificate

This lab creates a **private Certificate Authority (CA)** in OCI and uses it to issue a **TLS certificate**, using only the OCI Console.

**What we build**

| Resource | Name | Compartment |
|---|---|---|
| Vault | `demo-vault` | Hub_Compartment |
| Master encryption key (HSM, RSA 2048) | `demo-ca-key` | Hub_Compartment |
| Dynamic group rule + policy | `genai-dg` / `genai-policy` | root |
| Root Certificate Authority | `demo-root-ca-01` | Hub_Compartment |
| Certificate (TLS Server or Client) | `ip-cert` (CN + SAN IP `129.80.43.54`) | Hub_Compartment |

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

The certificate is issued for the API Gateway's **public IP address** (`129.80.43.54`), so clients can call the gateway by IP without a DNS name.

Step 1 - Go to **Identity & Security → Certificates → Certificates** and click **Create certificate**.

<img width="1150" height="762" alt="4-01-certificates-page" src="https://github.com/user-attachments/assets/a7550b28-acb2-47c7-943b-69c7968dbaa1" />

<img width="1150" height="762" alt="4-02-create-cert-form" src="https://github.com/user-attachments/assets/19ea62b6-65e5-4f00-a7a5-f84f6082ba55" />

Step 2 - **Basic Information**: Name `ip-cert`, description `TLS cert for API Gateway IP 129.80.43.54`, compartment `Hub_Compartment`, Certificate Type **Issued by internal CA**. Click **Next**.

<img width="1536" height="770" alt="4-03-ip-cert-basic-info" src="https://github.com/user-attachments/assets/1e40ae78-d5a7-42be-8652-db5917a248f9" />

Step 3 - **Subject Information**: Common Name `129.80.43.54`. In **Subject Alternative Names**, change the type from **DNS Name** to **IP Address**.

<img width="1536" height="770" alt="4-04a-san-type-ip-address" src="https://github.com/user-attachments/assets/f6404c95-8b11-442e-9839-33f9802ceac7" />

Enter the value `129.80.43.54` and click **Next**.

<img width="1536" height="770" alt="4-04b-ip-cert-subject" src="https://github.com/user-attachments/assets/457d9391-cd32-4363-b60a-bc4c6636d7c5" />

> Browsers check the **SAN**, not the Common Name. The SAN must be of type **IP Address** (not DNS Name) for a certificate used at `https://129.80.43.54`.

Step 4 - **Certificate Configuration**:
- Profile: **TLS Server or Client**
- Issuer CA compartment: `Hub_Compartment`, Issuer certificate authority: `demo-root-ca-01`
- Key Algorithm: **RSA2048**

<img width="1150" height="762" alt="4-05-cert-config-default" src="https://github.com/user-attachments/assets/0c027a0a-be48-4f9a-a394-f69c385fa466" />

Step 5 - **Important:** set **Not Valid After** to a date **less than 90 days** from today (I used 1/1/2027).
The console default (today + 90 days at 00:00 UTC) can be a few hours over the CA's 90-day expiry rule. The create call then fails (see Step 8).
Typing into the date field can garble the value. Use the **calendar picker** instead.

<img width="1150" height="762" alt="4-06-cert-config-date-fixed" src="https://github.com/user-attachments/assets/a2e47b18-4019-4371-8842-aadb2ed543ba" />

Step 6 - **Rules → Renewal Rule**: keep the defaults (renewal interval 90 days, advance renewal 30 days). Click **Next**.

<img width="1150" height="762" alt="4-07-cert-renewal-rule" src="https://github.com/user-attachments/assets/4ff6db27-e8ee-4ebd-8c59-17f0bff7f534" />

Step 7 - **Summary**: check that the Common Name is `129.80.43.54`, then click **Create Certificate**.

<img width="1536" height="770" alt="4-08-ip-cert-summary" src="https://github.com/user-attachments/assets/9edf01c5-df62-450f-8b83-bf9d7a987226" />

### Troubleshooting – validity period error

Step 8 - If you kept the default end date, you get:

```
API Error: The validity period 90 days, 7 hours, ... exceeds the maximum validity period allowed 90 days
```

<img width="1150" height="762" alt="4-09-cert-validity-error" src="https://github.com/user-attachments/assets/64b837bb-6120-463b-81ac-9e986a0d5743" />

**Fix:** go back to Certificate Configuration and pick an earlier **Not Valid After** date (Step 5).

Step 9 - After you fix the date and click **Create Certificate**, the certificate is **Creating**.

<img width="922" height="462" alt="4-10-ip-cert-creating" src="https://github.com/user-attachments/assets/965ab654-f4a8-4b4b-8e6a-e4e91dbb4bf3" />

Step 10 - After about 30 seconds the certificate is **Active**. ✅

<img width="1536" height="770" alt="4-11-ip-cert-active" src="https://github.com/user-attachments/assets/126b7a54-ebde-4691-ab44-a6b62921be5b" />

The **Details** tab shows Common Name `129.80.43.54` and Certificate Type **Issued by internal CA**.

<img width="1536" height="770" alt="4-11b-ip-cert-details" src="https://github.com/user-attachments/assets/5095c437-602b-4a51-8cf4-0fd005df522f" />

Step 11 - The **Versions** tab shows version 1 (Current), with its serial number and validity dates. From here you can **Renew certificate** or view/download the certificate PEM, chain and public key.

<img width="1536" height="770" alt="4-12-ip-cert-versions" src="https://github.com/user-attachments/assets/ed6db092-b092-4183-82cb-23dad6060d65" />

---

## Part 5 – Attach the certificate to an existing API Gateway

Now we put `ip-cert` on the existing API Gateway **Web_Gateway** (Hub_Network_Compartment, public endpoint, IP `129.80.43.54`).

> ⚠️ **Before you start**
> - With `ip-cert`, the gateway's certificate matches `https://129.80.43.54`. Clients calling the old `*.apigateway.us-ashburn-1.oci.customer-oci.com` hostname will get a certificate name mismatch.
> - `ip-cert` is signed by a **private** CA, so browsers and `curl` don't trust it unless you give them the CA certificate. See [Why the browser still says "Not secure"](#why-the-browser-still-says-not-secure).
> - The certificate can live in a different compartment from the gateway (here: cert in Hub_Compartment, gateway in Hub_Network_Compartment). No extra IAM policy was needed.

Step 1 - Go to **Developer Services → API Management → Gateways** and open the gateway (`Web_Gateway`). Note the current hostname and the public IP (`129.80.43.54`).

<img width="1150" height="762" alt="5-01-gateway-details" src="https://github.com/user-attachments/assets/a4fe8703-7393-4db3-8db8-7cdf588a808c" />

Step 2 - Click **Actions → Edit**.

<img width="1150" height="762" alt="5-02-gateway-actions-edit" src="https://github.com/user-attachments/assets/c40a6121-ea9c-49ea-8c13-1ec510a6a290" />

Step 3 - The **Certificate** section shows the certificate currently in use (on a new gateway: **Default (*.oci.customer-oci.com)**).

<img width="1150" height="762" alt="5-03-edit-gateway-default-cert" src="https://github.com/user-attachments/assets/272d7276-d1b1-449e-a9dd-f4a236bab1a5" />

Step 4 - Change **Certificate compartment** to `Hub_Compartment`, where the certificate lives. Open the **Certificate** dropdown. `ip-cert` is listed under **Certificates service**.

<img width="1536" height="770" alt="5-04-select-ip-cert" src="https://github.com/user-attachments/assets/28bdded2-2163-408e-8bd6-6c78d000bda0" />

Step 5 - Select `ip-cert` and click **Update**.

<img width="1536" height="770" alt="5-05-ip-cert-selected" src="https://github.com/user-attachments/assets/a3e73050-073f-4ae7-b7fc-fdfb8a4b90df" />

Step 6 - OCI confirms **Change(s) to Web_Gateway were successfully saved**. The banner asking for a DNS **A record** can be ignored, because clients use the IP directly.

<img width="1536" height="770" alt="5-06-gateway-saved" src="https://github.com/user-attachments/assets/5eb4704e-9707-43df-8328-3fdfd5196a62" />

Step 7 - In the **Work requests** tab, a new **Update gateway** request is **Accepted**, then **In progress**, and the gateway shows **Updating**.

<img width="1536" height="770" alt="5-07-work-request-accepted" src="https://github.com/user-attachments/assets/e5cc213f-374e-4e60-a567-d7add33730ac" />

Step 8 - After about 2–3 minutes the work request **Succeeded** and the gateway is **Active** again.

<img width="1536" height="770" alt="5-08-work-request-succeeded" src="https://github.com/user-attachments/assets/2f933742-a41f-4f16-bb9e-3ab2e97217b0" />

Step 9 - **Details** now shows **Certificate: ip-cert**. ✅

<img width="1536" height="770" alt="5-09-gateway-certificate-ip-cert" src="https://github.com/user-attachments/assets/1670b0bb-fa19-4581-9786-b052786a6cb9" />

### Test it

1. Download the CA certificate: **Certificate Authorities → demo-root-ca-01 → Versions → ⋯ → View content → Certificate PEM**. Save it as `demo-root-ca.pem`.
2. Call a deployment through the gateway. No DNS record or hosts-file entry is needed:

```bash
# with the private CA trusted
curl --cacert demo-root-ca.pem https://129.80.43.54/<deployment-path-prefix>/<route>

# check which certificate the gateway serves
openssl s_client -connect 129.80.43.54:443 </dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

You should see `subject=CN = 129.80.43.54`, the issuer `demo-root-ca-01`, and `IP Address:129.80.43.54` under Subject Alternative Name.

**Roll back:** **Actions → Edit**, set the Certificate back to **Default (*.oci.customer-oci.com)**, then **Update**.

### Why the browser still says "Not secure"

Chrome shows the padlock only when **both** of these are true:

1. **The name matches.** The certificate's SAN contains what's in the address bar. `ip-cert` fixes this for `https://129.80.43.54`. ✅
2. **The issuer is trusted.** `demo-root-ca-01` is a **private** OCI CA, and no browser trusts it by default. ❌

Editing the certificate can't fix point 2. The options are:

| Option | Warning gone for | Notes |
|---|---|---|
| Import `demo-root-ca.pem` into your computer's **Trusted Root Certification Authorities** | Only you | Good for lab/testing |
| Use a domain (A record → `129.80.43.54`) with a **Let's Encrypt** certificate, imported via **Certificates → Import certificate** | Everyone | Recommended for real users; renew every 90 days |
| **Let's Encrypt IP-address certificate** for `129.80.43.54` | Everyone | Valid only ~6 days, and needs HTTP-01/TLS-ALPN validation on the IP, so renewal and re-import must be automated |

---

## Summary

| Item | Value |
|---|---|
| Vault | `demo-vault` (shared, Hub_Compartment) |
| Key | `demo-ca-key` – HSM, RSA 2048 |
| Dynamic group rule | `ALL {resource.type='certificateauthority'}` in `genai-dg` |
| Policy statement | `Allow dynamic-group genai-dg to use keys in compartment Hub_Compartment` |
| Root CA | `demo-root-ca-01` – SHA256_WITH_RSA, valid until Oct 02, 2036 |
| Certificate | `ip-cert` – CN `129.80.43.54`, SAN **IP Address** `129.80.43.54`, TLS Server or Client, RSA2048, expires Jan 01, 2027 |
| API Gateway | `Web_Gateway` (Hub_Network_Compartment, IP 129.80.43.54) now serves `ip-cert` |

**Gotchas**
1. The CA key must be **HSM + asymmetric** (RSA/ECDSA). AES keys can't be used.
2. Set the CA **Signature Algorithm** to match the key type (RSA key → `SHA256_WITH_RSA`).
3. The CA needs IAM permission: a dynamic group with `resource.type='certificateauthority'` plus `use keys`. Without it, the CA ends up **Failed**.
4. The certificate validity must be **≤ the CA's expiry rule** (90 days by default). Pick an end date slightly under 90 days.
5. To call the gateway by IP, the certificate needs a SAN of type **IP Address** with the gateway's public IP.
6. A certificate from an OCI **private CA** always shows "Not secure" in browsers until the CA is trusted on the client. For public users, import a certificate from a public CA.
