<div align="center">

#  Security Research & Vulnerability Write-ups

![Focus](https://img.shields.io/badge/Focus-Web%20%26%20API%20Security-0A66C2?style=for-the-badge&logo=hackthebox&logoColor=white)
![OWASP](https://img.shields.io/badge/Standard-OWASP%20Top%2010-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Bug Bounty](https://img.shields.io/badge/Platform-HackerOne-494649?style=for-the-badge&logo=hackerone&logoColor=white)
![Status](https://img.shields.io/badge/Writeups-Sanitized%20%2F%20Redacted-2EA44F?style=for-the-badge&logo=shield&logoColor=white)

**A curated collection of sanitized vulnerability case studies, root cause analyses, and remediation notes from bug bounty research and security labs.**

</div>

---

##  About This Repository

This repository documents real-world vulnerability patterns discovered during responsible security testing, alongside structured technical breakdowns covering **exploitation methodology**, **backend root cause**, and **defensive remediation**.

> ** Responsible Disclosure Notice:**  
> All case studies published here have been strictly **sanitized and redacted** (target names, domains, internal API paths, and identifiers removed) in compliance with responsible disclosure policies and program guidelines.

---

##  Vulnerability Case Studies

###  Web & API Security
| # | Case Study | Vulnerability Class | OWASP Category | Status |
| :-: | :--- | :--- | :--- | :--- |
| 01 | [IDOR on User Profile API Endpoint](./web-security/idor-user-profile-api.md) | `IDOR` / `BOLA` | API1:2023 Broken Object Level Authorization | Duplicate (Valid Issue) |
| 02 | [Stored XSS via SVG File Upload](./web-security/stored-xss-svg-upload.md) | `Stored XSS` | A03:2021 Injection | Duplicate (Valid Issue) |
| 03 | [Exposed Administrative Database Interface (phpMyAdmin)](./web-security/exposed-phpmyadmin-interface.md) | `Security Misconfiguration` | A05:2021 Security Misconfiguration | Resolved |

---

##  Core Arsenal & Testing Stack

<div align="left">

![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-00549E?style=flat-square&logo=owasp&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=flat-square&logo=linux&logoColor=white)
![Gobuster](https://img.shields.io/badge/Gobuster-24292F?style=flat-square&logo=gnubash&logoColor=white)
![Foundry](https://img.shields.io/badge/Foundry-1E1E1E?style=flat-square&logo=ethereum&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

##  Methodology & Documentation Structure

Every write-up in this repository follows a consistent engineering-oriented structure:

1. **Overview & Impact** — Vulnerability classification, affected component pattern, and business/security risk.
2. **Technical Analysis** — Step-by-step HTTP request/response flow and reproduction logic.
3. **Root Cause Analysis** — Underlying flaw in authentication, authorization, or input/output handling.
4. **Remediation** — Actionable code-level and architectural fixes to prevent recurrence.

---

