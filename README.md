
# 🛡️ SOC Detection Lab & Threat Hunting – Elastic SIEM

![SOC](https://img.shields.io/badge/SOC-Level%201-blue)
![Elastic SIEM](https://img.shields.io/badge/Elastic-SIEM-005571)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)
![Kibana](https://img.shields.io/badge/Kibana-KQL-purple)
![Blue Team](https://img.shields.io/badge/Cybersecurity-Blue%20Team-blue)

## 📌 Project Overview

A hands-on cybersecurity lab focused on Security Operations Center (SOC) workflows, detection engineering, threat hunting, Windows log analysis and incident investigation using Elastic SIEM.

The project explores simulated attack scenarios, suspicious endpoint behavior, security event correlation and MITRE ATT&CK techniques within an authorized lab environment.

## 🎯 Objectives

- Monitor and analyze Windows security events.
- Investigate suspicious endpoint activities using Elastic SIEM.
- Perform threat hunting using Kibana Query Language (KQL).
- Develop detection queries for suspicious behavior.
- Map security findings to MITRE ATT&CK.
- Analyze potential false positives.
- Document investigation findings.
- Practice SOC Level 1 investigation workflows.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Elastic SIEM | Security monitoring and threat detection |
| Kibana | Log visualization and investigation |
| Kibana KQL | Security event filtering and threat hunting |
| Impacket | Authorized attack simulation |
| Sysmon | Endpoint activity monitoring |
| Windows Event Logs | Security event analysis |
| MITRE ATT&CK | Threat technique mapping |

## 🔍 Investigation Scenarios

| Scenario | MITRE ATT&CK ID |
|---|---|
| SMB lateral movement | T1021.002 |
| Security Account Manager credential dumping | T1003.002 |
| Suspicious Windows service creation | T1543.003 |

## 🚨 Detection Engineering

### Suspicious Windows Service Installation

Windows Event ID 7045 records the installation of a new service on a Windows system.

Threat actors may abuse Windows services for execution, persistence or privilege escalation. However, legitimate software installations can also generate this event.

### Detection Query

**Kibana Query Language (KQL):**

```kql
event.code: "7045"
```

### Relevant Investigation Fields

- `@timestamp`
- `event.code`
- `event.action`
- `event.category`
- `host.name`
- `user.name`
- `process.command_line`
- `source.ip`
- `destination.ip`
- `message`

## 📸 Threat Hunting Evidence

### Investigation 01 – Suspicious Windows Service Installation

| Parameter | Observation |
|---|---|
| Platform | Elastic SIEM – Discover |
| Windows Event ID | 7045 |
| Matching documents | 37 |
| Activity | Windows service installation |
| Service account | LocalSystem |
| Potential MITRE technique | T1543.003 – Windows Service |

![Windows Service Installation Investigation](1781252687670.webp)

### Investigation 02 – Suspicious Service Command Execution

The screenshot shows service installation activity containing command execution behavior that warrants further investigation.

![Suspicious Service Command Execution](1781252687530.webp)

### Key Observations

- Multiple Windows service installation events.
- Unusual service names.
- Command execution through installed services.
- Services operating under the LocalSystem account.
- Potential indicators of remote execution.

### Investigation Findings

The observed activity contains indicators consistent with suspicious service-based execution.

Further correlation with authentication logs, process creation events and network telemetry is necessary to confirm malicious activity.

The 37 matching documents represent service installation events, not necessarily 37 confirmed attacks.

## 🔄 Threat Hunting Workflow

```mermaid
flowchart TD
    A[Windows Endpoint Logs] --> B[Elastic SIEM]
    B --> C[Kibana Discover]
    C --> D[KQL Event Filtering]
    D --> E[Identify Suspicious Activity]
    E --> F[Correlate Security Evidence]
    F --> G[MITRE ATT&CK Mapping]
    G --> H[True or False Positive Analysis]
    H --> I[Investigation Report]
    I --> J[Response Recommendations]
```

## 🔐 Incident Response Recommendations

For confirmed suspicious service activity:

- Investigate the affected endpoint.
- Review service names and executable paths.
- Correlate authentication and process creation logs.
- Review associated user accounts and privileges.
- Preserve relevant evidence.
- Escalate confirmed incidents according to SOC procedures.
- Recommend containment and remediation based on findings.

## 🧠 Skills Demonstrated

- SOC Level 1 investigation
- SIEM monitoring
- Threat hunting
- Kibana Query Language (KQL)
- Windows event log analysis
- Detection engineering
- Alert triage concepts
- Threat intelligence
- MITRE ATT&CK mapping
- Incident investigation
- False-positive analysis
- Technical documentation

## 📚 Related Cybersecurity Projects

| Project | Link |
|---|---|
| Sentinel SOC AI – SIEM & SOAR Simulation | [Live Demo](https://soc-ai-six.vercel.app/) |
| OSINT Sentinel – Threat Intelligence | [Live Demo](https://osint-sentinel.ai.studio/) |
| Incident Investigation Portfolio | [GitHub Repository](https://github.com/jashuvadanielbethi/Incident-investigation-portfolio) |

## ⚠️ Disclaimer

This project is intended exclusively for educational purposes, defensive cybersecurity research and authorized security testing.

All attack scenarios are lab simulations and do not represent professional production SOC experience.

## 👨‍💻 Author

### Bethi Jashuva Daniel

- B.Tech CSE (Cyber Security)
- Certified SOC Analyst L1 – Secure 2K25 Program (Savory Minds)
- Cybersecurity and Blue Team Enthusiast

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5)](https://www.linkedin.com/in/jashuva-daniel-bethi-4086372b1/)

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717)](https://github.com/jashuvadanielbethi)

---

### 🎯 Monitor. Detect. Investigate. Defend.
