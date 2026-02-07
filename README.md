# MRV Pack Biochar Demo Dataset

**DEMO ONLY. NOT A REAL CARBON PROJECT. NOT VERIFIED. NOT CERTIFIED.**

This repository is a synthetic, text-only dataset for developing and testing biochar MRV Pack builder and validator workflows. It mirrors registry-style structure and evidence relationships while avoiding any copied registry text.

## Purpose

The dataset includes:
- Registry-style narrative documents (project, monitoring plan, monitoring report, QA/QC)
- Evidence artefacts from sourcing to soil application
- Chain-of-custody ledger and attestations
- Machine-readable quantification and uncertainty statements
- A manifest stub suitable for transformation into a formal MRV pack schema

## Directory Walkthrough

```text
mrvpack-biochar-demo/
  README.md
  LICENSE
  AGENTS.md
  demo_project/
    mrvpack.yaml
    manifest_stub.json
    registry_style_docs/
      Project_Description.md
      Monitoring_Plan.md
      Monitoring_Report_Period_01.md
      QA_QC_Procedures.md
      Nonconformities_and_Corrective_Actions.md
      Emissions_and_Deductions.md
      Uncertainty_Assessment.md
    evidence_source/
      project_identity.md
      site_record.json
      equipment_identity.json
      batch_definition.md
      feedstock_invoice_001.txt
      weighbridge_in_001.csv
      legality_sustainability_note.md
      process_log_batch_BC-2026-0001.csv
      production_yield_log_BC-2026-0001.csv
      energy_input_log_BC-2026-0001.csv
      emissions_controls_note.md
      lab_report_quality_BC-2026-0001.json
      sampling_protocol.md
      sample_chain_of_custody.csv
      lab_report_contaminants_BC-2026-0001.json
      handling_safety_notes.md
      quantification.json
      quantification_summary_table.csv
      uncertainty_statement.md
      transport_invoice_001.txt
      weighbridge_out_001.csv
      proof_of_delivery_001.txt
      soil_application_record_001.json
      geo_evidence.md
      monitoring_plan_inputs.md
      data_retention_plan.md
      integrity_checks.md
    ledgers/
      Chain_of_Custody_Ledger.csv
      Evidence_Index.csv
    attestations/
      End_User_Attestation_Soil_Application.txt
      Carrier_Attestation_Transport.txt
    notes/
      assumptions.md
      mapping_to_checklist.md
```

## Canonical Demo Batch

- `batch_id`: `BC-2026-0001`
- Feedstock: clean wood chips
- Feedstock dry mass: `10,000 kg`
- Produced biochar dry mass: `2,800 kg`
- Yield (dry basis): `0.28`
- Carbon content (dry fraction): `0.75`
- H/Corg: `0.35`
- Moisture fraction (biochar): `0.08`
- Ash fraction: `0.12`
- Stable fraction factor: `0.90` (demo assumption)
- Emissions (transport + energy): `0.50 tCO2e` (demo assumption)
- Durability: `100 years`

## Reconciliation Math

- `carbon_kg = 2800 * 0.75 = 2100`
- `gross_tco2e = 2100 * (44/12) / 1000 = 7.70`
- `durable_tco2e = 7.70 * 0.90 = 6.93`
- `net_tco2e = 6.93 - 0.50 = 6.43`

Final result for the demo claim: **`6.43 tCO2e`**.

## Alignment Targets (Examples Only)

This demo is designed in the spirit of common MRV expectations seen across programs such as Verra, Puro, and Isometric. It is not a submission to any registry and does not claim conformity, approval, certification, or issuance.
