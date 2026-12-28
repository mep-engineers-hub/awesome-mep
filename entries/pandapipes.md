# pandapipes

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/e2nIEE/pandapipes> |
| What it does | Steady-state solver for looped pipe networks (water, gas, heat). |
| Area | Duct and pipe sizing |
| License | BSD-3-Clause |
| Platform | Python library |
| Setup difficulty | Easy (pip install pandapipes) |
| Units | SI (as the tool labels them) |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.19.0 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install pandapipes (pulls pandapower, numpy, scipy, pandas) |
| What was run | Steady pipeflow on a single pipe and on two parallel pipes, built-in 'water' fluid at 20 degC. |
| Inputs | Single pipe ID 0.1 m, 100 m, roughness 0.045 mm, 2/5/10/20 l/s. Parallel pipes 100 m and 300 m, same pipe, 10 l/s total. |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 4 PASS, 3 CHECK |

## Result

Ran the hub tool-check kit, batch 2, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Pressure drop and flow split | Own Darcy-Weisbach with own Colebrook solution, using the density and viscosity pandapipes reports | Independent code, textbook equations. Isolates the solver from the fluid data. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| PASS | 1 dP DN100 100 m, friction_model=colebrook vs own D-W + Colebrook | 58747.5 | 58769.7 | 0.000377542 | 0.001 - | 4 points, 0 outside limit, worst at 20 l/s |
| CHECK | 1 Fluid properties pandapipes used at 20 degC | rho=998.175 kg/m3, mu=9.9864e-04 Pa s |  |  |   | pandapipes built-in 'water' fluid |
| CHECK | 2 Default friction model: dP difference vs Colebrook | 2 l/s: -26.21 %; 5 l/s: -19.58 %; 10 l/s: -13.84 %; 20 l/s: -8.85 % |  |  |   | default model, see Known limits |
| PASS | 3 Parallel pipes: flow in 100 m branch | 0.00645262 | 0.00645254 | 1.18884e-05 | 0.001 - |  |
| PASS | 3 Parallel pipes: flow in 300 m branch | 0.00354738 | 0.00354746 | 2.1624e-05 | 0.001 - |  |
| PASS | 4 Mass balance at junction 1 (kg/s) | 9.98175 | 9.98175 | 1.77636e-15 | 9.98175e-06 kg/s |  |
| CHECK | pipeflow defaults | {} |  |  |   |  |

## Known limits

- DEFAULT FRICTION MODEL IS NIKURADSE (fully rough), not Colebrook. On this pipe the default gives 9 to 26 % LOWER pressure drop than Colebrook (2 l/s: -26.2 %, 5: -19.6 %, 10: -13.8 %, 20: -8.9 %). Unconservative for pump head. Pass friction_model='colebrook' (or 'swamee-jain') for building services water.
- diameter_m is deprecated in this version (warning); use inner_diameter_mm.
- Built-in water fluid: rho 998.175 kg/m3, mu 9.9864e-4 Pa s at 20 degC (property source not checked here).

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: The 'pipeflow defaults' row printed empty because pipeflow takes keyword options. The default friction model was read from the installed source, pandapipes/pf/pipeflow_setup.py line 35 (default_options friction_model = Nikuradse), and confirmed in a run (net._options).
