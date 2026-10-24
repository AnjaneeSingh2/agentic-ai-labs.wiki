## From where we received the external certificate ?

It came from Let’s Encrypt, a free certificate authority that browsers trust. That’s why Chrome shows a padlock now, unlike with the old OCI-issued certificate.

Here’s how you got it, following section 3 of your write-up:

certbot, the standard Let’s Encrypt client, ran in OCI Cloud Shell.
To prove you control ociagent.anjaneesinghpro.website, Let’s Encrypt gave certbot a random token. Your auth.sh hook put that token in a temporary _acme-challenge TXT record in the OCI DNS zone. This is called a DNS-01 challenge.
Let’s Encrypt looked up that TXT record, found the token, and issued the certificate. Your clean.sh hook then deleted the record.
certbot saved the files (cert.pem, chain.pem, privkey.pem) in ~/le/live/ociagent.anjaneesinghpro.website/ in Cloud Shell.
You imported those files into OCI Certificates as ociagent-letsencrypt, which is why OCI lists its type as “Imported”, and attached it to the gateway.

The issuing chain runs from Let’s Encrypt’s intermediate up to the ISRG Root X1 root, which browsers already trust. Let’s Encrypt certificates last only 90 days, which is why yours expires on 20 Jan 2027

## Why Our earlier Certificate was not working which we created internal to OCI

That certificate did encrypt the traffic; the problem was that browsers didn’t trust who issued it.

When you create a certificate in OCI, it’s issued by a private CA, the internal Certificate Authority you set up in OCI Certificates (that’s the “Hub_Root…” chain). A browser only trusts certificates that lead back to a root CA already in its built-in trust list, which is maintained by Google, Microsoft, Apple and Mozilla.

Your OCI CA: you created it, so no browser has ever heard of it. Chrome can’t confirm who issued the certificate and shows “Not secure”, even though the connection is encrypted.
Let’s Encrypt: its root, ISRG Root X1, is already in every major browser’s trust list, so the chain checks out and you get the padlock.

Think of it like an ID card. The OCI certificate is a badge your own company printed. It’s fine inside your building, but a stranger has no reason to accept it. Let’s Encrypt is a government-issued ID that everyone already recognizes.

When the OCI private CA is the right choice: internal-only traffic, such as a private API gateway, service-to-service TLS, or mTLS inside your VCN. There you control the clients and can add your root CA to their trust lists. Anything the public opens in a browser needs a certificate from a public CA.

## Steps to get external certificate 

# Public HTTPS (Let's Encrypt) Certificate for OCI API Gateway

**Endpoint:** `https://ociagent.anjaneesinghpro.website/multi-agent/`
**Gateway:** `multi-agent-public-gw` (us-ashburn-1, public IP `129.158.203.203`, compartment `Hub_Network_Compartment`)
**Certificate:** `ociagent-letsencrypt` (compartment `Hub_Network_Compartment`)
**Date:** 23 Oct 2026 IST (22 Oct UTC) · **Cert expires:** 20 Jan 2027

## 1. Problem: browser shows "Not secure"

The gateway used `Hub_Root_Cerificate`, which OCI's **internal (private) CA** issued. Browsers don't trust private CAs, so the site was flagged even though HTTPS was on.

![OCI certificates issued by internal CA](images/00-oci-internal-ca-certs.jpg)

