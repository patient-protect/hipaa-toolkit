# Healthcare Data Breach Dataset

Live, continuously-updated dataset of US healthcare data breaches — sourced from the HHS OCR breach portal with Patient Protect editorial enrichment (severity scoring, attack-vector classification, entity-type categorization).

The dataset is **served live** from patient-protect.com rather than committed to this repository, so the data is always current.

## Access endpoints

| Format | URL |
|---|---|
| **CSV download** | https://patient-protect.com/api/breach-data?format=csv |
| **JSON download** | https://patient-protect.com/api/breach-data?format=json |
| **Schema.org Dataset metadata** | embedded on https://patient-protect.com/breachdash |

## Fields

| Column | Description |
|---|---|
| `id` | Stable record identifier |
| `entity_name` | Name of the covered entity or business associate that reported the breach |
| `reported_date` | Date the breach was reported to HHS OCR (YYYY-MM-DD) |
| `state` | Two-letter US state code where the entity is located |
| `individuals_affected` | Number of individuals whose PHI was exposed |
| `covered_entity_type` | Type of HIPAA-regulated entity |
| `source_type` | Editorial source of the record |
| `severity_score` | Patient Protect severity score, 0–100 |
| `summary` | Narrative summary of the breach incident |

The internal scoring methodology that generates `severity_score` is not published; the score itself is what appears on the public Patient Protect dashboard.

## Quick start

```bash
# Download the latest dataset
curl -O https://patient-protect.com/api/breach-data?format=csv

# Or in Python
import pandas as pd
df = pd.read_csv("https://patient-protect.com/api/breach-data?format=csv")
print(f"{len(df)} breaches, {df['individuals_affected'].sum():,} individuals affected")
```

## Update cadence

- Data ingestion runs continuously against the HHS OCR breach portal
- Cached 24 hours at the CDN edge
- Editorial enrichment (severity scoring, vector classification) updated as new context emerges

## Citation

```
Patient Protect. Healthcare Data Breach Dataset.
Patient Protect LLC. Retrieved YYYY-MM-DD from
https://patient-protect.com/breachdash
```

## Schema.org Dataset metadata

The live `/breachdash` landing page emits full `Dataset` JSON-LD including `variableMeasured`, `distribution`, `temporalCoverage`, `spatialCoverage`, `license`, `creator`, and `publisher` properties for machine consumption.

## License

CC BY 4.0 — attribution required. Use, modify, and redistribute freely.

Primary source: [HHS OCR Breach Portal](https://ocrportal.hhs.gov/ocr/breach/breach_report.jsf) (public domain). Patient Protect editorial enrichment licensed under CC BY 4.0.
