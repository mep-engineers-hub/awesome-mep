# fintube-hx

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/wangzhichao-jpg/fintube-hx> |
| What it does | Fin-and-tube coil rating with a published measured-data comparison and stated tolerances. Open-core: a paid tier exists. |
| Area | Equipment data |
| License | MIT (open-core: a paid tier exists, per the index; the open code was enough for these checks) |
| Platform | Python library |
| Setup difficulty | Medium (not on PyPI; install from a GitHub commit; pins CoolProp 8.0.0, so use its own environment) |
| Units | SI (as the tool labels them) |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.1.0.dev19, commit cc9d297 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | Own venv (pins CoolProp 8.0.0, scipy 1.18.1). pip install from the GitHub archive at commit cc9d297. The README says 'pip install fintube-hx' but the package is not on PyPI (26.12.2026). |
| What was run | engine.run_case() on the shipped water_dry case with UA and air flow varied, and on the shipped water_geometry case. |
| Inputs | Air 27 degC, RH 20 %, 101325 Pa; water 7 degC, 0.2 kg/s, 300 kPa; counterflow; UA 200/400/800 W/K x air 800/1000/1200 m3/h (9 runs). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 5 CHECK, 2 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Duty | The hub check's own counterflow epsilon-NTU, moist-air properties from psychrolib 2.5.0 (cp = 1006 + 1860 W), water cp from iapws 1.5.5 | Independent code and property sources, same textbook method. The case file says it is an epsilon-NTU baseline, so agreement is expected. |
| Energy balance | Tool air-side enthalpy change vs water-side m dh from iapws | Water side is independent; air side uses the tool's own enthalpies. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.1.0.dev19 |  |  |  | git cc9d297; not on PyPI |
| PASS | 3a duty vs own epsilon-NTU (counterflow) | 4798.29 | 4797.08 | 0.000251618 | rel 0.01 | 9 points, 0 outside limit, worst at UA 800 / 800 m3/h |
| PASS | 3b air-side duty (tool enthalpies) vs water-side m*dh (iapws) | 2788.16 | 2788.16 | 6.60748e-12 | rel 1e-06 | 9 points, 0 outside limit, worst at UA 200 / 1000 m3/h |
| CHECK | 3c air surface condition over the grid | ['dry'] |  |  |  | 9 runs |
| CHECK | 3c-diag sensible_heat_w / heat_transfer_w (example) | 1.00021 |  |  |  | dry coil; tool reports both |
| CHECK | 3d geometry-mode example | Q=3910.5 W, effective UA=344.69003608676024, surface=dry, converged=True |  |  |  |  |
| CHECK | 3e install route | README says 'pip install fintube-hx'; PyPI has no such package on 26.12.2026; installed from git |  |  |  |  |

## Known limits

- Input-UA mode only was pass/fail checked; the fin and tube geometry mode (3d) ran but has no independent reference here.
- Not on PyPI despite the README's pip command.
- Air volume flow is taken at the inlet state per kg dry air.
- The tool reports sensible_heat_w 0.02 % above heat_transfer_w on a dry coil; small, but the two should be equal.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: All rows passed on the first run.
