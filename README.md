Phishing Simulation Governance Framework

Overview

This project develops a complete enterprise governance framework for phishing simulation and employee security awareness programs, designed for Secure Finance Bank (SFB) — a fictional financial institution used as the operational model for this work.

The framework addresses a real and well-documented problem: phishing remains the most prevalent initial attack vector in organizational breaches globally, with the Verizon 2024 DBIR reporting that over 68% of breaches involved a human element. For financial institutions specifically, the consequences of a successful phishing attack — unauthorized account access, fraudulent wire transfers, regulatory fines, and reputational damage — can reach an average of USD $5.97 million per incident (IBM Cost of a Data Breach Report, 2024).

Rather than treating phishing simulation as a purely technical control, this project approaches it as a governance and compliance challenge: how do you run an effective, ethically sound, legally compliant simulation program that actually reduces employee susceptibility without creating a culture of surveillance and fear?

The answer is a set of four formal, standalone security policies that together cover the full lifecycle of a phishing simulation program — from campaign authorization through remediation.


Repository Structure

phishing-simulation-governance-framework/
│
├── README.md
├── policies/
│   ├── SFB-PST-001-Authorization-and-Approval-Policy.pdf
│   ├── SFB-PST-002-Employee-Notification-and-Disclosure-Policy.pdf
│   ├── SFB-PST-003-Data-Handling-and-Click-Tracking-Privacy-Policy.pdf
│   └── SFB-PST-004-Remediation-and-Employee-Retraining-Policy.pdf
└── full-report/
    └── MITS5600G-FinalProject-Group18.pdf


The Four Policies

Policy 1 — Phishing Simulation Authorization and Approval Policy (SFB-PST-001)

Purpose: Establishes a formal Campaign Authorization Request (CAR) process that every phishing simulation must go through before deployment.

Key design decisions:


Two-tier approval system: Standard Approval (CISO sign-off only, within 5 business days) for routine campaigns; Enhanced Approval (CISO + Legal & Compliance, within 10 business days) for spear phishing campaigns, campaigns impersonating internal Bank entities, or campaigns involving new vendors
Explicit list of prohibited scenarios — simulations exploiting emotionally sensitive circumstances (fake layoffs, terminations, family emergencies), impersonation of Canadian regulators (OSFI, FINTRAC, CRA), campaigns targeting employees on medical or compassionate leave
Mandatory Campaign Debrief Report within 10 business days of campaign end, reported annually in aggregate to the Board Risk Committee
Minimum 4 organization-wide campaigns per calendar year, spaced at least 6 weeks apart


Regulatory alignment: PIPEDA, NIST SP 800-50, FFIEC Cybersecurity Assessment Tool, ISO/IEC 27001:2022 (Annex A, Control 6.3), GLBA Safeguards Rule


Policy 2 — Employee Notification and Disclosure Policy (SFB-PST-002)

Purpose: Defines what employees are told about phishing simulations, when, and in what format — balancing simulation integrity with employee rights under Canadian privacy and employment law.

Key design decisions:


No-Notice Policy (default): Employees are not told the timing, content, or targeting of specific campaigns before deployment — this preserves the behavioural validity of the simulation
General Program Disclosure (mandatory baseline): All employees are informed at onboarding that the Bank runs phishing simulations periodically, without revealing campaign specifics — this satisfies PIPEDA's requirement for transparency about personal data collection
Consent-Based Disclosure Exception: Employees with documented medical or psychological conditions may be added to an Advance Notice List, receiving general notice 7 calendar days before any campaign they are included in — managed confidentially by HR and CISO only
Immediate post-interaction disclosure: when an employee interacts with a simulated phishing email, the platform displays a non-skippable debrief screen confirming it was a simulation


Regulatory alignment: PIPEDA, Ontario Employment Standards Act, NIST SP 800-50 Rev. 1 (2024), ISO/IEC 27001:2022 (Annex A, Control 6.3), FFIEC Cybersecurity Assessment Tool


Policy 3 — Simulation Data Handling and Click-Tracking Privacy Policy (SFB-PST-003)

Purpose: Governs the collection, storage, access, use, retention, and disposal of employee click-tracking data generated during phishing simulations — treating this data as personal information under PIPEDA.

Key design decisions:


Data minimization: Only click events, credential submission events, and reporting actions are captured. No keystrokes, browsing behaviour, or device-level data
Encryption standards: AES-256 at rest; TLS 1.2 or higher in transit
RBAC access controls: Individual click-tracking records accessible only to CISO, designated IT Security team members, and the employee's direct manager (for remedial training purposes only) — managers receive only an automated training ticket link, not simulation scenario details or historical records
Prohibition on punitive use: Simulation results may not be used in performance reviews, ratings, promotion decisions, or compensation — no disciplinary action for a single simulation failure
Data retention: Individual records retained for 24 months, then securely destroyed via cryptographic erasure or certified data destruction; aggregate reports retained for 5 years for compliance audit purposes
Employee rights: Employees may request access to their own simulation records and may request corrections under PIPEDA access rights


