# ht

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/CalebBell/ht> |
| What it does | Heat-transfer library, sister to fluids. |
| Area | Python libraries |
| License | MIT |
| Platform | Python library |
| Setup difficulty | Easy (pip install ht; pure Python) |
| Units | SI only |
| Standard and edition | none (published correlations, cited in the tool docs) |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 1.2.0 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install ht (pure Python) |
| What was run | turbulent_Dittus_Boelter, turbulent_Gnielinski, laminar_T_const, laminar_Q_const, LMTD, effectiveness_from_NTU, Nu_conv_internal. |
| Inputs | Re 1e4 to 1e6, Pr 0.7 to 50 (30 points each). LMTD: 5 temperature sets, counter and parallel. NTU 0.1 to 10, Cr 0 to 1 (35 points each arrangement). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 18 PASS, 1 CHECK |

## Result

Ran the hub tool-check kit, batch 2, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| All correlations | Own implementation of the published equations (Dittus-Boelter 1930 form, Gnielinski 1976, LMTD, effectiveness-NTU analytic forms; laminar 3.66 / 4.36 classical results) | Cross-implementation of the same equations. Checks the code, not the correlation's accuracy against experiments. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| PASS | 1 Dittus-Boelter heating (0.023 Re^0.8 Pr^0.4) vs own | 31.6058 | 31.6058 | 0 | 1e-09 - | 30 points, 0 outside limit, worst at Re=1e+04 Pr=0.7 |
| PASS | 1 Dittus-Boelter cooling (0.023 Re^0.8 Pr^0.3) vs own | 32.7535 | 32.7535 | 0 | 1e-09 - | 30 points, 0 outside limit, worst at Re=1e+04 Pr=0.7 |
| PASS | 1 Gnielinski vs own (fd from smooth-pipe Colebrook) | 29.1957 | 29.1957 | 0 | 1e-09 - | 30 points, 0 outside limit, worst at Re=1e+04 Pr=0.7 |
| CHECK | 1 Nu_conv_internal default method at Re=1e5 Pr=7 (smooth) | Nu = 604.78; Gnielinski = 599.01; Dittus-Boelter = 500.92 |  |  |   | default picks a correlation automatically; state the method you use |
| PASS | 2 Laminar Nu, constant wall temperature | 3.66 | 3.66 | 0 | 0.01 - |  |
| PASS | 2 Laminar Nu, constant heat flux | 4.36364 | 4.36 | 0.00363636 | 0.01 - |  |
| PASS | 3 LMTD counterflow 90/60 vs 20/50 | 40 | 40 | 0 | 1e-12 K |  |
| PASS | 3 LMTD parallel 90/60 vs 20/50 | 30.8339 | 30.8339 | 1.15221e-16 | 1e-12 K |  |
| PASS | 3 LMTD counterflow 80/40 vs 10/30 | 39.1523 | 39.1523 | 0 | 1e-12 K |  |
| PASS | 3 LMTD parallel 80/40 vs 10/30 | 30.8339 | 30.8339 | 1.15221e-16 | 1e-12 K |  |
| PASS | 3 LMTD counterflow 12/7 vs 30/25 | -17.5271 | -17.5271 | 2.02698e-16 | 1e-12 K |  |
| PASS | 3 LMTD counterflow 150/100 vs 25/80 | 72.4713 | 72.4713 | 1.9609e-16 | 1e-12 K |  |
| PASS | 3 LMTD parallel 150/100 vs 25/80 | 57.2962 | 57.2962 | 0 | 1e-12 K |  |
| PASS | 3 LMTD counterflow 60/55 vs 20/30 | 32.4358 | 32.4358 | 0 | 1e-12 K |  |
| PASS | 3 LMTD parallel 60/55 vs 20/30 | 31.9146 | 31.9146 | 1.11319e-16 | 1e-12 K |  |
| PASS | 4 Effectiveness counterflow vs own analytic | 0.0951626 | 0.0951626 | 0 | 1e-09 - | 35 points, 0 outside limit, worst at NTU=0.1 Cr=0 |
| PASS | 4 Effectiveness parallel vs own analytic | 0.0951626 | 0.0951626 | 0 | 1e-09 - | 35 points, 0 outside limit, worst at NTU=0.1 Cr=0 |
| PASS | 4 Effectiveness within 0-1 on the grid | 1 | 1 |  |   |  |
| PASS | 4 Effectiveness rises with NTU | 1 | 1 |  |   |  |

## Known limits

- Nu_conv_internal picks a correlation automatically; at Re 1e5, Pr 7 it returned 604.8 vs Gnielinski 599.0 and Dittus-Boelter 500.9. State the method you use.
- LMTD accepts physically impossible inputs without a warning (one test set with hot inlet below cold outlet returned a negative LMTD).
- SI only.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: No published worked example used, so this is not a Validated candidate.
