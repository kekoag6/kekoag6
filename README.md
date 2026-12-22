<div align="center">

# Kekoa Giron 🔐

<a href="https://github.com/kekoag6">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=620&lines=Threat+Hunting+%7C+Incident+Response;Detection+Engineering+%7C+Digital+Forensics;KQL+%E2%80%A2+Microsoft+Sentinel+%E2%80%A2+Defender;Vulnerability+Management+%7C+STIG+Remediation;M.S.+Cybersecurity+%E2%80%A2+CySA%2B+%E2%80%A2+PenTest%2B+%E2%80%A2+Security%2B" alt="Typing banner: Threat Hunting, Incident Response, Detection Engineering, Digital Forensics, KQL, Vulnerability Management" />
</a>

<a href="https://www.linkedin.com/in/kekoagiron/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.instagram.com/kekoagiron"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
<img src="https://img.shields.io/badge/Honolulu%2C%20HI-555555?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Based in Honolulu, HI" />

</div>

---

## 👋 About Me

I'm a cybersecurity practitioner who learns by doing. These projects cover the full defensive cycle: finding and fixing vulnerabilities, hunting for attackers in real telemetry, and turning what I find into detections. Each repository includes the queries, scripts, and evidence behind the work. Two of the hunts are AI-orchestrated intrusions; in the most recent, the attacking agent's own activity log claimed successes the target systems had refused, so every claim it made had to be checked against the records of the system it touched.

The newest repositories turn the same standard on AI itself: an alert-triage prototype that cannot close an alert without passing checks a person can read, retrieval over detection content that is tested like a security product, and detection rules for AI coding agents being turned against the machine they run on.

Across all of it I try to hold one standard: **separate what the telemetry proves from what it can't show, and say which is which.** "No evidence of exfiltration" and "no visibility into exfiltration" are different findings, and only one of them lets you close an incident.

- 🎓 **Education:** M.S. Cybersecurity and Information Assurance (WGU) · BBA in Management, University of Hawaiʻi at Mānoa (Shidler College of Business)
- 🛡️ **Certifications:** CompTIA CySA+, PenTest+, Security+ · ISC2 CC · Google Cybersecurity
- 🔎 **Focus areas:** threat hunting, incident response, detection engineering, digital forensics, vulnerability management, AI and agent security
- 🛠️ **Side project:** building **Rosterborn**, a fantasy football app, with heavy AI assistance and mild stubbornness
- 🏃 **Outside of work:** running, volleyball, and taking fantasy football more seriously than is defensible. Vibe coding is the hobby now — mostly a retired gamer these days.

---

## 🚨 Threat Hunting and Incident Response

