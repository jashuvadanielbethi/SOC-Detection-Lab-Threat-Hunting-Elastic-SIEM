
# 🛡️ SOC Detection Lab & Threat Hunting – Elastic SIEM

## 📌 Project Overview

A hands-on cybersecurity lab focused on Security Operations Center (SOC) workflows, detection engineering, threat hunting, log analysis and incident investigation using Elastic SIEM.

The project explores simulated attack scenarios, detection rules, security event correlation and MITRE ATT&CK techniques in an authorized lab environment.

## 🎯 Objectives

- Monitor and analyze Windows security events.
- Investigate suspicious activities using Elastic SIEM.
- Perform threat hunting using Kibana Query Language (KQL).
- Develop detection rules for suspicious behavior.
- Map security findings to MITRE ATT&CK.
- Investigate false positives and document findings.
- Practice SOC L1 incident investigation workflows.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Elastic SIEM | Security monitoring and detection |
| Kibana | Log visualization and threat hunting |
| Kibana KQL | Security event filtering |
| Impacket | Authorized attack simulation |
| Sysmon | Endpoint activity monitoring |
| Windows Event Logs | Security event investigation |
| MITRE ATT&CK | Threat technique mapping |

## 🔍 Investigation Scenarios

| Scenario | MITRE ATT&CK ID |
|---|---|
| SMB lateral movement | T1021.002 |
| Security Account Manager credential dumping | T1003.002 |
| Suspicious Windows service creation | T1543.003 |

## 🚨 Detection Engineering

Developed a detection for suspicious Windows service creation using Windows Event ID 7045.

### Example Kibana KQL Query

```kql
event.code: "7045"
```

This query identifies service installation events for further investigation.

Analysts should examine the service name, executable path, account, host and surrounding events before determining whether the activity is malicious.

## 🔎 Threat Hunting Workflow

1. Collect and review security logs.
2. Identify suspicious activity.
3. Filter and correlate relevant events using Kibana KQL.
4. Investigate affected hosts and accounts.
5. Map findings to MITRE ATT&CK.
6. Assess severity and potential false positives.
7. Document findings and recommend response actions.

## 📁 Repository Structure

Suggested organization for lab evidence:

```text
soc-detection-lab-elastic-siem/
├── README.md
├── detection-rules/
├── threat-hunting-queries/
├── investigation-reports/
├── screenshots/
└── mitre-attack-mapping/
```

## 📚 Related Projects

- [Sentinel SOC AI](https://soc-ai-six.vercel.app/)
- [OSINT Sentinel](https://osint-sentinel.ai.studio/)
- [Incident Investigation Portfolio](https://github.com/jashuvadanielbethi/Incident-investigation-portfolio)

## 🧠 Skills Demonstrated

- Security Operations Center (SOC L1)
- Elastic SIEM
- Alert triage
- Detection engineering
- Threat hunting
- Windows log analysis
- Incident investigation
- MITRE ATT&CK mapping
- False-positive analysis
- Technical documentation

## ⚠️ Disclaimer

This project is intended exclusively for cybersecurity education, defensive security research and authorized lab testing.

It does not represent production SOC experience.

## 👨‍💻 Author

**Bethi Jashuva Daniel**

B.Tech CSE (Cyber Security) | Certified SOC Analyst L1

- [LinkedIn](https://www.linkedin.com/in/jashuva-daniel-bethi-4086372b1/)
- [GitHub](https://github.com/jashuvadanielbethi)

---

**Monitor. Detect. Investigate. Defend.**
