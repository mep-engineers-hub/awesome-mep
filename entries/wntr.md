# WNTR

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/USEPA/WNTR> |
| What it does | EPANET-compatible water network solver. |
| Area | Duct and pipe sizing |
| License | Revised BSD (package metadata). The index shows NOASSERTION: passed to the link and licence recheck. |
| Platform | Python library |
| Setup difficulty | Medium (pip install wntr; 1.5.0 also needs six installed by hand) |
| Units | SI (as the tool labels them) |
| Standard and edition | EPANET 2.2 hydraulics per the tool docs. Citation only. |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 1.5.0 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install wntr, then pip install six. WNTR 1.5.0 imports 'six' but does not declare it, so a clean install fails on import (ModuleNotFoundError: six) until six is added. |
| What was run | EpanetSimulator and WNTRSimulator on a single pipe and on the bundled Net1 example. |
| Inputs | Reservoir head 50 m, pipe 1000 m, D 0.2 m, Hazen-Williams C 120, demand 10/20/40 l/s. Net1.inp (bundled), first hydraulic step. |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 10 PASS, 1 CHECK |

## Result

Ran the hub tool-check kit, batch 2, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Single pipe | EPANET 2.2 User Manual Table 3.1 Hazen-Williams resistance coefficient (ft, cfs), evaluated by the check author with exact ft = 0.3048 m | Independent evaluation of the published formula. Same formula EPANET uses, so this checks the implementation and units. |
| Net1 | EpanetSimulator vs WNTRSimulator | Two solvers inside one package. Cross-solver, not independent. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| PASS | 1 H-W head loss 10 l/s, EPANET | 0.755222 | 0.755222 | 5.52463e-07 | 0.001 - | ref 0.7552 m |
| PASS | 1 H-W head loss 10 l/s, WNTR | 0.755228 | 0.755222 | 8.18499e-06 | 0.001 - | ref 0.7552 m |
| PASS | 1 H-W head loss 20 l/s, EPANET | 2.72636 | 2.72635 | 1.22429e-06 | 0.001 - | ref 2.7264 m |
| PASS | 1 H-W head loss 20 l/s, WNTR | 2.72637 | 2.72635 | 4.53508e-06 | 0.001 - | ref 2.7264 m |
| PASS | 1 H-W head loss 40 l/s, EPANET | 9.84215 | 9.84214 | 4.84485e-07 | 0.001 - | ref 9.8421 m |
| PASS | 1 H-W head loss 40 l/s, WNTR | 9.84217 | 9.84214 | 2.51297e-06 | 0.001 - | ref 9.8421 m |
| PASS | 2 Net1 heads, WNTRSimulator vs EpanetSimulator | 306.125 | 306.125 | 3.85345e-05 | 0.01 m | 9 points, 0 outside limit, worst at 10 |
| PASS | 2 Net1 flows, WNTRSimulator vs EpanetSimulator | -0.0483383 | -0.0483382 | 6.86045e-08 | 4.83382e-05 m3/s | 13 links, 0 outside limit, worst (diff/limit) at 110 |
| PASS | 3 Net1 junction mass balance, EPANET | 3.72529e-09 | 0 | 3.72529e-09 | 1e-06 m3/s | 9 points, 0 outside limit, worst at 11 |
| PASS | 3 Net1 junction mass balance, WNTR | -5.20417e-18 | 0 | 5.20417e-18 | 1e-06 m3/s | 9 points, 0 outside limit, worst at 11 |
| CHECK | Defaults | headloss H-W, accuracy 0.001, units in API: SI (m, m3/s) |  |  |   |  |

## Known limits

- Missing 'six' dependency on a clean install (see above).
- API is SI (m, m3/s) even when an .inp file is in US units; WNTR converts on read.
- Default head loss formula is the one in the .inp (H-W for a new model); default accuracy 0.001.

## Notes

None.