| Project | What it shows |
|---|---|
| **[Broken Guardrail: Chatbot Abuse to Domain Controller](https://github.com/kekoag6/Threat-Hunt-Broken-Guardrail-Fexler)** | A hijacked Azure admin session ran commands on the server hosting a staff support chatbot, then reached the domain controller. The chatbot was tricked into two password resets by **made-up ticket numbers**, because its guardrail checked only the format. The larger flaw was outside the AI: a service account password in the source code let the intruder skip the chatbot entirely. **28 alerts fired and none were triaged at the time**, so the report assesses each type, clears four as false alarms, and finds a password-reset rule that runs every four hours but looks back only two. Kerberoasting is reported as attempted and blocked, not achieved; data as staged, with its transfer not observed but not ruled out. Five proposed KQL detections and ten evidence queries. |
| **[SILKLOOM: Flowise Takeover to Client Data Exposure](https://github.com/kekoag6/Threat-Hunt-SILKLOOM-Larkfield)** | A password-reset takeover of self-hosted Flowise (CVE-2025-58434), code execution through its CustomMCP flaw (CVE-2025-59528), a root credential decrypt, a stolen storage account key and an SSH pivot to the client database host — rebuilt from Linux Sysmon, Postgres and Azure storage logs. **55 client documents read in 5.8 seconds**, and a table dump created on disk whose departure no log records, so it is reported as *created: Established, transferred: Not shown*. Every claim is rated Established, Inferred or Not shown; three of my own conclusions were reversed, including a "persistence" callback that was really a second exploitation after a service restart. Four detection rules run against the data, each with its hit count. |
| **[QUARTZFANG: AI-Orchestrated Intrusion](https://github.com/kekoag6/Threat-Hunt-QUARTZFANG-SemiCrest)** | An operator-guided AI agent run against a semiconductor company, rebuilt from raw Sentinel telemetry — SSRF through a document preview, reverse shell, credentials in a config file, then staging, encryption and an attempted upload. The agent's own activity log claimed it had extracted admin secrets, certificates and keys; the admin platform logged **403 Forbidden**. Every claim it made had to be checked against the records of the system it touched. 9 findings, 45 KQL queries, and a first answer I got wrong and retracted — a 07:46 database burst that matched the pattern but had no recorded source. |
| **[PHP2Shell: Hartwell Web Server Compromise](https://github.com/kekoag6/Threat-Hunt-PHP2Shell-Hartwell)** | An unauthenticated PHP `session.upload_progress` exploit into a webshell driven by a custom HTTP header, ROT13-then-base64 encoded — a channel that never appears in the Apache access log at all. The attacker ran `auditctl -D` and `systemctl stop sysmon`; a zero-filled per-minute series shows Sysmon logging **45–286 events every minute straight through the attempt**, so it is recorded as evasion attempted and failed, not evasion achieved. A `root` cleanup at 13:52 then reframed everything after it as a reinstall — audit put the implant's real install **nearly ten hours earlier**, at 04:36. 9 findings across 6 telemetry sources, and the ransom note's encryption claim left where it belongs: unverified. |
| **[Harborlight: Ransomware Reconstruction](https://github.com/kekoag6/Threat-Hunt-Harborlight-Dental)** | A three-host ransomware intrusion rebuilt from a single Sentinel table with no alerts, no EDR storyline, and no prior timeline — archive to mounted ISO to `rundll32`, UAC bypass, LSASS, `ntdsutil`, `rclone` renamed `MsMpEng.exe` to MEGA, then Akira. 14 findings with the 21 KQL queries behind them. Log clearing reached **16 channels on all three hosts, including Sysmon's own**, through three mechanisms separable by command-line spelling alone — and C2 was still live **6h 36m after the encryption stopped**. Two corrections stay in the report: the exercise's credited initial-access answer is contradicted by its own timestamps, and two of my own findings were retracted after re-querying. |
| **[TideGlass: AI Agent Intrusion Investigation](https://github.com/kekoag6/Threat-Hunting-Scenario-TideGlass)** | Traced an AI-agent attack across 8 log sources in Microsoft Sentinel, from exploit to AWS credential theft, lateral movement, and exfiltration of 2.8M customer records — 36 minutes from exploit to exfiltration, inside a 52-minute agent session. 28 findings with the 58 KQL queries behind them, MITRE ATT&CK and ATLAS mapping, 8 behavior-based detections, and an explicit account of what the telemetry could not establish. |
| **[Meridian: Healthcare Host Compromise](https://github.com/kekoag6/Threat-Hunt-Meridian-Healthcare)** | Full intrusion chain on a Linux healthcare web host — 18,454-request content discovery, file disclosure to credential reuse in 57 seconds, SUID root escalation (`auid=1001`, `euid=0`), and a confirmed patient-data export. Two findings beyond the chain: the incident was never contained, and the largest evidence gap was self-inflicted — the estate's own sweep removed Sysmon 39 minutes before the attacker arrived. |
| **[MySQL Ransomware — Honeynet Investigation](https://github.com/kekoag6/Honeynet-MySQL-Ransomware-Incident)** | **Real intrusion activity** against a honeynet I built and instrumented. 12 external sources brute-forced an exposed MySQL service, enumerated every schema, issued 35 `DROP` statements, and left a Bitcoin ransom demand. Full timeline, IOC extraction with negative validation, and an explicit account of what the logs could not establish. |
| **[Cryptojacking via Spoofed Vendor Update](https://github.com/kekoag6/Incident-Response-Cryptojacking)** | Three helpdesk tickets about a slow application traced to an XMRig miner on a file server, installed through a spoofed vendor email after Defender was disabled by Group Policy. Wazuh correlation, containment, and the detection gaps that cost five hours. |

## 🔬 Digital Forensics

| Project | What it shows |
|---|---|
| **[Endpoint Forensic Triage — Defender Live Response](https://github.com/kekoag6/Endpoint-Forensic-Triage-MDE)** | Triage of a Windows 11 endpoint that surfaced an **active Tor circuit** — four established relay connections and a local SOCKS proxy, from a portable browser that left no uninstall entry. Four artifact classes corroborate it; decoded registry FILETIMEs reconstruct the download → extract → execute → connect chain to the second. |

## 📡 Detection Engineering

| Project | What it shows |
|---|---|
| **[Agent and MCP Abuse Detections](https://github.com/kekoag6/agent-abuse-detections)** | Five original rules, each in Sigma and KQL, for AI coding agents and MCP servers turned against the host they run on: an MCP server spawning a shell, an MCP client config written by something other than the client, an AI CLI started with permission-bypass flags (the Nx "s1ngularity" pattern of August 2025), an agent process reading SSH keys or cloud credentials, and an MCP server registered from a temp folder. Tested on **33 synthetic cases — 17 that must fire and 16 look-alikes that must not** (a Vite dev server spawning `cmd`, a person opening their own SSH key), with both test runners checked by breaking rules on purpose. Every behaviour cites the vendor documentation it came from. Not yet run in a live Defender or Sentinel tenant. |
| **[Detection Home Lab](https://github.com/kekoag6/detection-homelab)** | A detection-engineering lab designed for an Apple Silicon Mac: six exercises pinned to specific Atomic Red Team tests (LSASS dump, scheduled-task and cron persistence, password spray, Kerberoasting, rogue domain admin), each with Sigma and KQL detections, plus 15 custom Wazuh rules, a 51-step build guide, hash-checked installers, and a network-isolation check the exercise runners refuse to run without. **Designed and statically validated, not yet built or run** — the README says so before anything else. |
| **[Sentinel SOC Visibility Workbooks](https://github.com/kekoag6/Sentinel-SOC-Visibility-Workbooks)** | Four deployable Microsoft Sentinel workbooks turning Defender and flow telemetry into geographic triage views: inbound authentication origins, outbound C2 fan-in, exfiltration by byte volume, and allowed inbound traffic matched against threat intelligence. Commented KQL, deduplicated TI joins, companion grids for every map. |

## 🤖 AI Security Engineering

| Project | What it shows |
|---|---|
| **[triage-agents: Agent-Assisted Alert Triage](https://github.com/kekoag6/triage-agents)** | A prototype where a planner picks investigation steps, read-only workers query the logs under evidence contracts that must cite the exact rows behind each finding, and a judge proposes a verdict, all inside a policy layer that can only move an alert *toward* a human. Scored on eight held-out alert sets written by separate agents with no access to the code. Accuracy was modest (31–63% strict, reported as-is); the finding is that the policy layer **blocked all 12 cases where the local model called a malicious alert benign**, including two prompt injections that fooled the model. Containment only ever reaches an approval queue. |
| **[detection-rag: Retrieval over Detection Content](https://github.com/kekoag6/detection-rag)** | Question answering over **3,359 real documents** (SigmaHQ rules, Sentinel hunting queries, ATT&CK v20.1), built and tested like a security product. Access control is enforced at retrieval time, and tests prove a lower-clearance caller's rankings are byte-identical to a corpus without the restricted notes. A hash-chained audit log, injection quarantine at ingest, citation checks, and a security suite run against a deliberately obedient model, with every defence shown failing when it is switched off. Every metric carries a 95% interval, and the gains that didn't clear are reported as not clear. |
| **[Security Lab Console](https://github.com/kekoag6/security-lab-console)** | One interface over the projects above, with a static demo that opens straight from the file: a KQL hunting console over synthetic log tables, a Wireshark-style packet reader, Windows Security and Sysmon event walkthroughs, an incident case tool that exports a report with SHA-256 over every preserved log row, and an ATT&CK coverage matrix. Its RAG pages run detection-rag's real security tests at build time and turn red on a failure instead of showing a hard-coded pass. All data is synthetic. |

## ⚠️ Vulnerability Management and Hardening

| Project | What it shows |
|---|---|
| **[Risk-Based Vulnerability Management Program](https://github.com/kekoag6/Vulnerability-Management-Program)** | A full scan → prioritize → remediate → verify cycle. Six remediation rounds took a Windows host from **2 Critical / 8 High / 12 Medium / 1 Low to 0 / 0 / 2 / 1** — 23 actionable findings down to 3, an 87% reduction — with the three remaining risks formally accepted and documented rather than suppressed. Ships the remediations as idempotent PowerShell, each script carrying the Tenable plugin ID it clears so the automation reconciles against the scan evidence. Includes API-driven Linux scanning. |
| **[Windows 11 DISA STIG Remediation](https://github.com/kekoag6/Windows-11-STIG-Remediation)** | Ten idempotent, self-validating PowerShell scripts remediating Windows 11 STIG controls — three CAT I, plus Azure Trusted Launch with Secure Boot and vTPM. Each documents both the registry and Group Policy path and reads the value back to confirm it landed. Ships with a read-only compliance checker covering all ten. |

## 📋 Governance, Risk, and Compliance

| Project | What it shows |
|---|---|
| **[Security Control Gap Assessments](https://github.com/kekoag6/Security-Control-Gap-Assessments)** | Three assessments across healthcare, retail, and federal-contractor cloud migration. NIST SP 800-53 control ratings with the reasoning behind why two controls in the same family rate differently, PCI DSS and GDPR mapped to shared controls, and cloud security planning under an active audit deadline. |

---

## 🧰 Toolkit

<p>
  <img src="https://img.shields.io/badge/Microsoft%20Sentinel-0078D4?style=flat-square" alt="Microsoft Sentinel" />
  <img src="https://img.shields.io/badge/Defender%20for%20Endpoint-0078D4?style=flat-square" alt="Microsoft Defender for Endpoint" />
  <img src="https://img.shields.io/badge/KQL-0078D4?style=flat-square" alt="KQL" />
  <img src="https://img.shields.io/badge/Sigma-4B5563?style=flat-square" alt="Sigma" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square" alt="Azure" />
  <img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square" alt="AWS" />
  <img src="https://img.shields.io/badge/Tenable-00A5B5?style=flat-square" alt="Tenable" />
  <img src="https://img.shields.io/badge/Wazuh-005C8A?style=flat-square" alt="Wazuh" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=flat-square" alt="MITRE ATT&CK" />
  <img src="https://img.shields.io/badge/MITRE%20ATLAS-C8102E?style=flat-square" alt="MITRE ATLAS" />
  <img src="https://img.shields.io/badge/DISA%20STIGs-4B5563?style=flat-square" alt="DISA STIGs" />
  <img src="https://img.shields.io/badge/NIST%20SP%20800--53-4B5563?style=flat-square" alt="NIST SP 800-53" />
</p>

---

<details>
<summary><b>🏅 Certifications</b></summary>
<br>

| Certification | Issuer | Year |
|---|---|---|
| CySA+ | CompTIA | 2026 |
| PenTest+ | CompTIA | 2026 |
| Certified in Cybersecurity (CC) | ISC2 | 2026 |
| Security+ | CompTIA | 2025 |
| Google Cybersecurity Certificate | Google | 2025 |
| Google Project Management Certificate | Google | 2024 |

</details>

<details>
<summary><b>🗂️ Other repositories</b></summary>
<br>

| Repository | Contents |
|---|---|
| **[cyber-projects](https://github.com/kekoag6/cyber-projects)** | Original submission reference for the STIG remediation scripts. Documented in full at [Windows-11-STIG-Remediation](https://github.com/kekoag6/Windows-11-STIG-Remediation). |

</details>

<div align="center">

**📫 Always happy to talk shop about detection engineering and incident response.**<br>
<a href="https://www.linkedin.com/in/kekoagiron/">Connect on LinkedIn</a>

</div>
