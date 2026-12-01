# Beam wall mount v2 package

## Scope and origin

This package is based on the `v1-fit-qualification` branch of `clkerst/Newfork` (commit `3729443c3ee26a933c0e2ff236dc49aa28c38aab`). It carries the reconstructed v1 mechanical design and its retained CAD, calculations, FEM evidence, manufacturing instructions and report. The v1 frozen requirements remain intact. Version 2 changes the evidence-handling software and packages that tested state; it does not claim a new beam design or a new physical test.

## Changes since v1

- `scripts/check_geometric_fit.py` now compares both delivered structural cores against conservative measured end openings and inner corner radii. It checks the coupon against the bracket rib envelope and retains an explicit BLOCKED decision until measurement provenance is present.
- The press-fit check compares actual insertion and retention force records at both ends with documented, preapproved limits, and requires evidenced print and sustained-load records. Missing records stay BLOCKED; a measured failure is FAIL.
- `tests/test_geometric_fit.py` adds eight positive and negative tests for these decisions; unit-test fixture measurements are synthetic and never enter the physical acceptance record.
- `config/physical_acceptance.json` documents a separate field for measured corner radii. `manufacturing/PRINT_AND_ASSEMBLY.md` describes the evidence fields and test sequence.

## Verification and limits

Run `python scripts/run_ci.py --mode audit` after installing `requirements.lock` and providing FreeCAD 1.0 with Python bindings. Audit mode checks fresh CAD, calculations and geometric fit, then validates the retained FEM results. Use `--mode full` to rerun every configured FEM solve. The included summary is from a local audit, not a hosted full FEM run.

At packaging time, all 51 unit tests passed. The audit recorded 208 PASS, 0 FAIL, 14 BLOCKED and 0 ERROR; the 208 check IDs that passed in v1 still pass. `results/next_iteration.md` names each outstanding physical measurement or test. The manufactured assembly is not released until real measurements and the full physical qualification are reviewed.

The hosted workflow still attempts to install a `freecad` package unavailable on its Ubuntu runner. Its correction was explicitly excluded from this v2 change.

## Archive integrity

`MANIFEST.sha256` binds static files. `python scripts/package_project.py --verify` checks them. The v2 archive is built from this source tree using `python scripts/package_project.py --freeze --output ../beam-wall-mount-v2.zip`, which also checks ZIP CRCs. Logs and mutable result summaries carry their own provenance outside the static manifest.
