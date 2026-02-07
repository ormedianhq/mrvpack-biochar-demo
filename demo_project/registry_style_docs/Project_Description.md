# Project Description (DEMO)

**DEMO ONLY. NOT A REAL CARBON PROJECT. NOT VERIFIED. NOT CERTIFIED.**

## 1. Overview

This synthetic submission binder describes a single-batch biochar demonstration (`BC-2026-0001`) designed to test MRV software workflows. The project scope covers feedstock receipt, conversion to biochar, transport, delivery, and soil application.

## 2. Scope and Boundaries

Boundary includes:
- feedstock intake and weighing
- pyrolysis conversion and output weighing
- transport to end-use location
- soil application confirmation

Evidence citations:
- `8137e122-69bc-4c73-a8ca-933f42be2293` | `identity.project` | `project_identity.md`
- `8721d88d-6728-4fab-870f-f2a13c383a3e` | `identity.site` | `site_record.json`
- `9e05c9c0-fd8d-41ae-9f6f-4d8c734dd183` | `identity.equipment` | `equipment_identity.json`
- `904a86f4-e3a7-4be1-8950-f267589e4a36` | `identity.batch_definition` | `batch_definition.md`

## 3. Roles and Responsibilities

- Demo Biochar Operations Unit: production and primary records
- Demo MRV Coordinator: document control and quantification assembly
- Demo Carrier Service: transport records and attestation
- Demo Agricultural Site: delivery acceptance and application attestation

Evidence citations:
- `ef3c3aa2-fd09-4aad-84a3-4d0ae2948db5` | `attestation.transport` | `../attestations/Carrier_Attestation_Transport.txt`
- `425b9639-f2c6-4852-9205-be0b5ebbc4b4` | `attestation.soil_application` | `../attestations/End_User_Attestation_Soil_Application.txt`

## 4. Batch Definition

Batch `BC-2026-0001` is defined from feedstock intake lot `FS-2026-001` through soil application record `SA-2026-001`.

Evidence citation:
- `904a86f4-e3a7-4be1-8950-f267589e4a36` | `identity.batch_definition` | `batch_definition.md`

## 5. Feedstock Summary

Feedstock is clean wood chips. Wet mass and moisture-adjusted dry mass reconciliation:
- wet mass: 12,500 kg
- moisture fraction: 0.20
- dry mass: 10,000 kg

Evidence citations:
- `7b79beab-aad1-4d69-979a-585c0d30f3cc` | `sourcing.invoice` | `feedstock_invoice_001.txt`
- `7a11ab16-e92d-42a5-8538-72db0ea74f93` | `sourcing.weighbridge_in` | `weighbridge_in_001.csv`
- `31c7ecf9-5f77-44f2-872a-07a3ada14a83` | `sourcing.legality_note` | `legality_sustainability_note.md`

## 6. Production Unit Summary

The conversion unit is synthetic equipment record `PYR-DEMO-01` with afterburner indicated as present and operational during the run.

Evidence citations:
- `9e05c9c0-fd8d-41ae-9f6f-4d8c734dd183` | `identity.equipment` | `equipment_identity.json`
- `0071b27b-7478-4f22-8d77-2a823fc639d5` | `production.emissions_controls_note` | `emissions_controls_note.md`

## 7. End-Use Summary (Soil Application)

Biochar from batch `BC-2026-0001` is documented as delivered and applied to soil on `2026-01-18`.

Evidence citations:
- `caba85ad-f664-46ce-854c-3b3255e17503` | `custody.transport_invoice` | `transport_invoice_001.txt`
- `a63e5093-7b0b-44a5-b59c-fe79bfdc18ac` | `custody.proof_delivery` | `proof_of_delivery_001.txt`
- `d0eac86e-38b2-4115-9a3a-477236d8118b` | `custody.soil_application_record` | `soil_application_record_001.json`
- `4ce5deb2-4f34-4bc3-b6c3-5b7c9221bacc` | `custody.geo_evidence` | `geo_evidence.md`
