# Data Retention Plan (DEMO)

Retention scope for `BC-2026-0001` evidence package:
- all source evidence files in `evidence_source/`
- ledgers in `ledgers/`
- registry-style documents in `registry_style_docs/`
- attestations in `attestations/`

Retention duration (demo policy):
- minimum 7 years for synthetic audit-trail simulation

Controls represented:
- immutable timestamp fields in primary logs
- versioned document updates with change notes in QA/QC records
- periodic completeness checks against `Evidence_Index.csv`

This is a synthetic retention note for testing only.
