# HIPAA Risk Analysis — Questionnaire Template

> **Disclaimer.** This is a structured questionnaire that exercises the dimensions OCR expects in a risk analysis under [45 CFR §164.308(a)(1)(ii)(A)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#164.308). It is **not a complete risk analysis** on its own — methodology, scoring, and final documentation must follow. NIST SP 800-30 Rev. 1 is the standard referenced framework.
>
> For Patient Protect's hosted version that scores responses and produces a unified report: [/risk-assessment](https://patient-protect.com/risk-assessment) (free, no login).

---

## Instructions

Work through each section in order. For every question, document:
- **Current state** — what's actually in place
- **Gaps** — where the current state falls short of HIPAA requirements
- **Risk rating** — high / medium / low based on likelihood × impact
- **Mitigation** — what corrective action is planned, by whom, by when

Skip nothing. The most common audit finding is a risk analysis that's "missing" a category — frequently because the practice didn't think it applied. Document explicitly even when the answer is "not applicable" and why.

---

## Section 1 — Entity Classification

1. Is your organization a **covered entity** (healthcare provider transmitting health info electronically, health plan, healthcare clearinghouse) under 45 CFR §160.103?
2. Do you also function as a **business associate** for any covered entity (e.g., providing services that involve their PHI)?
3. Are you a **hybrid entity** with both covered and non-covered components?
4. Are you subject to any of the following additional regulations?
   - 42 CFR Part 2 (substance use disorder records)
   - State privacy laws stricter than HIPAA (e.g., California CMIA, Texas HB 300, Washington biometric)
   - GDPR (if any EU-resident patients)
   - GINA (genetic information)

---

## Section 2 — ePHI Footprint

5. List every system that **creates, receives, maintains, or transmits ePHI**:
   - EHR / EMR: __________
   - Practice management software: __________
   - Patient communication tools (SMS, secure messaging, video): __________
   - Email systems: __________
   - Cloud storage: __________
   - Backup systems: __________
   - Imaging / lab integration: __________
   - Billing / clearinghouse: __________
   - Patient portal: __________
   - Mobile applications: __________
   - Other: __________

6. For each system above:
   - Where does data live (on-premise, cloud region, vendor-managed)?
   - Who has access (workforce roles, vendor staff)?
   - Is encryption at rest enabled? Algorithm?
   - Is encryption in transit enabled? Version?

7. List every **workforce member** with ePHI access by role.
8. List every **mobile device** (laptop, tablet, phone) with ePHI access. Are all encrypted?

---

## Section 3 — Vendor / Business Associate Inventory

9. List every vendor with potential PHI access. For each:
   - BAA executed? Date?
   - BAA review date (annual)?
   - Subcontractors disclosed?
   - SOC 2 Type II / HITRUST certification reviewed?

10. Are there any vendors with PHI access **without** a current BAA? Document and remediate.

---

## Section 4 — Administrative Safeguards (§164.308)

11. Who is the named Security Officer? Documented duties?
12. Who is the named Privacy Officer (or combined role)?
13. Workforce training: when last completed, by whom, role-specific content documented?
14. Sanctions policy: written and applied?
15. Information access management: how is access granted, modified, terminated?
16. Documented contingency plan (data backup, disaster recovery, emergency-mode operations)?
17. When was the contingency plan last tested?

---

## Section 5 — Physical Safeguards (§164.310)

18. Facility access controls — who has key/badge access to areas with ePHI systems?
19. Workstation security — clean-screen policy, screen locks, supervised access in public areas?
20. Device and media controls — documented disposal procedure (NIST SP 800-88)?

---

## Section 6 — Technical Safeguards (§164.312)

21. Access control: unique user IDs, MFA on all ePHI access, automatic logoff, encryption/decryption?
22. Audit controls: logs generated, retention period, review cadence, anomaly investigation process?
23. Integrity: are there controls preventing improper alteration or destruction of ePHI?
24. Person/entity authentication: MFA implementation across systems?
25. Transmission security: TLS version, certificate management, end-to-end encryption for messaging?

---

## Section 7 — Threats and Vulnerabilities

For each major ePHI system, document threats × vulnerabilities × likelihood × impact:

### Common threats to consider
- Ransomware (most common attack vector in healthcare)
- Phishing leading to credential theft
- Insider misuse (workforce or contractor)
- Lost or stolen unencrypted device
- Misconfigured cloud storage (default-public, anonymous link sharing)
- Vendor breach upstream
- Failure of backup restoration during recovery
- Loss of workforce member without account deprovisioning

### For each threat-vulnerability pair
- **Likelihood:** Low (1) / Medium (3) / High (5)
- **Impact:** Low (1) / Medium (3) / High (5)
- **Risk score:** likelihood × impact
- **Existing controls:** what's already in place
- **Residual risk:** after existing controls
- **Mitigation plan:** corrective action, owner, deadline

---

## Section 8 — Breach Response Readiness

26. Documented incident response plan? (See [incident response template](./incident-response-plan-template.md))
27. Incident response team roles assigned with backups?
28. When was the last incident response tabletop exercise?
29. Cyber insurance policy in force? Coverage adequate for record count × $442/record × likelihood?
30. Workforce trained on how to report a suspected incident?

---

## Section 9 — Patient Rights

31. Notice of Privacy Practices current and posted? (See [NPP template](./notice-of-privacy-practices-template.md))
32. Patient access workflow with timestamped 30-day response tracking?
33. Patient amendment workflow with 60-day response tracking?
34. Accounting of disclosures workflow?
35. Right to restrict / confidential communications workflow?

---

## Section 10 — Risk Management Plan

For every above-threshold risk identified:

| Risk | Score | Owner | Mitigation | Deadline | Status |
|---|---|---|---|---|---|
| | | | | | |

---

## Section 11 — Documentation

36. Where is this risk analysis stored?
37. Who has access to update it?
38. When is the next scheduled review (annual minimum)?
39. What operational changes trigger an interim update (new vendor, new system, new regulation, new incident)?
40. Have all six-year retention requirements been confirmed for current and prior risk analyses?

---

## Final certification

This risk analysis was conducted in accordance with [45 CFR §164.308(a)(1)(ii)(A)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#164.308) and the methodology of NIST SP 800-30 Rev. 1.

Conducted by: __________
Date completed: __________
Reviewed by (Security Officer): __________
Date reviewed: __________

Next scheduled review: __________

---

License: CC BY 4.0. Attribution required: Patient Protect, github.com/patient-protect/hipaa-toolkit
