Mediroza General Hospital – Penetration Testing Assessment

![Security Assessment](https://img.shields.io/badge/Project-Security%20Assessment-blue)
![Assessment Type](https://img.shields.io/badge/Assessment-Static%20Review-orange)
![Status](https://img.shields.io/badge/Status-Preliminary-yellow)
![Focus](https://img.shields.io/badge/Focus-Database%20Backup%20Security-informational)

Project Overview
This project documents a preliminary security assessment of a SQL database backup supplied for Mediroza General Hospital. The review focuses on the security and privacy risks that can be identified from the backup contents and its embedded technical metadata.
Important: This is a static review of a supplied SQL backup. It is not evidence of a live network penetration test, successful access to a production system, or exploitation of a vulnerability in a running hospital environment.
Objectives
Review the supplied SQL backup for sensitive information exposure.
Identify technical details disclosed by the backup.
Record preliminary security findings and qualitative risk levels.
Recommend practical controls to reduce exposure.
Identify areas that require a separately authorised live security assessment.
Scope and Methodology
In scope
Static inspection of the supplied SQL backup.
Review of database table structures and records relevant to employee and shareholder information.
Review of embedded database and backup metadata.
Preliminary assessment of confidentiality, access, retention, and handling risks.
Methodology
Identify the backup file and its embedded metadata.
Review the SQL structure and relevant records.
Identify sensitive data categories and technical disclosures.
Assign preliminary qualitative risk ratings.
Develop remediation recommendations and note validation requirements.
Out of scope / not tested
The supplied backup does not establish whether any of the following conditions exist. They were not tested as part of this static review:
SQL injection against a live application.
Authentication bypass or weak-password exploitation.
Privilege escalation.
Public exposure of a live database or backup location.
Production encryption configuration.
Current patch levels or network segmentation.
Access to or compromise of patient medical records.
Key Findings
ID	Finding	Preliminary severity	Summary
F-01	Sensitive information in SQL backup	High	The supplied backup contains employee and shareholder information. The report records 30 staff entries and 10 shareholder entries.
F-02	Technical metadata disclosure	Medium	The backup reveals technical details including the database name `mediroza_hr`, a `localhost` host field, backup module `Mediroza CMS 1.4.2`, and a 2019 backup timestamp.
F-03	Backup age and retention require validation	Medium – validation required	The backup header is dated 27 August 2019. Its age alone does not prove a retention-policy breach or that the file is still retained; current storage and disposal practices must be verified.
> Risk ratings are preliminary qualitative assessments based on the supplied backup. They are not CVSS scores and do not establish that a system was compromised.
Recommendations and Remediation
Inventory backups: Identify all copies of the SQL backup, their owners, storage locations, and access permissions.
Restrict access: Limit backup access to authorised personnel using least-privilege permissions and multi-factor authentication where supported.
Encrypt backups: Encrypt backups at rest and in transit. Store encryption keys separately from the backup files.
Secure transfers: Use approved secure transfer methods and avoid sending unencrypted database backups through public or personal channels.
Apply retention rules: Establish and enforce a documented retention and secure-disposal schedule, subject to legal and operational requirements.
Review logs: Check available access and transfer logs for unauthorised access or unusual activity.
Minimise data: Remove fields that are not necessary for the backup's intended purpose, where operationally and legally appropriate.
Validate production controls: Review current application, database, network, patching, authentication, and encryption configurations.
Test recovery: Perform a controlled backup restoration test and document the results.
Plan an authorised live assessment: If required, agree written authorisation, systems, test windows, exclusions, safety controls, and reporting requirements before conducting live testing.
Tools and Technologies
SQL backup file (`.sql`)
Static/manual database review
GitHub for project documentation and version control
Only list additional tools if they were actually used during the assessment.
Evidence Handling and Privacy
The original SQL backup may contain personally identifiable and confidential information. Do not upload the original database backup, unredacted records, national identification numbers, personal phone numbers, or private email addresses to this public repository.
Use only sanitised evidence, redacted screenshots, and non-sensitive notes. Ensure that any evidence shared publicly is authorised for disclosure.
Suggested Repository Structure
```text
Mediroza-Penetration-Testing/
├── README.md
├── Report/
│   └── Mediroza_General_Hospital_Penetration_Testing_Report.docx
├── Evidence/
│   └── evidence-notes.md
└── Remediation/
    └── security-recommendations.md
```
The report and evidence files should be reviewed and sanitised before being committed to a public repository.
Learning Outcomes
Practised reviewing a SQL backup for sensitive data exposure.
Learned to distinguish static evidence from claims that require live testing.
Documented findings using severity, impact, and remediation.
Considered secure backup storage, access control, encryption, and retention.
Practised presenting security work in a structured GitHub portfolio.
Conclusion
The supplied backup demonstrates why database backups must be treated as sensitive assets. The most important immediate action is to confirm where all copies are stored, who can access them, and whether appropriate encryption, retention, and disposal controls are in place. Further conclusions about the live hospital environment require an authorised assessment using current system evidence.
Disclaimer
This project is intended for educational and portfolio documentation. The assessment is limited to the supplied SQL backup and does not claim unauthorised access, live exploitation, or compromise of Mediroza General Hospital. Any further testing must be performed only with explicit written authorisation.
---
Author: Mojetoluwa Ojo  
GitHub: @Mcjay007
