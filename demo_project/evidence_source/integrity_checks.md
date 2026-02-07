# Integrity Checks Guidance (DEMO)

Recommended checks represented for MRV data validation:

1. Duplicate detection
- check repeated `ticket_id`, `invoice_no`, `sample_id`, and `batch_id` combinations
- flag duplicate timestamps with identical quantities in weighing logs

2. Range checks
- moisture fraction must be between 0 and 1
- yield dry basis must remain within configured tolerance bounds (`0.01` to `0.80`)
- carbon fraction dry must be between 0 and 1
- computed net removals should not be negative unless explicitly justified

3. Reconciliation checks
- verify feedstock dry mass consistency across invoice and weighbridge records
- verify biochar dry mass consistency across yield log, weighbridge out, and application record
- verify quantification outputs match summary table and monitoring report

This file is advisory demo content and not a formal validation protocol.
