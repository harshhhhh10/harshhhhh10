# Harsh Soni

```yaml
role: "SOC Analyst | Detection Engineering | AI-SecOps"
certifications:
  - "CompTIA Security+ (SY0-701)"
  - "TryHackMe SOC Level 1 (Top 1%)"
  - "Google Cybersecurity Certificate"
focus:
  - "SIEM & Detection: Microsoft Sentinel (KQL), Splunk (SPL), Wazuh, Sigma"
  - "DFIR & Network: Phishing Forensics, Sysmon, Wireshark, pfSense"
  - "Automation: n8n SOAR, Python, Azure Logic Apps, GitHub Actions, AI-Assisted Triage"
```

---

### How I Approach Security Operations

```mermaid
flowchart LR
    A["Telemetry<br/>(Entra ID, Sysmon, PCAP)"] --> B["SIEM<br/>(Sentinel / Splunk / Wazuh)"]
    B --> C["Detections<br/>(KQL / SPL / Sigma)"]
    C --> D["AI Triage & SOAR<br/>(Enrichment + HITL)"]
    D --> E["Incident Response<br/>(PICERL & MITRE ATT&CK)"]
```

---

### Featured SOC & Blue-Team Projects

| Project | Focus Area | Key Engineering Outcomes |
| :--- | :--- | :--- |
| **[Autonomous Agentic SOC Investigator](https://github.com/harshhhhh10/autonomous-agentic-soc-investigator)** | AI-SecOps & n8n SOAR | Dockerized n8n multi-SIEM pipeline (Wazuh, Sentinel, Splunk) with pre-AI PII redaction, AbuseIPDB/VirusTotal/CMDB tools, Discord HITL containment gate, 15/15 red-team accuracy (4/4 prompt-injection blocks), and 4/5 detection on unseen `splunk/attack_data` logs. |
| **[Azure Sentinel Threat Detection Lab](https://github.com/harshhhhh10/Azure-Sentinel-Threat-Detection-Lab)** | Cloud SIEM & SOAR | Full Sentinel lab with AMA honeypot, 6 custom KQL correlation rules (7 MITRE techniques), 3-widget SOC workbook, and an Azure Logic App triage playbook. |
| **[Phishing Investigation: $625K Invoice Fraud](https://github.com/harshhhhh10/Phishing-Investigation-625K-Invoice-Fraud-IR-Report)** | Phishing DFIR & Malware | RFC 822 header forensics (SPF/DKIM/DMARC), BitRAT & AsyncRAT sandbox analysis, 12+ defanged IOCs, and 3 Sigma detection rules. |
| **[Splunk SIEM Threat Detection Lab](https://github.com/harshhhhh10/SOC-SIEM-Lab-Threat-Detection-Monitoring)** | On-Prem SIEM & Sysmon | Splunk + Windows Sysmon lab detecting RDP brute-force and obfuscated PowerShell (`T1110`, `T1059.001`) with custom SPL alerts. |
| **[pfSense Firewall Home Lab](https://github.com/harshhhhh10/Pfsense-Firewall-Home-Lab)** | Network Perimeter | Dual-interface default-deny firewall, DNS tunneling block, and simultaneous LAN/WAN Wireshark PCAP verification of NAT and TCP SYN drops. |

---

### MITRE ATT&CK Hands-On Detection Coverage

| Tactic | Techniques Covered in Labs |
| :--- | :--- |
| **Initial Access** | Spearphishing Attachment / Link (`T1566`), Valid Accounts (`T1078`) |
| **Execution** | Obfuscated PowerShell (`T1059.001`) |
| **Persistence** | Registry Run Keys (`T1547.001`), Local Admin Account Creation (`T1136.001`), Scheduled Task (`T1053.005`) |
| **Credential Access** | RDP & SSH Brute Force (`T1110`), LSASS Memory Dumping (`T1003.001`) |
| **Defense Evasion** | Windows Event Log Clearing (`T1070.001`) |
| **Command & Control** | Telegram Bot API C2 / Web Service (`T1102`), Ingress Tool Transfer (`T1105`) |

---

### Currently Building (2027 Roadmap)
- **Detection-as-Code Pipeline** — Vendor-agnostic Sigma rules auto-compiled to KQL, SPL, and Wazuh with GitHub Actions attack-replay unit tests.
- **Enterprise AI/LLM Security Monitoring Lab** — Guardrail telemetry proxy + MITRE ATLAS & OWASP LLM Top 10 SIEM detections.
