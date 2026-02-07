# Monitoring Plan (DEMO)

**DEMO ONLY. NOT A REAL CARBON PROJECT. NOT VERIFIED. NOT CERTIFIED.**

## 1. Monitoring Objectives

For batch `BC-2026-0001`, monitoring captures:
- feedstock intake and moisture-adjusted dry mass
- conversion process conditions and run timing
- energy consumption for production event
- output mass and yield
- laboratory quality and contaminants results
- custody records to final soil application

Evidence citation:
- `399431c6-4bab-4c21-a18d-83e61b9fda94` | `monitoring.plan_inputs` | `monitoring_plan_inputs.md`

## 2. Parameters, Frequency, and Data Sources

| Parameter | Frequency | Primary Source |
|---|---|---|
| Feedstock wet mass and moisture | per intake ticket | `weighbridge_in_001.csv` |
| Reactor run status and temperature | hourly during run | `process_log_batch_BC-2026-0001.csv` |
| Energy input | per batch run | `energy_input_log_BC-2026-0001.csv` |
| Biochar output wet/dry mass | per batch completion | `production_yield_log_BC-2026-0001.csv` |
| Carbon fraction, H/Corg, moisture, ash | per batch sample | `lab_report_quality_BC-2026-0001.json` |
| Custody and end-use records | per shipment/application | transport/delivery/application records |

Evidence citations:
- `7a11ab16-e92d-42a5-8538-72db0ea74f93` | `sourcing.weighbridge_in` | `weighbridge_in_001.csv`
- `28112f7b-1716-420e-9006-e9198fa3a208` | `production.process_log` | `process_log_batch_BC-2026-0001.csv`
- `66d3dfeb-70b1-465e-b413-006a58a17b79` | `production.energy_log` | `energy_input_log_BC-2026-0001.csv`
- `1f0c708d-6094-4073-8477-b3fc2e3374b5` | `production.yield_log` | `production_yield_log_BC-2026-0001.csv`
- `81e687be-59cc-4b2c-a64b-0070f7293602` | `quality.lab_report` | `lab_report_quality_BC-2026-0001.json`
- `09ec3a47-1ddd-464a-97e0-1e88ed293091` | `quality.sampling_protocol` | `sampling_protocol.md`

## 3. Instrumentation and Controls

- Intake and dispatch scale records are used for mass accounting.
- Meter `METER-ELEC-01` is used for production energy logging.
- Emissions control status is documented qualitatively for the batch.

Evidence citations:
- `9e05c9c0-fd8d-41ae-9f6f-4d8c734dd183` | `identity.equipment` | `equipment_identity.json`
- `0071b27b-7478-4f22-8d77-2a823fc639d5` | `production.emissions_controls_note` | `emissions_controls_note.md`

## 4. QA/QC and Reconciliation

Required checks include:
- feedstock invoice versus weighbridge intake reconciliation
- output yield consistency with dispatch and application quantities
- quantification output consistency across machine-readable and summary files
- timestamp ordering across custody events

Evidence citations:
- `0b51f0ef-65cf-412b-ad7b-1226009b050d` | `integrity.checks` | `integrity_checks.md`
- `9cefefe1-d544-4dfa-83b3-c0e20c75bb1c` | `monitoring.data_retention_plan` | `data_retention_plan.md`

## 5. Responsibilities

- Operations records: Demo Operations Engineer
- Lab records: Demo Analytical Services
- Custody and delivery records: Demo Carrier Service and Demo Agricultural Site
- Report consolidation: Demo MRV Coordinator
