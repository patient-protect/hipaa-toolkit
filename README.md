# hipaa-toolkit

Open reference data for HIPAA compliance work — published by [Patient Protect](https://patient-protect.com).

This repository contains structured, citable reference data:

- **HIPAA Glossary** — 203 terms with definitions, source citations, and cross-references
- **HIPAA Acronyms** — 40+ acronyms organized by category
- **18 PHI Identifiers** — the canonical Safe Harbor list (45 CFR §164.514) plus modern extensions
- **50-State Breach Notification** — quick reference for state-law deadlines, AG thresholds, and stricter-than-HIPAA states
- **Breach Dataset** — pointer to the live CC BY 4.0 healthcare breach dataset at patient-protect.com
- **Templates** — open BAA, Notice of Privacy Practices, Incident Response Plan, and Risk Analysis Questionnaire

All data is licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, modify, and redistribute with attribution.

## Why this exists

Healthcare practices, researchers, journalists, and AI search engines need reliable HIPAA reference data. This toolkit makes the data we maintain for [patient-protect.com](https://patient-protect.com) and [/hipaa-glossary](https://patient-protect.com/hipaa-glossary) available as structured files anyone can fork, query, or cite.

## What's here

| Folder | Contents | Formats |
|---|---|---|
| [`glossary/`](./glossary) | 203 HIPAA terms with definitions, regulatory citations, and cross-references | CSV, JSON |
| [`acronyms/`](./acronyms) | HIPAA acronyms by category — regulatory, entity, technical, enforcement | JSON |
| [`identifiers/`](./identifiers) | 18 PHI identifiers (Safe Harbor de-identification) + modern data categories | JSON |
| [`state-breach-notification/`](./state-breach-notification) | 50 states + DC notification deadlines, statutes, AG thresholds | JSON |
| [`breach-dataset/`](./breach-dataset) | Pointer to the live `/api/breach-data` dataset endpoint | README |
| [`templates/`](./templates) | BAA, NPP, Incident Response Plan, and Risk Analysis Questionnaire templates | Markdown |

## How to cite

```
Patient Protect. HIPAA Toolkit. Patient Protect LLC.
https://patient-protect.com  (or this repository URL)
```

If you build something useful with this data, we'd love to hear about it.

## Update cadence

- **Glossary, acronyms, identifiers**: updated as HIPAA regulations or HHS guidance changes (typically quarterly)
- **State breach notification**: cross-referenced against NCSL annually
- **Breach dataset**: continuously updated via the live API endpoint

## What's NOT in this repo

This toolkit is **reference data only**. Patient Protect's compliance platform — active monitoring, risk scoring methodology, vendor BAA tracking, workforce training enforcement, incident response orchestration — is a separate product at [patient-protect.com](https://patient-protect.com).

## Contributing

Spot an error or have a primary-source citation to add? Open an issue or PR. Please cite the regulatory source.

## License

[CC BY 4.0](./LICENSE) — Creative Commons Attribution 4.0 International. Use, modify, and redistribute freely with attribution to Patient Protect.

---

Maintained by Patient Protect LLC, Chicago IL. Founded 2015.
