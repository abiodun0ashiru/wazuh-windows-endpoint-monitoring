# Phase 03 – SSL/TLS Certificate Remediation

## Objective

Establish trusted HTTPS access to the Wazuh Dashboard without browser certificate warnings.

## Initial Issue

Accessing the Wazuh Dashboard from Google Chrome returned:

```text
NET::ERR_CERT_AUTHORITY_INVALID
```

Further investigation identified a separate certificate identity issue: the original dashboard certificate did not include the Wazuh host-only IP address in its Subject Alternative Name.

## Root Cause Analysis

Two certificate validation problems were identified:

1. The original certificate authority was not trusted by the Windows host.
2. The original dashboard certificate was not valid for the selected host-only IP address.

The original certificate SAN included 127.0.0.1 rather than the intended dashboard address of 192.168.168.10.

## Step 1 – Inspect the Existing Certificate

<img width="605" height="145" alt="15-certificate-validation2" src="https://github.com/user-attachments/assets/ef039b91-1cd1-4401-af62-3be3ffff90b0" />

Certificate IP verification was also performed.

The original certificate chain could be validated against its CA, but IP identity verification failed.

## Step 2 – Back Up Existing Configuration

The original dashboard certificates and configuration were backed up under:

```text
/root/wazuh-dashboard-backup/
```

The backup directory was restricted to root access.

This provided a rollback path before replacing the browser-facing certificate.

## Step 3 – Create a Dedicated Certificate Authority

A dedicated private Certificate Authority was generated using OpenSSL.

CA details:

| Attribute | Value |
|---|---|
| Common Name | Wazuh Lab Root CA |
| Organization | HomeLab |
| Key algorithm | RSA |
| Key size | 4096 bits |
| Validity | Approximately 10 years |
| Basic constraints | CA:TRUE, pathlen:0 |
| Key usage | Certificate signing and CRL signing |

The public CA certificate and private signing key were stored in a protected server directory.

## Step 4 – Generate a New Dashboard Certificate

A new RSA 2048-bit dashboard private key and certificate signing request were generated.

The following certificate extension configuration illustrates the implemented identity and usage settings:

```ini
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = IP:192.168.168.10,IP:127.0.0.1,DNS:wazuh-dashboard
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
```

The dashboard certificate was signed by the dedicated private CA with a validity period of 365 days.

## Step 5 – Validate the New Certificate

<img width="422" height="97" alt="15-certificate-validation1" src="https://github.com/user-attachments/assets/0d9fe46e-ed74-4a00-bf0d-bbfaa3b9b146" />

The certificate passed chain, server-purpose and IP identity validation.

## Step 6 – Install the Dashboard Certificate

The new certificate and private key were installed at:

```text
/etc/wazuh-dashboard/certs/lab-dashboard.pem
/etc/wazuh-dashboard/certs/lab-dashboard-key.pem
```

Ownership was assigned to wazuh-dashboard and file permissions were restricted to mode 400.

The following settings were updated in:

```text
/etc/wazuh-dashboard/opensearch_dashboards.yml
```

```yaml
server.ssl.certificate: "/etc/wazuh-dashboard/certs/lab-dashboard.pem"
server.ssl.key: "/etc/wazuh-dashboard/certs/lab-dashboard-key.pem"
```

The original internal Wazuh certificate trust configuration was preserved.

## Step 7 – Restart and Validate the Dashboard

```bash
sudo systemctl restart wazuh-dashboard
sudo systemctl is-active wazuh-dashboard
```

The HTTPS listener was verified.

```bash
sudo ss -lntp | grep ':443'
```

Server-side HTTPS validation:

```bash
sudo curl --cacert /root/wazuh-dashboard-tls/lab-ca.pem \
-I https://192.168.168.10
```

Observed response:

```text
HTTP/1.1 302 Found
location: /app/login?
```

This confirmed that the HTTPS server was responding with a valid certificate for the intended address.

## Step 8 – Configure Windows Certificate Trust

The public CA certificate was exported in DER format and securely transferred to the physical Windows host using SCP.

The SSH host fingerprint was checked as part of the secure transfer procedure.

The public certificate was imported into the current user's trusted root certificate store.

```powershell
Import-Certificate `
-FilePath "$env:USERPROFILE\Downloads\wazuh-lab-ca.cer" `
-CertStoreLocation Cert:\CurrentUser\Root
```

Certificate installation was verified using:

```powershell
Get-ChildItem Cert:\CurrentUser\Root |
Where-Object {$_.Subject -like "*Wazuh Lab Root CA*"} |
Format-List Subject,Issuer,Thumbprint,NotBefore,NotAfter
```

## Step 9 – Resolve the Windows Revocation Check Issue

Windows curl returned:

```text
CRYPT_E_NO_REVOCATION_CHECK (0x80092012)
```

The dedicated lab CA did not provide certificate revocation information through CRL or OCSP infrastructure.

Testing was performed using:

```powershell
curl.exe --ssl-revoke-best-effort -I https://192.168.168.10
```

This accommodated unavailable revocation information for the individual test without globally disabling certificate validation.

Trusted dashboard access was subsequently reported as working.

## Certificate Lifecycle

| Certificate | Expiration |
|---|---|
| Dashboard certificate | November 29, 2027 |
| Lab Root CA | November 26, 2036 |

## Security Limitations

- Certificate revocation infrastructure has not been implemented.
- The private CA signing key requires secure storage.
- The dashboard certificate must be renewed before expiration.
- This configuration represents an isolated lab implementation rather than a production PKI deployment.

## Project Evidence

Add sanitized screenshots showing:

- Original browser certificate error
- Original certificate SAN
- Successful certificate verification
- Windows trusted root certificate entry
- Secure dashboard access

## Outcome

Trusted HTTPS communication was established while preserving the original internal Wazuh certificate infrastructure.

<img width="1366" height="726" alt="02-secure-dashboard-access" src="https://github.com/user-attachments/assets/cb1e7cf6-b865-4346-939b-b86bdd6bd546" /><img width="334" height="247" alt="02-secure-dashboard-access2" src="https://github.com/user-attachments/assets/fc698a21-ccbe-4685-89b0-276d6bcb786f" />



## Lessons Learned

Certificate validation involves more than encryption. It also requires certificate chain trust, server identity verification, validity checks and appropriate certificate lifecycle management.

[Previous: Network Configuration](02-network-configuration.md) | [Next: Windows Agent Installation](04-windows-agent-installation.md)
