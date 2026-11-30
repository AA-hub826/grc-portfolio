# Incident Response, Resilience and Privacy Programme: Digital Payments Case Study

> Note: This is a group training case study completed as part of a GRC course. The organisation and scenario are fictional.

# Scenario
A fast-growing digital payments company processes about 150,000 transactions a day (around ₦2.5 billion), serving roughly 600,000 customers and 9,000 merchants. It is regulated by the Central Bank of Nigeria (CBN) and handles personal data under the Nigeria Data Protection Act 2023 (NDPA). A four-person security team covers business hours only, while the platform runs 24/7.

Last week a customer support employee clicked a phishing link and exposed their credentials. This led to suspicious account activity, possible unauthorised access to customer information and disruption to payment services. The company had no formal Incident Response (IR), Business Continuity (BCP) or Disaster Recovery (DR) plan, and its evidence handling and privacy documentation were inadequate.

# My role
(Add one honest line on what you personally worked on.)

# What we delivered
1. Incident Response Plan: 11 defined roles, a RACI matrix, four severity levels (SEV-1 to SEV-4) with response times and escalation triggers, a 7-phase lifecycle, evidence handling and chain of custody rules, a regulatory notification matrix, decision rules for judgement calls, and post-incident metrics
2. Three playbooks: phishing and credential compromise, ransomware, and personal data breach
3. Business Impact Analysis: financial baseline, impact ratings at 1, 4, 8 and 24 hours, tiered recovery targets, and a dependency and single-point-of-failure review
4. Business Continuity Plan: activation criteria, governance, continuity strategies per essential service, technical disaster recovery requirements, a 10-step recovery sequence and a testing schedule
5. Crisis Communication Plan: principles, crisis team and channels, an audience and message matrix, an approval workflow, seven message templates and a support handling guide
6. Data Protection Impact Assessment (draft) for customer onboarding and KYC: processing description, lawful basis, consultation, 10 scored risks, mitigation measures with owners and timelines, and a sign-off table
7. Implementation roadmap (0 to 14 days up to 12 months), KPIs, and appendices (emergency contact sheet, incident log template, standards and references)

# Key design decisions
- The current phishing incident is classified at minimum SEV-2 until the scope of data access is confirmed
- Ransomware defaults to SEV-1, and data exfiltration is assumed until disproved
- No ransom payment without Board approval, legal advice, sanctions checks and law enforcement consultation
- Notify on "what we know, what we are doing, what we do not yet know" instead of waiting for certainty
- Evidence is preserved before remediation where safe, using forensic copies, hashes and chain of custody
- The 72-hour NDPC notification clock starts when the organisation becomes aware of a breach
- Communications follow a no-blame principle, including for the staff member who clicked the phishing link

# Recovery targets
| Activity | MTPD | RTO | RPO |
| Payment processing and merchant gateway | 4 hours | 1 hour | 5 minutes |
| Settlement with partner banks | Before next 10:00 cut-off | 2 hours | 0 (no loss of settled transactions) |

# DPIA highlights
- The two highest risks are unauthorised access to KYC data through compromised staff credentials (score 20) and excessive internal access by support agents (score 16)
- Priority mitigations: phishing-resistant MFA, role-based access with masked ID fields, just-in-time access with logging, 24/7 monitoring through MDR, encryption and immutable backups
- Residual risk is assessed as Medium and acceptable after the priority mitigations, subject to DPO approval
- If the 30-day measures are not delivered, the DPO should consult the NDPC before continuing high-risk processing

# Key findings
- Customer support agents (40) could view full customer profiles, including KYC data, with no role-based restrictions or session monitoring
- Multi-factor authentication was not enforced on all staff accounts
- Security monitoring runs in business hours only, so overnight attacks go unnoticed
- Backups existed but no restore or failover tests had been performed
- The 10:00 settlement cut-off means an overnight incident has a disproportionate impact
- Facial images used for identity verification are likely biometric, which the NDPA treats as sensitive personal data

# Key recommendations
- Approve the IR Plan immediately and appoint an Incident Commander, a Privacy Lead and a Communications Lead
- Close the 24/7 monitoring gap with an on-call rota now and an MDR service within 60 days
- Adopt the recovery targets above, with a manual fallback for the 10:00 settlement cut-off
- Use immutable, offline, cross-region backups with quarterly restore tests
- Complete and approve the DPIA before further changes to KYC processing
- Test everything: tabletop exercise within 30 days, phishing simulation within 60 days, failover test within 90 days

# KPIs
Mean time to detect under 1 hour and mean time to contain under 4 hours for SEV-1 and SEV-2 | 100% on-time regulatory notifications | phishing click rate below 5% within 6 months | 100% MFA coverage

# Frameworks and standards
ISO/IEC 27001 | ISO/IEC 27035 | ISO 22301 | ISO/IEC 29134 | NIST SP 800-61 | NIST Cybersecurity Framework | NDPA 2023 | CBN requirements | PCI DSS

## Document
[View the full report](Incident-Response-Resilience-Privacy-Report.pdf)
