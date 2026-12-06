# Hi, I'm Oluwafemi Osasona — Tier-2 SOC Analyst 🛡️

Hands-on Cybersecurity & Security Operations Center (SOC) practitioner focused on **deep-dive SIEM/EDR incident investigation, detection rule tuning, threat intelligence enrichment, and NIST SP 800-61 incident response**.

---

## 🛠️ Core Technical Skills & Tools
- **SIEM & EDR:** Elastic Security (Elasticsearch, Kibana, Fleet, Elastic Agent, Elastic Defend)
- **Detection Engineering & Tuning:** KQL (Kibana Query Language), EQL (Event Query Language), Custom Sequence & Threshold Detection Rules, False-Positive Reduction
- **Threat Intelligence & OSINT:** `abuse.ch` (URLhaus, MalwareBazaar, ThreatFox), VirusTotal (RDAP/ASN, Relations, Community), MITRE ATT&CK® Framework
- **Incident Response:** NIST SP 800-61 Lifecycle (Preparation, Detection & Analysis, Containment, Eradication, Recovery, Post-Incident)
- **Operating Systems & Networking:** Linux (Ubuntu Server/Desktop, `rsyslog`, `systemd`, `crontab`, `sshd`), TCP/IP, DNS, Virtualization (VMware)

---

## 🔍 Featured SOC Home Lab & Incident Investigations

### Enterprise SIEM & EDR Detection Lab (Elastic Stack + Elastic Defend)
Architected and operated a full local SOC monitoring environment integrating **Elastic Agent**, **Elastic Defend**, **System authentication telemetry**, and live **`abuse.ch` threat intelligence feeds**, conducting end-to-end Tier-2 investigations, detection rule tuning, containment, and **NIST SP 800-61** reporting:

| Incident | MITRE ATT&CK® | Detection & Investigation Highlights | Outcome |
| :--- | :--- | :--- | :--- |
| **Outbound C2 IP Threat Intel Match** | `T1071.001` (Application Layer Protocol) | Investigated outbound traffic to malicious IP (`96.30.205.84`), traced process lineage in Elastic Analyzer, enriched ASN (`AS20473` / Vultr) & malware samples via VirusTotal, and authored a NIST SP 800-61 report. | Triaged, Documented & Closed |
| **Linux Scheduled Cron Persistence** | `T1053.003` (Scheduled Task/Job: Cron) | Detected unauthorized `/var/spool/cron/crontabs` modification via `/usr/bin/crontab`, extracted full 5 Ws forensic timeline, eradicated persistence (`crontab -r`), and authored a NIST SP 800-61 report. | Eradicated, Verified & Closed |
| **Linux SSH Brute-Force Attack** | `T1110` (Brute Force) | Configured `rsyslog` + Elastic `System` auth telemetry, tuned an EQL sequence rule (`runs = 5` within `30s`), analyzed rapid failed SSH authentication spikes, and closed the incident ticket. | Tuned, Triaged & Closed |

---

## 📂 Repository Structure (Recommended SOC Portfolio Layout)
- `/incident-reports/` — Full **NIST SP 800-61** incident response reports (`T1071.001`, `T1053.003`, `T1110`)
- `/detection-rules/` — Custom & tuned **EQL / KQL** detection rules and alert logic
- `/lab-architecture/` — Elastic Stack, Fleet, Elastic Defend, and `abuse.ch` feed setup notes

---

## 📫 Connect & Collaborate
- **Focus Roles:** Tier-2 SOC Analyst | Incident Response Analyst | Cyber Defense Analyst (UK / Remote)
- **LinkedIn:** `[Add your LinkedIn URL here]`
- **Email:** `[Add your contact email here]`
