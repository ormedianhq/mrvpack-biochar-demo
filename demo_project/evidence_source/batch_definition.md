# Batch Definition (DEMO)

- Batch ID: `BC-2026-0001`
- Feedstock class: clean wood chips
- Batch start trigger: receipt of feedstock lot `FS-2026-001`
- Batch end trigger: completion of soil application record `SA-2026-001`
- Mass basis conventions:
  - Feedstock dry mass is derived from weighed wet mass and moisture fraction.
  - Biochar output is tracked on both wet and dry basis.
- Included unit operations:
  - Feedstock intake and verification
  - Pyrolysis conversion run
  - Storage/dispatch for transport
  - Delivery and soil incorporation

Canonical values for this demo batch:
- feedstock_dry_mass_kg: `10000`
- biochar_dry_mass_kg: `2800`
- yield_dry_basis: `0.28`
