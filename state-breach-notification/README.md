# 50-State Breach Notification — Quick Reference

State-by-state breach notification deadlines, statutes, and AG thresholds for healthcare practices.

## File

- **`50-state-breach-notification.json`** — JSON with all 50 states plus DC, each entry containing statute, deadline, AG threshold, and notes

## Schema

```json
{
  "state": "California",
  "code": "CA",
  "statute": "Cal. Civ. Code §1798.82 + CMIA Cal. Civ. Code §56",
  "notification_deadline_days": null,
  "ag_threshold_residents": 500,
  "notes": "CMIA imposes statutory damages and provides private right of action..."
}
```

## States stricter than HIPAA on at least one dimension

- **California** — CMIA private right of action
- **Colorado** — 30-day notification deadline (vs HIPAA's 60)
- **Florida** — 30-day notification deadline (vs HIPAA's 60)
- **Washington** — 30-day deadline + biometric/electronic-health data scope
- **Texas** — broader covered-entity definition + training requirements
- **Massachusetts** — comprehensive WISP requirement
- **New York** — broad PII definition (SHIELD Act)

## Important note

Where state law is stricter than HIPAA on any dimension, state law applies. Where HIPAA is stricter, HIPAA controls (per 45 CFR Part 160, Subpart B preemption analysis).

This is a **quick reference**. Always verify against current statute before relying for compliance decisions.

## Primary source

National Conference of State Legislatures maintains authoritative crosswalk at: https://www.ncsl.org/technology-and-communication/security-breach-notification-laws

## License

CC BY 4.0. Attribution: Patient Protect, patient-protect.com
