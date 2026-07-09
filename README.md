# 🛡️ Phishing Simulation Governance Framework
### Secure Finance Bank (SFB) — Enterprise Security Policy Suite

![Policy Count](https://img.shields.io/badge/Policies-4-blue)
![Frameworks](https://img.shields.io/badge/Frameworks-PIPEDA%20%7C%20NIST%20%7C%20ISO%2027001%20%7C%20FFIEC%20%7C%20GLBA-green)
![Institution](https://img.shields.io/badge/Ontario%20Tech%20University-FBIT-red)
---

## 📌 Overview

This project develops a complete enterprise governance framework for phishing simulation and employee security awareness programs, designed for **Secure Finance Bank (SFB)** — a fictional financial institution used as the operational model for this work.

Phishing remains the most prevalent initial attack vector in organizational breaches globally. The **Verizon 2024 DBIR** reports that over **68% of breaches** involved a human element. For financial institutions specifically, the average cost of a data breach reaches **USD $5.97 million** (IBM, 2024) — yet a single successful spear phishing attack on an employee with wire transfer authority can trigger losses of that scale.

Rather than treating phishing simulation as a purely technical control, this project approaches it as a **governance and compliance challenge**: how do you run an effective, ethically sound, legally compliant simulation program that actually reduces employee susceptibility — without creating a culture of surveillance and fear?

The answer is a suite of four formal, standalone security policies that together govern the full lifecycle of a phishing simulation program.

---
---

## 📋 The Four Policies

### `SFB-PST-001` — Phishing Simulation Authorization and Approval Policy

> Establishes a formal Campaign Authorization Request (CAR) process that every phishing simulation must go through before deployment.

**Key provisions:**
- Two-tier approval system — Standard (CISO only, 5 days) and Enhanced (CISO + Legal & Compliance, 10 days) based on campaign risk level
- Defined list of **prohibited scenarios** — fake layoffs, impersonation of OSFI/FINTRAC/CRA, campaigns targeting employees on medical leave
- Minimum 4 organization-wide campaigns per year, spaced at least 6 weeks apart
- Mandatory Campaign Debrief Report within 10 business days of campaign end

---

### `SFB-PST-002` — Employee Notification and Disclosure Policy for Phishing Simulations

> Defines what employees are told about phishing simulations, when, and in what format — balancing simulation integrity with employee rights under Canadian privacy and employment law.

**Key provisions:**
- **No-Notice Policy (default):** Employees are not told timing, content, or targeting of specific campaigns — preserves behavioural validity of the simulation
- **General Program Disclosure (mandatory):** All employees informed at onboarding that simulations are conducted periodically — satisfies PIPEDA transparency requirements
- **Consent-Based Exception:** Employees with documented medical/psychological conditions may receive 7-day advance general notice, managed confidentially by HR and CISO
- Immediate non-skippable debrief screen displayed to any employee who interacts with a simulated phishing email

---

### `SFB-PST-003` — Simulation Data Handling and Click-Tracking Privacy Policy

> Governs the collection, storage, access, retention, and disposal of employee click-tracking data — treating it as personal information under PIPEDA.

**Key provisions:**
- **Data minimization:** Only click events, credential submissions, and reporting actions captured — no keystrokes, browsing behaviour, or device-level data
- **Encryption standards:** AES-256 at rest, TLS 1.2+ in transit
- **RBAC access controls:** Individual records accessible only to CISO, designated IT Security team members, and employee's direct manager (training assignment notification only — no scenario details)
- **Prohibition on punitive use:** Simulation results cannot be used in performance reviews, promotions, ratings, or compensation decisions
- **Retention:** Individual records — 24 months then cryptographic erasure; Aggregate reports — 5 years for compliance audit purposes
- Employees retain PIPEDA access rights to their own simulation records

---

### `SFB-PST-004` — Phishing Simulation Remediation and Employee Retraining Policy

> Establishes a consistent, fair, non-punitive remediation framework for employees who fail a phishing simulation — treating susceptibility as a systemic organizational challenge, not a personal failing.

**Key provisions:**
- Targeted remedial training assigned within **48 hours** of failure, specific to the phishing technique category — not generic awareness training
- 15–30 minute modules with completion quiz requiring **80% pass grade**; **14-day completion deadline**
- Structured escalation timeline: Day 14 (auto-reminder) → Day 21 (CISO contacts manager) → Day 30 (HR involvement, possible access restriction) → Day 45 (formal disciplinary action)
- **Repeat Offender Track** (3+ failures in 12 months): Enhanced remediation — not punishment — including consecutive targeted modules, confidential one-on-one IT Security meetings, and monthly CISO review for 6 months
- Quarterly effectiveness metrics reported to CISO in aggregate only

---

## 🗺️ Regulatory Frameworks Covered

| Framework | Application in This Project |
|---|---|
| **PIPEDA** | Employee click-tracking data classified as personal information; governs collection, consent, transparency, access rights, and retention |
| **Ontario FIPPA** | Employee data access and correction rights |
| **NIST SP 800-50 Rev. 1 (2024)** | Structured security awareness programs with measurable, documented outcomes |
| **NIST SP 800-53 Rev. 5 (AT-2, AT-3)** | Awareness and training controls; documented remediation of identified gaps |
| **ISO/IEC 27001:2022** | Annex A Control 6.3 (awareness activities); Clause 6.1.2 & Control 8.24 (information security controls for personal data) |
| **FFIEC Cybersecurity Assessment Tool** | Continuous, measurable employee security awareness programs under management oversight |
| **GLBA Safeguards Rule** | Training of all financial institution staff; human-layer security controls required |
| **PCI-DSS v4.0** | Access control and audit logging for sensitive system access |

---

## 🎯 Key Design Principles

**1. Non-punitive by design**
Simulation failures are learning opportunities, not disciplinary events. Punitive simulation cultures suppress real-world threat reporting — employees who fear consequences for clicking a simulated email are less likely to report an actual phishing attempt.

**2. Privacy as a first-class concern**
Click-tracking data is treated with the same rigor as customer financial data under this framework — the correct approach under PIPEDA, and not standard practice in most organizations.

**3. Financial sector regulatory coverage**
Designed specifically for a financial institution context, where FFIEC, GLBA, and PIPEDA create overlapping compliance obligations that a generic policy suite would not address.

**4. Standalone, independently versioned policies**
Each policy has its own Policy ID, version, effective date, review date, policy owner, and regulatory alignment section — allowing individual policies to be updated independently when regulations change.

---

## 🛠️ Technologies & Platforms Referenced

| Category | Tools / Platforms |
|---|---|
| Phishing Simulation | KnowBe4, Microsoft Defender for Office 365 Attack Simulation Training |
| Integrations | SIEM, HRIS, LMS |
| Data Security | AES-256 (at rest), TLS 1.2+ (in transit), MFA-enabled VPN |
| Access Control | Role-Based Access Control (RBAC) with quarterly audits |

---

## 📚 References

1. European Union Agency for Cybersecurity. (2024). *ENISA threat landscape 2024.* https://www.enisa.europa.eu/publications/enisa-threat-landscape-2024
2. IBM Security. (2024). *Cost of a data breach report 2024.* https://www.ibm.com/reports/data-breach
3. International Organization for Standardization. (2022). *ISO/IEC 27001:2022.* https://www.iso.org/standard/82875.html
4. KnowBe4. (2023). *KnowBe4's 2023 phishing by industry benchmarking report.* https://blog.knowbe4.com/knowbe4-2023-phishing-by-industry-benchmarking-report
5. National Institute of Standards and Technology. (2020). *NIST SP 800-53 Rev. 5.* https://doi.org/10.6028/NIST.SP.800-53r5
6. National Institute of Standards and Technology. (2024). *NIST SP 800-50 Rev. 1.* https://doi.org/10.6028/NIST.SP.800-50r1
7. Office of the Privacy Commissioner of Canada. (2019). *PIPEDA in brief.* https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/
8. Proofpoint. (2024). *State of the phish 2024.* https://www.proofpoint.com/us/resources/threat-reports/state-of-phish
9. Verizon. (2024). *2024 data breach investigations report.* https://www.verizon.com/business/resources/reports/dbir/
10. Wash, R., & Cooper, M. M. (2018). Who provides phishing training? *Journal of Cybersecurity Education, Research and Practice, 2018*(1), Article 6. https://digitalcommons.kennesaw.edu/jcerp/vol2018/iss1/6

---


*All policies in this repository were developed for academic purposes as part of a Master of Information Technology Security (MITS) program. Secure Finance Bank is a fictional organization created solely for this project.*
