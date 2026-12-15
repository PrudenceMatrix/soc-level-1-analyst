# Tier 1 SOC Detection & Incident Response Labs

Hands-on Security Operations Center (SOC) lab repository documenting endpoint telemetry analysis, SIEM rule validation, and structured incident response mapped to the **MITRE ATT&CK** framework.

## Lab Architecture
* **Telemetry Collection:** Windows 11 Endpoint running Sysmon & Sysinternals
* **SIEM & Log Analysis:** Wazuh / Splunk Enterprise
* **Analysis Host:** Kali Linux (`tcpdump`, `Wireshark`, Python triage scripts)

## Detection & Investigation Modules
* **Brute-Force & Credential Access (`T1110`):** Detecting anomalous authentication spikes via Windows Event ID `4625` and correlating source IPs.
* **Suspicious Process Execution (`T1059`):** Tracking encoded PowerShell and living-off-the-land binaries (LOLBins) via Sysmon Event ID `1`.
* **Network Beaconing & C2 Triage (`T1071`):** Inspecting outbound DNS/HTTP anomalies and isolating compromised hosts.

## Incident Report Structure
Each investigation directory includes:
1. **Alert Summary & Severity Classification**
2. **Timeline of Events (UTC)**
3. **Indicators of Compromise (IoCs)**
4. **Containment & Remediation Recommendations**
