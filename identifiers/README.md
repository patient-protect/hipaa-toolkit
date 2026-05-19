# 18 PHI Identifiers (Safe Harbor De-identification)

The 18 identifiers that must be removed from PHI for de-identification under HIPAA's Safe Harbor method (45 CFR §164.514(b)(2)).

## File

- **`18-phi-identifiers.json`** — structured JSON with each identifier, examples, and notes

## Schema

```json
{
  "id": 1,
  "category": "Names",
  "examples": ["First name", "Last name", "Middle name", "Maiden name"]
}
```

## Includes

- All 18 official identifiers with examples
- Expert Determination alternative method
- Modern extensions not in the official 18 (AI transcripts, wearable data, voice recordings, behavioral telemetry, re-identification metadata)

## Primary source

[45 CFR §164.514](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#164.514)

## Live version

[patient-protect.com/post/what-counts-as-phi-under-hipaa-in-2025](https://patient-protect.com/post/what-counts-as-phi-under-hipaa-in-2025)

## License

CC BY 4.0. Attribution: Patient Protect, patient-protect.com
