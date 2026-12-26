# Harsh Soni

```yaml
analyst: "Harsh Soni"
role: "SOC Analyst | Detection Engineering | AI-SecOps"
certifications:
  - "CompTIA Security+ (SY0-701)"
  - "TryHackMe SOC Level 1 (Top 1%)"
  - "Google Cybersecurity Certificate"
focus:
  - "Cloud & On-Prem SIEM (Microsoft Sentinel, Splunk, Wazuh)"
  - "Detection-as-Code (KQL, SPL, Sigma)"
  - "Agentic AI Alert Triage & SOAR Guardrails"
status: "BUILDING_2027_SOC_PORTFOLIO"
```

<p align="left">
  <img src="https://img.shields.io/badge/CompTIA-Security%2B-C8202F?style=flat-square&logo=comptia&logoColor=white" alt="CompTIA Security+" />
  <img src="https://img.shields.io/badge/Microsoft%20Sentinel-KQL-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Microsoft Sentinel" />
  <img src="https://img.shields.io/badge/Splunk-SPL-000000?style=flat-square&logo=splunk&logoColor=white" alt="Splunk" />
  <img src="https://img.shields.io/badge/Wazuh-SIEM%2FXDR-00A9E0?style=flat-square" alt="Wazuh" />
  <img src="https://img.shields.io/badge/Sigma-Detection%20Rules-1E293B?style=flat-square" alt="Sigma" />
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-991B1B?style=flat-square" alt="MITRE ATT&CK" />
  <img src="https://img.shields.io/badge/Python-SecOps-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
</p>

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
| **[Azure Sentinel Threat Detection Lab](https://github.com/harshhhhh10/Azure-Sentinel-Threat-Detection-Lab)** | Cloud SIEM & SOAR | Full Sentinel lab with AMA honeypot, 6 custom KQL correlation rules (7 MITRE techniques), 3-widget SOC workbook, and an Azure Logic App triage playbook. |
| **[Phishing Investigation: $625K Invoice Fraud](https://github.com/harshhhhh10/Phishing-Investigation-625K-Invoice-Fraud-IR-Report)** | Phishing DFIR & Malware | RFC 822 header forensics (SPF/DKIM/DMARC), BitRAT & AsyncRAT sandbox analysis, 12+ defanged IOCs, and 3 production-style Sigma rules. |
| **[Splunk SIEM Threat Detection Lab](https://github.com/harshhhhh10/SOC-SIEM-Lab-Threat-Detection-Monitoring)** | On-Prem SIEM & Sysmon | Splunk + Windows Sysmon lab detecting RDP brute-force and obfuscated PowerShell (`T1110`, `T1059.001`) with custom SPL alerts. |
| **[pfSense Firewall Home Lab](https://github.com/harshhhhh10/Pfsense-Firewall-Home-Lab)** | Network Perimeter | Dual-interface default-deny firewall, DNS tunneling block, and simultaneous LAN/WAN Wireshark PCAP verification of NAT and TCP SYN drops. |

---

### MITRE ATT&CK Hands-On Detection Coverage

| Tactic | Techniques Covered in Labs |
| :--- | :--- |
| **Initial Access** | Spearphishing Attachment / Link (`T1566`) |
| **Execution** | Obfuscated PowerShell (`T1059.001`) |
| **Persistence** | Registry Run Keys (`T1547.001`), Local Admin Account Creation (`T1136.001`) |
| **Credential Access** | RDP & SSH Brute Force (`T1110`) |
| **Defense Evasion** | Windows Event Log Clearing (`T1070.001`) |
| **Command & Control** | Telegram Bot API C2 / Web Service (`T1102`) |

---

### Currently Building (2027 AI-SecOps Roadmap)
- **Autonomous Agentic SOC Investigator** — Python + MCP tool-calling investigator with PII redaction, Human-in-the-Loop containment gates, and prompt-injection eval benchmarks.
- **Detection-as-Code Pipeline** — Vendor-agnostic Sigma rules auto-compiled to KQL, SPL, and Wazuh with GitHub Actions attack-replay unit tests.
- **Enterprise AI/LLM Security Monitoring Lab** — Guardrail telemetry proxy + MITRE ATLAS & OWASP LLM Top 10 SIEM detections.
