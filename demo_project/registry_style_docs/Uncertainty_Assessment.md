# Uncertainty Assessment (DEMO)

**DEMO ONLY. NOT A REAL CARBON PROJECT. NOT VERIFIED. NOT CERTIFIED.**

## 1. Summary

A simplified uncertainty of **±10%** is assigned to the `BC-2026-0001` net removal estimate for testing use cases.

Evidence citations:
- `ca220772-1d85-45c2-9eb7-68c963a0ab77` | `quantification.uncertainty_statement` | `uncertainty_statement.md`
- `b7956197-4390-49f6-9c85-991c014417ec` | `quantification.model` | `quantification.json`

## 2. Components Represented

- Mass measurement uncertainty:
  - intake and dispatch weighing can introduce small errors
- Laboratory uncertainty:
  - carbon fraction and H/Corg values may vary by method and sample handling
- Durability proxy assumption uncertainty:
  - stable fraction factor is fixed at 0.90 for this demo
- Emissions deduction uncertainty:
  - aggregate deduction is fixed at 0.50 tCO2e in this demo

Evidence citations:
- `7a11ab16-e92d-42a5-8538-72db0ea74f93` | `sourcing.weighbridge_in` | `weighbridge_in_001.csv`
- `7caa0096-2e7a-4592-86c3-29b6d44de392` | `custody.weighbridge_out` | `weighbridge_out_001.csv`
- `81e687be-59cc-4b2c-a64b-0070f7293602` | `quality.lab_report` | `lab_report_quality_BC-2026-0001.json`

## 3. Practical Interpretation

For software testing, users can apply the ±10% band around `6.43 tCO2e` to test confidence interval handling and reporting outputs.
