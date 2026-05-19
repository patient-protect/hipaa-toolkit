# HIPAA Incident Response Plan — Template

> **Disclaimer.** Starting-point template under [45 CFR §164.308(a)(6)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#164.308) (Security Incident Procedures). The **60-day notification clock under the Breach Notification Rule starts at discovery, not at confirmation**. Have the plan reviewed and tested before an incident occurs.

---

## Plan Owner

**Security Officer:** __________ (also Privacy Officer if combined role)
**Effective Date:** __________
**Last Reviewed:** __________
**Last Tabletop Exercise:** __________

This plan shall be reviewed at least annually and updated when systems, vendors, or workforce composition change materially.

---

## 1. Definitions

- **Security Incident** — Attempted or successful unauthorized access, use, disclosure, modification, or destruction of information; or interference with system operations. [45 CFR §164.304]
- **Breach** — Acquisition, access, use, or disclosure of PHI in a manner not permitted by HIPAA which compromises the security or privacy of the PHI. A presumption of breach applies unless a four-factor risk assessment demonstrates a low probability of compromise. [45 CFR §164.402]
- **Unsecured PHI** — PHI not rendered unusable, unreadable, or indecipherable through encryption or destruction per HHS guidance. PHI encrypted to FIPS 140-2 standards is *not* unsecured.

---

## 2. Roles and Responsibilities

| Role | Person | Phone | Email | Backup |
|---|---|---|---|---|
| Incident Commander (typically Security Officer) | | | | |
| Privacy Officer | | | | |
| Legal Counsel | | | | |
| Communications / PR Lead | | | | |
| IT / Systems Lead | | | | |
| HR Lead (workforce involvement) | | | | |
| Insurance Contact (cyber policy) | | | | |
| Executive Sponsor | | | | |

External resources on standby:
- Outside privacy counsel: __________
- Forensic / IR firm: __________
- PR firm (if engaged): __________
- Cyber insurance carrier: __________

---

## 3. Detection and Reporting (Hour 0 — Discovery)

### Discovery sources
- Workforce member observation (e.g., lost device, suspicious email)
- Automated alert (EDR, SIEM, audit log)
- Patient complaint
- Vendor breach notification
- Law enforcement / regulator outreach
- Media coverage

### Internal reporting
Workforce members must report any suspected Security Incident **immediately** to the Security Officer or designated alternate. Workforce members are protected from retaliation under [45 CFR §164.530(g)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#164.530).

**Reporting channels:**
- Email: __________ (monitored 24/7)
- Phone: __________ (recorded; backup line: __________ )
- Anonymous: __________

### Initial documentation
On discovery, the Incident Commander shall log:
- Date and time of discovery
- Source of discovery
- Initial description
- Systems / data potentially affected
- Workforce members involved

**The 60-day individual notification clock starts now if the incident is later determined to be a breach.**

---

## 4. Containment (Hours 0–24)

Immediate containment goals:
- Stop ongoing unauthorized access
- Preserve evidence (system images, logs, do not power down unless necessary)
- Limit further data exposure

Sample containment actions (select per incident type):
- [ ] Disable affected user accounts
- [ ] Disconnect affected endpoints from network
- [ ] Block external network indicators (IPs, domains)
- [ ] Reset relevant credentials
- [ ] Suspend affected vendor integrations
- [ ] Engage forensic firm if scope is uncertain

---

## 5. Investigation and Risk Assessment (Days 1–10)

### Four-factor risk assessment under §164.402

For each suspected breach, document:

| Factor | Finding |
|---|---|
| 1. Nature and extent of PHI involved (types, identifiers, sensitivity) | |
| 2. Unauthorized person who used or received the PHI | |
| 3. Whether PHI was actually acquired or viewed | |
| 4. Extent to which risk to PHI has been mitigated | |

If the assessment cannot demonstrate a *low* probability of compromise, **breach is presumed**, and notification obligations apply.

### Audit log review
- Pull audit logs for affected systems
- Identify all access events involving affected PHI
- Document timeline of unauthorized actions
- Retain logs for at least six (6) years

---

## 6. Notification (Days 1–60)

### Affected individuals
- **Deadline:** within 60 days of *discovery*
- **Method:** written notice by first-class mail (or email if individual previously consented)
- **Content (required by §164.404(c)):**
  - Description of what happened (date, date of discovery)
  - Types of unsecured PHI involved
  - Steps individuals can take to protect themselves
  - What we are doing to investigate, mitigate, and prevent recurrence
  - Contact information (toll-free phone, email, address, website)

If insufficient or out-of-date contact info for 10+ individuals: substitute notice via conspicuous website posting and/or major media for 90 days.

### HHS Secretary
- **Breaches affecting 500+ individuals:** within 60 days of discovery
- **Breaches affecting <500 individuals:** annual log submission, due 60 days after end of calendar year
- Submit at: https://ocrportal.hhs.gov/ocr/breach/wizard_breach.jsf

### Media
- **Required for breaches affecting 500+ residents of a state or jurisdiction:** prominent local media notice
- **Coordinate with Communications Lead and Counsel before issuing**

### Business Associates
If we are the BA notifying our CE: written notification without unreasonable delay and no later than the specific deadline in the BAA (typically 24–72 hours). Include all known facts about the incident.

### State attorneys general
Many states require notification (see [50-state quick reference](../state-breach-notification/50-state-breach-notification.json)). Verify state-specific deadlines and thresholds for every state where affected individuals reside.

### Insurance
Notify cyber insurance carrier as required by policy (often within 24–72 hours of discovery).

---

## 7. Eradication and Recovery (Days 5–30)

- Apply patches / configuration changes that prevent recurrence
- Restore affected systems from clean backups (verify backup integrity first)
- Rotate compromised credentials, certificates, encryption keys
- Strengthen monitoring on affected systems for 30+ days
- Communicate with workforce on lessons learned

---

## 8. Post-Incident Review (Day 60+)

Within 30 days of incident resolution:

- Document the full incident timeline
- Identify root cause(s)
- Identify gaps in current safeguards
- Update risk analysis with new threat or vulnerability discovered
- Update this plan with lessons learned
- Identify training needs
- Implement corrective action plan with named accountability and deadlines

---

## 9. Documentation Retention

Retain all incident documentation — investigation notes, risk assessments, notifications sent, corrective actions, post-incident review — for **at least six (6) years** per [45 CFR §164.530(j)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#164.530).

---

## 10. Testing

This plan shall be tested at least annually via tabletop exercise. Document:
- Date of exercise
- Scenario used
- Participants and roles played
- Findings and gaps identified
- Updates made to plan as a result

---

## Appendix A — Quick Reference Card

**On discovery of a suspected incident:**
1. Notify Security Officer immediately
2. Log discovery date/time (60-day clock starts)
3. Contain — disable accounts, disconnect systems, preserve evidence
4. Convene incident response team
5. Engage counsel and insurance
6. Begin four-factor risk assessment
7. Notify individuals within 60 days
8. Notify HHS within 60 days (if 500+ affected)
9. Notify state AGs as required
10. Document everything

---

License: CC BY 4.0. Attribution required: Patient Protect, github.com/patient-protect/hipaa-toolkit
