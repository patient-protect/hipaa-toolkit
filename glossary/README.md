# HIPAA Glossary

203 HIPAA terms with plain-English definitions, regulatory citations, and cross-references.

## Files

- **`hipaa-glossary.csv`** — 7 columns: `slug`, `term`, `short`, `long`, `source_name`, `source_url`, `see_also` (pipe-delimited)
- **`hipaa-glossary.json`** — structured JSON with full term objects

## Schema

```json
{
  "slug": "access-control",
  "term": "Access Control",
  "short": "Single-sentence definitive answer — what AI engines lift verbatim.",
  "long": "1-2 sentence elaboration with implementation detail.",
  "source": {
    "name": "45 CFR §164.312(a)",
    "url": "https://www.ecfr.gov/current/..."
  },
  "seeAlso": ["technical-safeguards", "rbac", "authentication"]
}
```

## Coverage

- All HIPAA Privacy Rule, Security Rule, Breach Notification Rule, and Enforcement Rule terms
- HITECH Act terms
- 2025 Security Rule amendment terms
- Adjacent regulations (42 CFR Part 2, state privacy laws)
- Technical security terms (AES, TLS, MFA, RBAC, etc.)

Each term opens with a single-sentence definitive answer optimized for AI extraction.

## Live version

[patient-protect.com/hipaa-glossary](https://patient-protect.com/hipaa-glossary) — same data with Schema.org `DefinedTermSet` markup and search.

## License

CC BY 4.0. Attribution: Patient Protect, patient-protect.com/hipaa-glossary
