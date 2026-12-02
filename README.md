# Cybersecurity Fellowship Lab Portfolio

Eleven weeks of hands-on offensive and defensive security work, completed during The
Knowledge House Innovation Fellowship. Each week is a self-contained lab with its own
findings, tooling, and written report.

## Problem

Security skills are usually claimed rather than demonstrated. This repository is the
evidence: reconnaissance, exploitation, incident response, forensics, and detection
engineering, each performed against a lab environment and documented as a reviewer
would expect to receive it in the field.

## Approach

Labs progress deliberately from reconnaissance to defense:

| Weeks | Focus | Representative work |
|---|---|---|
| 01–02 | Threat hunting, network fundamentals | Host discovery, threat-IP triage, hardening script, subnet design, protocol audit |
| 03 | Security tooling in Python | Brute-force detector, port scanner, system auditor, automated IR script |
| 04 | Containerization | Docker Compose deployment, isolated sandbox analysis |
| 05–06 | Consolidation | Practical exam, readiness assessment |
| 07 | Perimeter assessment | Nmap enumeration, threat profile, prioritized remediation plan |
| 08 | Privilege escalation | Escalation path mapping, exploit verification with evidence capture |
| 09 | Web application testing | SQL injection, XSS payload development, API audit, lateral movement and pivoting |
| 10 | Incident response & forensics | Attack timeline reconstruction, evidence collection log, forensic findings |
| 11 | Detection engineering | Custom IDS rules, EDR policy, firewall configuration |

## Tools & Technologies

Nmap · Python (socket, subprocess, json) · Bash · Docker & Docker Compose · Linux
hardening · Snort-style IDS rules · EDR policy configuration · iptables · SIEM log
analysis

## Results

- **Full attack lifecycle covered** — reconnaissance through exploitation, then
  detection and response against the same techniques
- **Working tooling, not just notes** — the Python utilities in `week-03/` run
  standalone; the IDS rules and firewall config in `week-11/` are deployable artifacts
- **Formal reporting throughout** — assessments are written as client-facing
  deliverables with findings, severity, and remediation, not as lab logs

## Project Evidence

Every week folder contains its own report. The strongest starting points:

- [`week-07/Perimeter_Assessment.md`](week-07/Perimeter_Assessment.md) — external
  assessment with threat profile and [remediation plan](week-07/remediation_plan.md)
- [`week-09/OmniPortal_Assessment.md`](week-09/OmniPortal_Assessment.md) — web
  application penetration test (SQLi, XSS, API)
- [`week-10/Incident_Response_Report.md`](week-10/Incident_Response_Report.md) —
  IR investigation with [attack timeline](week-10/attack_timeline.csv) and
  [forensic findings](week-10/forensic_findings.md)
- [`week-11/Operation_Fortress_Report.md`](week-11/Operation_Fortress_Report.md) —
  defensive build-out with [custom IDS rules](week-11/custom_ids.rules) and
  [EDR policy](week-11/edr_policy.xml)
- [`week-08/exploit_verification.png`](week-08/exploit_verification.png) — captured
  proof of successful privilege escalation

## Individual Contribution

All work in this repository is my own, completed individually.

## Repository Structure

Labs are organized by week (`week-01/` through `week-11/`). Each folder contains the
deliverable report, supporting artifacts (scans, logs, scripts, configs), and a
`notes.md` with working notes taken during the lab.

## Automation Portfolio

Alongside the security labs, I build workflow automations with Make.com for small teams: invoice reminders, donor thank-you drafts, and other tasks a team does by hand every week. Each build keeps a person in charge of anything that goes out the door, and is tested on made-up data first.

Live page: https://juniordafuture.github.io/cybersecurity-portfolio/automation/

Source and write-ups: [automation/](automation/)
