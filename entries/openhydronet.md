# OpenHydroNet

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/wangzhichao-jpg/OpenHydroNet> |
| What it does | Hydronic balancing with index-circuit and scenario runs; ships validation and known-limits notes. New repo. |
| Area | Duct and pipe sizing |
| License | Apache-2.0 |
| Platform | Python/Electron; tested as a Python library |
| Setup difficulty | Medium (not on PyPI; install from a GitHub commit; pins numpy and scipy, so use its own environment) |
| Units | SI (as the tool labels them) |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.1.0.dev5, commit 85147bb (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | Own venv (pins numpy 2.4.3, scipy 1.17.1). pip install from the GitHub archive at commit 85147bb; not on PyPI. |
| What was run | solver.solve() on a two-node case (fixed heads, pipe + Kv valve) at 20/50/80 degC, and on the repo's closed-loop example (pump, 4 pipes, 2 valves, 2 terminals). |
| Inputs | Two-node: heads 20 m and 10 m, pipe 100 m, D 50 mm, roughness 0.05 mm, zeta 3, valve Kv 20 fully open, linear. Closed loop: examples/closed-loop.ohn.json at commit 85147bb (fetched by fetch_data.py). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 7 CHECK, 12 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Water properties | iapws 1.5.5 (IAPWS-95) | Independent code and a better property model than the tool's Kell / Vogel fits. |
| Two-node flow | The hub check's own solution of the equations printed in docs/MODELS.md (Haaland, zeta, Kv) | Independent code, same equations: checks the solver, not the model choice. |
| Two-node flow | The hub check's own Colebrook + iapws solution | Independent code and a different friction relation: shows the model gap. |
| Closed loop | Mass balance, Haaland pipe losses, pump curve n2 H0(Q/(kn)), recomputed by the check author from the solved flows | Independent recomputation of the tool's stated equations. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.1.0.dev5 |  |  |  | git 85147bb; docs say 0.1.0-preview.5 |
| PASS | 2a density 20 degC vs iapws | 998.234 | 998.207 | 2.65332e-05 | rel 0.0005 |  |
| PASS | 2a kinematic viscosity 20 degC vs iapws | 1.00352e-06 | 1.0034e-06 | 0.000125836 | rel 0.03 |  |
| PASS | 2a density 50 degC vs iapws | 988.063 | 988.035 | 2.86393e-05 | rel 0.0005 |  |
| PASS | 2a kinematic viscosity 50 degC vs iapws | 5.50734e-07 | 5.53134e-07 | 0.00433993 | rel 0.03 |  |
| PASS | 2a density 80 degC vs iapws | 971.722 | 971.79 | 6.99239e-05 | rel 0.0005 |  |
| PASS | 2a kinematic viscosity 80 degC vs iapws | 3.61207e-07 | 3.64328e-07 | 0.008566 | rel 0.03 |  |
| PASS | 2b flow vs own solution of the tool's stated equations | 0.00322357 | 0.00322357 | 7.29175e-14 | rel 1e-05 |  |
| PASS | 2c flow vs own Colebrook + iapws solution | 0.00322357 | 0.0032129 | 0.00332164 | rel 0.02 |  |
| PASS | 2d Kv valve head at solved flow vs Kv definition | 3.4332 | 3.4332 | 7.70934e-14 | rel 1e-06 |  |
| CHECK | 2e solver status | converged |  |  |  | sparse Newton: physical residual tolerances satisfied |
| PASS | 2e node mass balance (worst node) | 0 | 0 | 0 | 1e-08 m3/s |  |
| PASS | 2e pump PU1 head vs curve n2*H0(Q/(kn)) | 18.4989 | 18.4989 | 6.20566e-11 | rel 1e-09 |  |
| CHECK | 2e valve V1 head / Kv head | 1 |  |  |  |  |
| CHECK | 2e terminal T1 head / (R Q|Q|) | 1 |  |  |  |  |
| CHECK | 2e valve V2 head / Kv head | 1 |  |  |  |  |
| CHECK | 2e terminal T2 head / (R Q|Q|) | 1 |  |  |  |  |
| PASS | 2e pipe head drops vs own Haaland + zeta | 3.12607 | 3.12607 | 4.40497e-11 | rel 1e-06 | 4 points, 0 outside limit, worst at P4 |
| CHECK | 2f README result key | README mentions 'branches': True; result has 'edges': True |  |  |  | finding, not a pass/fail |

## Known limits

- Water properties are empirical fits (Kell density, Vogel viscosity): density within 7e-5 and viscosity within 0.9 % of IAPWS-95 at 20-80 degC. Pure water only, no glycol.
- Friction is Haaland, not Colebrook: 0.33 % more flow than Colebrook on the test case. Small for HVAC; state it.
- README describes the result as 'branches'; the solver returns 'edges' (and 'nodes').
- Preview release, documentation mostly in Chinese. One isothermal temperature for the whole network. No transients (stated in its docs).

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: All rows passed on the first run.
