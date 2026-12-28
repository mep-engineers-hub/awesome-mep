# pythermalcomfort

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/pythermalcomfort/pythermalcomfort> |
| What it does | Thermal comfort indices, including PMV/PPD and adaptive models. |
| Area | HVAC loads and psychrometrics |
| License | MIT |
| Platform | Python library |
| Setup difficulty | Easy (pip install pythermalcomfort) |
| Units | SI (as the tool labels them) |
| Standard and edition | ISO 7730 and ASHRAE 55 methods as named by the tool; edition per the tool docs. Citation only. |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 4.9.1 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install pythermalcomfort |
| What was run | pmv_ppd_iso (ISO 7730 method) and adaptive_ashrae. |
| Inputs | ta = tr 18-30 degC (1 K steps), RH 30/50/70 %, relative air speed 0.1 m/s, met 1.0/1.2/1.4, clo 0.5/1.0 (234 points, 210 inside the tool's applicability limits). Adaptive: prevailing mean outdoor 10-33.5 degC (48 points). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 7 PASS, 2 CHECK, 2 FAIL |

## Result

Ran the hub tool-check kit, batch 2, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| PMV/PPD and adaptive | ladybug-comfort 0.19.27 (fanger_pmv, adaptive_comfort_ashrae55) | Independent code, same Fanger and adaptive equations. Cross-implementation only. Both packages credit the CBE Thermal Comfort Tool, so the two may share a code lineage; treat as partly independent. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| PASS | 1 PMV (ISO) vs ladybug-comfort fanger_pmv | -0.768204 | -0.768051 | 0.000152289 | 0.01 - | 210 points, 0 outside limit, worst at ta=tr=24 RH=50 met=1.0 clo=0.5 |
| PASS | 1 PPD (ISO) vs ladybug-comfort | 39.3062 | 39.2992 | 0.00703615 | 0.2 % | 210 points, 0 outside limit, worst at ta=tr=23 RH=30 met=1.0 clo=0.5 |
| CHECK | 1 Grid points returned nan (outside the tool's applicability limits, limit_inputs=True) | 24 |  |  |   | ta=tr=18 RH=30 met=1.0 clo=0.5; ta=tr=18 RH=30 met=1.2 clo=0.5; ta=tr=18 RH=50 met=1.0 clo=0.5; ta=tr=18 RH=50 met=1.2 clo=0.5 ... |
| CHECK | 1 Default output rounding | rounded pmv=0.08 ppd=5.1 / unrounded pmv=0.08414 ppd=5.1466 |  |  |   | round_output=True by default |
| FAIL | 2 PMV rises with ta = tr on every grid line | 0 | 1 |  |   |  |
| FAIL | 2 PMV rises with met (1.0 to 1.4) | 0 | 1 |  |   |  |
| PASS | 2b DIAGNOSTIC PMV rises with ta = tr, finite pairs only (192 pairs) | 1 | 1 |  |   | 0 pairs not rising |
| PASS | 2b DIAGNOSTIC PMV rises with met, finite pairs only (23 pairs) | 1 | 1 |  |   | 0 pairs not rising |
| PASS | 2 PPD symmetric in PMV sign | 6.29728 | 6.29728 | 2.27374e-13 | 1e-06 % | 4 points, 0 outside limit, worst at /PMV/=0.25 |
| PASS | 2 PPD minimum at PMV = 0 (ta 24.72 degC, PPD 5.000 %) | 1 | 1 |  |   |  |
| PASS | 3 Adaptive neutral temperature vs ladybug-comfort | 20.9 | 20.9 | 0 | 0.05 K | 48 points, 0 outside limit, worst at t_prevail=10.0 |

## Known limits

- Returns NaN (with a warning) for inputs outside its built-in applicability limits unless limit_inputs=False. The two check-2 monotonic rows compare those NaN values, so they FAIL by design of the check (a fault in the check, kept so results stay comparable with the cloud run). The two 2b DIAGNOSTIC rows repeat the comparison on finite values only; read those for the tool.
- Outputs are rounded by default (round_output=True: PMV 2 decimals, PPD 1 decimal).
- Default model argument is '7730-2025'; the docstring says the 2005 and 2025 editions give identical results in this version. Confirm the edition your project adopts.
- Comfort limits and zones are not checked; read them from your copy of the standard.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: No code table values were used.