**Fix:** use a certificate from a publicly trusted CA (Let's Encrypt), import it into OCI Certificates, and attach it to the gateway.

## 2. DNS layout

GoDaddy hosts `anjaneesinghpro.website` but **delegates `ociagent` to OCI DNS** with NS records `ns1–ns4.p201.dns.oraclecloud.net`. That means every `ociagent` record, including the ACME validation TXT record, must be created in the **OCI DNS zone**, not in GoDaddy.

![GoDaddy DNS records](images/01-godaddy-dns.jpg)

OCI zone `ociagent.anjaneesinghpro.website` (compartment `Hub_Network_Compartment`). The A record points to the gateway IP.

![OCI DNS zone records](images/02-oci-dns-zone-records.jpg)

## 3. Issue the certificate with certbot (OCI Cloud Shell)

Run these in Cloud Shell, which already has the OCI CLI and internet access.

```bash
pip3 install --user -q certbot
mkdir -p ~/le

# Hook that adds the _acme-challenge TXT record in OCI DNS
cat > ~/le/auth.sh <<'EOF'
#!/bin/bash
D=_acme-challenge.$CERTBOT_DOMAIN
oci dns record rrset update --zone-name-or-id ociagent.anjaneesinghpro.website \
  --domain $D --rtype TXT --force \
  --items "[{\"domain\":\"$D\",\"rdata\":\"$CERTBOT_VALIDATION\",\"rtype\":\"TXT\",\"ttl\":60}]" >/dev/null && echo "TXT $D added"
sleep 90
EOF

# Hook that removes the TXT record afterwards
cat > ~/le/clean.sh <<'EOF'
#!/bin/bash
oci dns record rrset delete --zone-name-or-id ociagent.anjaneesinghpro.website \
  --domain _acme-challenge.$CERTBOT_DOMAIN --rtype TXT --force && echo 'TXT removed'
EOF
chmod +x ~/le/*.sh

~/.local/bin/certbot certonly --manual --preferred-challenges dns \
  --manual-auth-hook ~/le/auth.sh --manual-cleanup-hook ~/le/clean.sh \
  -d ociagent.anjaneesinghpro.website \
  --config-dir ~/le --work-dir ~/le --logs-dir ~/le \
  --agree-tos --register-unsafely-without-email -n
```

![certbot success](images/03-certbot-success.jpg)

Files are saved in `~/le/live/ociagent.anjaneesinghpro.website/` (`cert.pem`, `chain.pem`, `fullchain.pem`, `privkey.pem`). **Never commit or share `privkey.pem`.**

## 4. Import into OCI Certificates

> Pass the PEM **contents** with `"$(cat ...)"`. The `file://` prefix fails with "PEM File Certificate has incorrect format".

The certificate lives in `Hub_Network_Compartment`, alongside the gateway and the DNS zone.

```bash
L=~/le/live/ociagent.anjaneesinghpro.website
C=$(oci iam compartment list --compartment-id $OCI_TENANCY --compartment-id-in-subtree true --all \
    --name Hub_Network_Compartment --query 'data[0].id' --raw-output)

oci certs-mgmt certificate create-by-importing-config --compartment-id $C \
  --name ociagent-letsencrypt \
  --certificate-pem "$(cat $L/cert.pem)" \
  --cert-chain-pem  "$(cat $L/chain.pem)" \
  --private-key-pem "$(cat $L/privkey.pem)" \
  --wait-for-state ACTIVE
```

![certificate imported](images/04-cert-imported.jpg)

> **Note:** The certificate was first imported into `Hub_Compute_And_Storage_Compartment` and moved to `Hub_Network_Compartment` on 24 Oct 2026. Moving a certificate keeps its OCID, so the gateway needed no changes.

## 5. Attach to the API Gateway and verify

```bash
CERT=$(oci certs-mgmt certificate list --compartment-id $C --name ociagent-letsencrypt \
       --query 'data.items[0].id' --raw-output)
GW=$(oci search resource structured-search \
     --query-text "query apigateway resources where displayName = 'multi-agent-public-gw'" \
     --query 'data.items[0].identifier' --raw-output)

oci api-gateway gateway update --gateway-id $GW --certificate-id $CERT --force   # takes ~3-5 min

# Verify
echo | openssl s_client -connect ociagent.anjaneesinghpro.website:443 \
  -servername ociagent.anjaneesinghpro.website 2>/dev/null | openssl x509 -noout -subject -issuer -enddate
curl -sS -o /dev/null -w '%{http_code}\n' https://ociagent.anjaneesinghpro.website/multi-agent/
```

Result: issuer **Let's Encrypt**, the TLS handshake verifies, and the endpoint returns HTTP 200.

![verify https](images/05-verify-https.jpg)

The ID of the previous certificate is saved in `~/le/old-gw-cert.txt` in Cloud Shell, so you can roll back if needed.

## 6. Renewal (every 90 days, before 20 Jan 2027)

```bash
~/.local/bin/certbot renew --config-dir ~/le --work-dir ~/le --logs-dir ~/le
L=~/le/live/ociagent.anjaneesinghpro.website
CERT_ID=ocid1.certificate.oc1.iad.amaaaaaah2vcsdqazs2to66pgbvcnf4rltx3f2lmbvjl5whq6ov63evjoeia   # ociagent-letsencrypt
oci certs-mgmt certificate update-certificate-by-importing-config-details \
  --certificate-id $CERT_ID \
  --certificate-pem "$(cat $L/cert.pem)" --cert-chain-pem "$(cat $L/chain.pem)" \
  --private-key-pem "$(cat $L/privkey.pem)"
```

Updating the imported certificate creates a new version. The gateway picks up the latest version, so you don't need to edit the gateway.

## Gotchas

- A certificate issued by OCI's internal CA is **not** browser-trusted. Use it only for private/internal endpoints.
- Because `ociagent` is delegated to OCI DNS, records added in GoDaddy for that subdomain have no effect.
- Make sure the page doesn't load `http://` resources (mixed content), or the padlock may still show a warning.
- To look up the certificate by name, search in `Hub_Network_Compartment`, not the compartment it was first imported into.

