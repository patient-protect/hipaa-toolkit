# Business Associate Agreement (BAA) — Template

> **Disclaimer.** This is a starting-point template, not legal advice. Have counsel review before execution. Required clauses are based on [45 CFR §164.504(e)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#164.504), but specific language must be adapted to the relationship and applicable state law.
>
> Companion analysis: [Top 6 BAA Red Flags Every Practice Misses](https://patient-protect.com/post/top-6-baa-red-flags-every-independent-practice-misses) — the six clauses to scrutinize before signing.

---

# BUSINESS ASSOCIATE AGREEMENT

This Business Associate Agreement (the "Agreement") is entered into as of __________ (the "Effective Date") by and between **[Covered Entity Name]** ("Covered Entity") and **[Business Associate Name]** ("Business Associate"), collectively the "Parties".

## 1. Definitions

Capitalized terms used but not otherwise defined herein shall have the meanings ascribed to them in the Health Insurance Portability and Accountability Act of 1996, as amended ("HIPAA"), and its implementing regulations at 45 CFR Parts 160, 162, and 164.

- **PHI** — Protected Health Information as defined at 45 CFR §160.103, limited to information that Business Associate creates, receives, maintains, or transmits on behalf of Covered Entity.
- **Security Incident** — as defined at 45 CFR §164.304.
- **Breach** — as defined at 45 CFR §164.402.

## 2. Permitted Uses and Disclosures

Business Associate may use and disclose PHI only as necessary to perform the services described in **Exhibit A** (the "Services"), or as Required by Law, or as expressly permitted under this Agreement.

Business Associate shall **not**:
(a) Use or disclose PHI in a manner that would violate Subpart E of 45 CFR Part 164 if done by Covered Entity;
(b) Use PHI for the marketing, sale, or fundraising activities of Business Associate;
(c) Use PHI for the training of artificial intelligence models or other automated systems without express written authorization from Covered Entity that complies with 45 CFR §164.508.

## 3. Safeguards

Business Associate shall implement administrative, physical, and technical safeguards that reasonably and appropriately protect the confidentiality, integrity, and availability of PHI, including without limitation:

- **Encryption at rest** using AES-256 or equivalent NIST-approved algorithm
- **Encryption in transit** using TLS 1.2 or higher
- **Access controls** consistent with the principle of least privilege, with unique user identification and multi-factor authentication for administrative access
- **Audit controls** with immutable logs retained for a minimum of six (6) years
- **Workforce training** documented and refreshed at least annually
- **Vulnerability management** with documented patching cadence

Business Associate shall comply with the applicable requirements of the HIPAA Security Rule at 45 CFR Part 164, Subpart C.

## 4. Subcontractors

Business Associate shall require any subcontractor that creates, receives, maintains, or transmits PHI on behalf of Business Associate to execute a written agreement that imposes the same restrictions and conditions on the subcontractor that apply to Business Associate under this Agreement.

Business Associate shall **provide written notice to Covered Entity of any new subcontractor that will have access to PHI not less than thirty (30) days prior to engagement**, and shall provide Covered Entity a list of current subcontractors upon request.

## 5. Breach and Security Incident Notification

Business Associate shall notify Covered Entity of any:
(a) **Breach of Unsecured PHI** — without unreasonable delay and in no case later than **seventy-two (72) hours** following discovery;
(b) **Security Incident** of which Business Associate becomes aware — without unreasonable delay;
(c) **Use or disclosure of PHI in violation of this Agreement** — without unreasonable delay.

The notification shall include, to the extent known: the identification of each individual whose Unsecured PHI was accessed or disclosed; a description of what occurred including date of breach and date of discovery; the types of PHI involved; and the steps Business Associate has taken to investigate, mitigate, and prevent recurrence.

## 6. Individual Rights

Business Associate shall, to the extent required to permit Covered Entity to meet its obligations under HIPAA:
(a) Provide access to PHI in a Designated Record Set within fifteen (15) days of request;
(b) Make amendments to PHI in a Designated Record Set within thirty (30) days of request;
(c) Provide an accounting of disclosures of PHI made by Business Associate within thirty (30) days of request.

## 7. Audit Rights

Covered Entity, or its designated third-party auditor under a confidentiality agreement, may audit Business Associate's compliance with this Agreement upon thirty (30) days' written notice, no more than once per year, except in cases of suspected breach where notice may be reduced. Business Associate's current SOC 2 Type II or HITRUST report may be accepted in lieu of an on-site audit at Covered Entity's discretion.

## 8. Indemnification

Business Associate shall indemnify, defend, and hold harmless Covered Entity from and against all costs, losses, regulatory penalties, defense fees, and settlement amounts arising from any Breach or violation of this Agreement caused by Business Associate's acts, omissions, or failure to comply with HIPAA. **This indemnification obligation is not subject to any cap on liability** that may otherwise apply under the underlying services agreement.

## 9. Termination

Either Party may terminate this Agreement upon thirty (30) days' written notice. Upon termination, Business Associate shall:
(a) Return or destroy all PHI received from, or created or received on behalf of, Covered Entity, including PHI held by subcontractors, within sixty (60) days of termination;
(b) Provide written certification of destruction to Covered Entity within thirty (30) days following the destruction;
(c) If return or destruction is genuinely infeasible, extend the protections of this Agreement to the PHI indefinitely and limit further use or disclosure to those purposes that make return or destruction infeasible.

## 10. Survival

Sections 5 (Breach Notification), 6 (Individual Rights for PHI retained), 8 (Indemnification), and 9 (Termination obligations) survive termination of this Agreement.

## 11. Miscellaneous

- **Governing Law.** This Agreement is governed by the laws of [State] without regard to conflict-of-laws principles.
- **Amendment.** Any amendment must be in writing and signed by both Parties. The Parties agree to amend this Agreement as necessary to comply with changes in HIPAA.
- **Independent Contractor.** Nothing in this Agreement creates an agency, partnership, or joint venture relationship.
- **No Third-Party Beneficiaries.** Nothing herein creates rights in any third party.

IN WITNESS WHEREOF, the Parties have executed this Agreement as of the Effective Date.

**Covered Entity:** ______________________________
By: ______________________________
Title: ______________________________
Date: ______________________________

**Business Associate:** ______________________________
By: ______________________________
Title: ______________________________
Date: ______________________________

---

## Exhibit A — Description of Services

[Describe the specific services Business Associate will perform that involve PHI. Be specific. Generic descriptions invite scope drift and weaken the BAA.]

---

License: CC BY 4.0. Attribution required: Patient Protect, github.com/patient-protect/hipaa-toolkit
