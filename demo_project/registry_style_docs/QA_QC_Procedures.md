# QA/QC Procedures (DEMO)

**DEMO ONLY. NOT A REAL CARBON PROJECT. NOT VERIFIED. NOT CERTIFIED.**

## 1. Data Quality Checks

Routine checks represented in this demo:
- completeness check against `Evidence_Index.csv`
- field-level schema checks for CSV/JSON (required IDs, timestamps, units)
- cross-file mass reconciliation between intake, production, dispatch, and application
- duplicate and range checks defined in integrity guidance

Evidence citations:
- `0b51f0ef-65cf-412b-ad7b-1226009b050d` | `integrity.checks` | `integrity_checks.md`
- `7a11ab16-e92d-42a5-8538-72db0ea74f93` | `sourcing.weighbridge_in` | `weighbridge_in_001.csv`
- `1f0c708d-6094-4073-8477-b3fc2e3374b5` | `production.yield_log` | `production_yield_log_BC-2026-0001.csv`
- `7caa0096-2e7a-4592-86c3-29b6d44de392` | `custody.weighbridge_out` | `weighbridge_out_001.csv`
- `d0eac86e-38b2-4115-9a3a-477236d8118b` | `custody.soil_application_record` | `soil_application_record_001.json`

## 2. Reconciliation Steps

1. Confirm feedstock dry mass: invoice and weighbridge agree at 10,000 kg dry.
2. Confirm production yield: 2,800 kg dry output from 10,000 kg dry feedstock (0.28).
3. Confirm application mass basis: wet 3,043.48 kg at 8% moisture equals 2,800 kg dry.
4. Confirm quantification values match summary table and monitoring report.

Evidence citations:
- `7b79beab-aad1-4d69-979a-585c0d30f3cc` | `sourcing.invoice` | `feedstock_invoice_001.txt`
- `e7c938e4-5334-4ea6-91af-6d50fb2858ea` | `quantification.summary_table` | `quantification_summary_table.csv`
- `b7956197-4390-49f6-9c85-991c014417ec` | `quantification.model` | `quantification.json`

## 3. Version and Change Control

- Source evidence remains immutable once logged in `Evidence_Index.csv`.
- Corrections are represented as new files with new evidence IDs.
- Narrative document revisions should include date and reason in change log sections.

Evidence citation:
- `9cefefe1-d544-4dfa-83b3-c0e20c75bb1c` | `monitoring.data_retention_plan` | `data_retention_plan.md`

## 4. Nonconformity Handling

If discrepancies are identified, they are recorded in `Nonconformities_and_Corrective_Actions.md` with impact assessment and closure evidence.
