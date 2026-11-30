<img width="757" height="734" alt="01-vmware-network-settings" src="https://github.com/user-attachments/assets/1402c992-177e-4053-88b5-37270be89176" />

*Figure 1: VMware Workstation network configuration implementing NAT for internet connectivity and host-only networking for isolated communication between virtual machines.*

---

<img width="1366" height="726" alt="02-secure-dashboard-access" src="https://github.com/user-attachments/assets/cb1e7cf6-b865-4346-939b-b86bdd6bd546" /><img width="334" height="247" alt="02-secure-dashboard-access2" src="https://github.com/user-attachments/assets/fc698a21-ccbe-4685-89b0-276d6bcb786f" />

*Figure 2: Successful trusted HTTPS access to the Wazuh Dashboard following custom Certificate Authority implementation and SSL/TLS certificate remediation.*

---

<img width="550" height="65" alt="03-manager-version" src="https://github.com/user-attachments/assets/4aec3bdc-3ad8-4725-87cc-5de70e60afdd" />

*Figure 3: Verification of the installed Wazuh Manager version (v4.14.11, rc2) and server deployment type using the Linux command-line interface.*

---

<img width="906" height="760" alt="04-agent-enrollment-error" src="https://github.com/user-attachments/assets/40f7a035-b0a6-4025-9548-cffd5442b045" />

*Figure 4: Wazuh agent log analysis revealing repeated enrollment failures (Error 1208) caused by communication attempts with an incorrect manager IP address.*

---

<img width="987" height="714" alt="05-incorrect-agent-configuration" src="https://github.com/user-attachments/assets/ecbfcdaa-f356-4786-9824-1f8e7d5ae807" />

*Figure 5: Inspection of the Windows agent configuration identifying an incorrect Wazuh Manager IP address (192.168.77.2) as the root cause of the enrollment failure.*

---

<img width="1009" height="464" alt="06-corrected-agent-configuration" src="https://github.com/user-attachments/assets/2ba46db0-d52c-4b39-9515-986ea6b273b8" />

*Figure 6: Remediation of the Windows agent configuration by replacing the incorrect manager address with the static host-only IP address (192.168.168.10).*

---

<img width="1366" height="680" alt="07-active-windows-agent" src="https://github.com/user-attachments/assets/7de4b23f-34e6-4959-8240-68c9faf59198" />

*Figure 7: Successful enrollment and active status of the WIN11-HELPDESK endpoint, confirming communication with the centralized Wazuh Manager.*

---

<img width="511" height="155" alt="08-windows-audit-policy" src="https://github.com/user-attachments/assets/307f3859-50e2-48c3-bb47-d437a1a3d5c8" />

*Figure 8: Verification of Windows Logon audit policy settings to ensure failed authentication attempts are recorded in the Windows Security Event Log.*

---

<img width="623" height="762" alt="09-failed-login-event" src="https://github.com/user-attachments/assets/a9b999a4-1601-4e3e-84d7-76b83c7f8cf9" />

*Figure 9: Windows Security Event ID 4625 generated during a controlled failed authentication test, validating local security event generation.*

---

<img width="1366" height="679" alt="10-wazuh-security-alert" src="https://github.com/user-attachments/assets/fe73f526-8d57-4a4f-958e-44bf6f82e82b" />

*Figure 10: Successful detection and centralized visualization of a Windows failed authentication event within the Wazuh Dashboard, validating end-to-end endpoint security monitoring.*

---

<img width="673" height="499" alt="11-vmware-snapshot" src="https://github.com/user-attachments/assets/06d30dd0-e558-411a-a7d0-bd8396d3da1a" />

*Figure 11: VMware recovery snapshot preserving a validated system configuration to support rollback, disaster recovery and controlled infrastructure changes.*

---

<img width="1016" height="181" alt="12-agent-service-permission-error" src="https://github.com/user-attachments/assets/34b32bee-8f27-4730-a1f8-5b0306f29846" />

*Figure 12: Initial Windows Wazuh agent service startup failure associated with insufficient administrative privileges, subsequently resolved using elevated PowerShell.*

---

<img width="838" height="76" alt="13-manager-listening-ports" src="https://github.com/user-attachments/assets/25e2f516-6a5f-4b08-b240-bfa72e43e10a" />

*Figure 13: Verification of Wazuh Manager services listening on TCP ports 1514 and 1515 for endpoint communication and agent enrollment, respectively.*

---

<img width="565" height="376" alt="14-tcp-connectivity-tests" src="https://github.com/user-attachments/assets/a008e6eb-3e6e-4835-b0d9-1f761968d656" />

*Figure 14: Successful TCP connectivity tests between the Windows 11 endpoint and Wazuh Manager, confirming network reachability over the VMware host-only network.*

---

<img width="422" height="97" alt="15-certificate-validation1" src="https://github.com/user-attachments/assets/0d9fe46e-ed74-4a00-bf0d-bbfaa3b9b146" /><img width="605" height="145" alt="15-certificate-validation2" src="https://github.com/user-attachments/assets/ef039b91-1cd1-4401-af62-3be3ffff90b0" />

*Figure 15: Successful OpenSSL validation of the custom dashboard TLS certificate, confirming certificate chain trust, server authentication purpose and correct Subject Alternative Name configuration.*
