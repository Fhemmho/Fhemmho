# Oluwafemi Osasona
**Tier-2 SOC Analyst | Incident Response & Detection Engineering**

Security Operations practitioner specializing in end-to-end SIEM/EDR investigation, detection rule engineering and tuning, threat intelligence enrichment, and structured NIST SP 800-61 incident response.

---

### Core Technical Competencies
- **SIEM & EDR:** Elastic Security (Elasticsearch, Kibana, Fleet, Elastic Agent, Elastic Defend), Splunk, Microsoft Defender (Defender XDR / Defender for Endpoint)
- **Detection Engineering & Query Languages:** EQL (Event Query Language), KQL (Kibana Query Language & Defender Advanced Hunting), SPL (Splunk Search Processing Language), sequence/threshold rule calibration, false-positive reduction
- **Threat Intelligence & Frameworks:** MITRE ATT&CK®, NIST SP 800-61, `abuse.ch` (URLhaus, MalwareBazaar, ThreatFox), VirusTotal (RDAP/ASN, Relations, Community)
- **Systems & Networking:** Linux (Ubuntu, `rsyslog`, `systemd`, `crontab`, `sshd`), Windows endpoint telemetry, TCP/IP, DNS, VMware

---

### Featured SOC Home Lab & Investigations

#### Enterprise SIEM & EDR Detection Lab (Elastic Stack + Elastic Defend)
Architected and operated a local SOC detection environment integrating **Elastic Agent**, **Elastic Defend**, **Linux system authentication telemetry**, and automated **`abuse.ch` threat intelligence feeds**. Executed full-lifecycle Tier-2 investigations, detection rule tuning, containment, and **NIST SP 800-61** documentation:

| Incident | MITRE ATT&CK® | Investigation & Engineering Summary | Disposition |
| :--- | :--- | :--- | :--- |
| **Outbound C2 IP Threat Intel Match** | `T1071.001` (Application Layer Protocol) | Investigated outbound traffic to malicious IP (`96.30.205.84`), traced process lineage in Visual Analyzer, enriched ASN (`AS20473`) and associated samples via VirusTotal, and documented containment. | Triaged & Closed |
| **Linux Scheduled Cron Persistence** | `T1053.003` (Scheduled Task/Job: Cron) | Detected unauthorized `/var/spool/cron/crontabs` modification via `/usr/bin/crontab`, established forensic timeline (5 Ws), eradicated persistence (`crontab -r`), and verified recovery. | Eradicated & Closed |
| **Linux SSH Brute-Force Attack** | `T1110` (Brute Force) | Resolved Ubuntu 24.04 `rsyslog` auth telemetry gaps, calibrated an EQL sequence rule (`runs = 5` within `30s`), analyzed failed `sshd` login bursts, and documented hardening controls. | Tuned & Closed |

---

### Technical Writing & Publications
- **[Engineering and Tuning Linux SSH Brute-Force Detection in Elastic Security (MITRE ATT&CK T1110)](https://medium.com/@oluwafemiosasona41/engineering-and-tuning-linux-ssh-brute-force-detection-in-elastic-security-mitre-att-ck-t1110-91625e885bc6)** — *Medium*

---

### Portfolio Repository Structure
- `incident-reports/` — NIST SP 800-61 incident response reports (`T1071.001`, `T1053.003`, `T1110`)
- `detection-rules/` — Custom and calibrated EQL/KQL detection rules
- `lab-architecture/` — Elastic Stack, Fleet, Elastic Defend, and threat intelligence pipeline documentation

---

### Contact
- **Location:** Luton, England, United Kingdom
- **Target Roles:** Tier-2 SOC Analyst | Incident Response Analyst | Cyber Defense Analyst (UK / Remote)
- **Email:** [Oluwafemiosasona41@gmail.com](mailto:Oluwafemiosasona41@gmail.com)
- **LinkedIn:** [https://linkedin.com](https://linkedin.com)
- **Medium:** [medium.com/@oluwafemiosasona41](https://medium.com/@oluwafemiosasona41)