Regulatory alignment: PIPEDA, Ontario FIPPA, PCI-DSS v4.0, NIST SP 800-50, ISO/IEC 27001:2022 (Clause 6.1.2, Annex A Control 8.24), FFIEC Cybersecurity Assessment Tool


Policy 4 — Phishing Simulation Remediation and Employee Retraining Policy (SFB-PST-004)

Purpose: Establishes a consistent, fair, and non-punitive remediation framework for employees who fail a phishing simulation — treating susceptibility as a systemic organizational challenge rather than a personal failing.

Key design decisions:


Immediate post-failure debriefing: Platform displays a non-skippable debrief at the moment of failure, identifying the phishing indicators that were missed (spoofed sender domain, urgency language, suspicious URL)
Targeted remedial training: Assigned within 48 hours of confirmed failure, specific to the phishing technique category that failed (not generic awareness training) — 15-30 minute modules with a completion quiz requiring 80% to pass
14-day completion deadline with a structured escalation timeline: Day 14 (auto-reminder) → Day 21 (CISO contacts manager) → Day 30 (HR involvement, possible access restriction) → Day 45 (formal disciplinary action)
Repeat Offender Track: Employees failing 3 or more simulations in 12 months enter an enhanced remediation track — not a punishment track — including consecutive targeted modules, one-on-one IT Security meetings, and monthly CISO progress reviews for 6 months
Effectiveness measurement: Quarterly metrics reported to CISO in aggregate — repeat failure rate by phishing category, training completion rate within 14 days, 12-month susceptibility trends by department


Regulatory alignment: NIST SP 800-50 / SP 800-53 Rev. 5 (AT-2, AT-3), FFIEC Cybersecurity Assessment Tool, PIPEDA, ISO/IEC 27001:2022 (Annex A, Control 6.3), GLBA Safeguards Rule


Regulatory Frameworks Covered

FrameworkRelevance to This ProjectPIPEDA (Personal Information Protection and Electronic Documents Act)Employee click-tracking data classified as personal information; governs collection, consent, access rights, and retentionOntario FIPPAEmployee data access rightsNIST SP 800-50 Rev. 1 (2024)Building a cybersecurity and privacy learning program; structured awareness with measurable outcomesNIST SP 800-53 Rev. 5 (AT-2, AT-3)Awareness and training controls; documented remediation of gapsISO/IEC 27001:2022Annex A Control 6.3 (awareness activities respecting personnel rights); Clause 6.1.2 and Control 8.24 (information security controls for personal data)FFIEC Cybersecurity Assessment ToolFinancial institutions must maintain continuous, measurable employee security awareness programs with documented outcomesGLBA Safeguards RuleRequires training of all financial institution staff on customer information handling and human-layer security controlsPCI-DSS v4.0Access control and audit logging requirements for sensitive system access


Key Design Principles

1. Non-punitive by design
All four policies are built around the principle that simulation failures are learning opportunities, not disciplinary events. Research shows that punitive simulation cultures reduce real-world threat reporting — employees who fear consequences for clicking a simulated email are less likely to report a real phishing attempt.

2. Privacy as a first-class concern
Click-tracking data — records of which employees clicked, submitted credentials, or opened attachments — is treated with the same rigor as customer financial data under this framework. This is not standard practice in many organizations, but it is the correct approach under PIPEDA.

3. Regulatory coverage for the financial sector
The framework was designed specifically for a financial institution context, where FFIEC, GLBA, and PIPEDA create overlapping compliance obligations that a generic policy suite would not address.

4. Standalone, independently versioned policies
Each policy is structured as a self-contained document with its own Policy ID, version number, effective date, review date, policy owner, and regulatory alignment section. This allows individual policies to be updated independently when regulations change, without requiring a full framework revision.


Technologies and Tools Referenced


Phishing simulation platforms: KnowBe4, Microsoft Defender for Office 365 Attack Simulation Training
Integrations: SIEM, HRIS, LMS
Data security: AES-256 encryption at rest, TLS 1.2+ in transit, MFA-enabled VPN for platform access
Access control model: Role-Based Access Control (RBAC) with quarterly access audits



Selected References


Verizon. (2024). 2024 Data Breach Investigations Report. https://www.verizon.com/business/resources/reports/dbir/
IBM Security. (2024). Cost of a Data Breach Report 2024. https://www.ibm.com/reports/data-breach
National Institute of Standards and Technology. (2024). Building a cybersecurity and privacy learning program (NIST SP 800-50, Rev. 1). https://doi.org/10.6028/NIST.SP.800-50r1
Office of the Privacy Commissioner of Canada. (2019). PIPEDA in brief. https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/
International Organization for Standardization. (2022). ISO/IEC 27001:2022. https://www.iso.org/standard/82875.html
