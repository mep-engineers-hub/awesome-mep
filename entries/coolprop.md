# CoolProp

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/CoolProp/CoolProp> |
| What it does | Fluid, refrigerant and humid-air property library. |
| Area | HVAC loads and psychrometrics |
| License | MIT |
| Platform | Library (C++, wrappers); tested from Python |
| Setup difficulty | Easy (pip install CoolProp; Windows wheel) |
| Units | SI (as the tool labels them) |
| Standard and edition | none (equations of state per the tool docs). Citation only. |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 8.1.0 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install CoolProp (wheel; no build) |
| What was run | PropsSI for water and refrigerants, HAPropsSI for humid air. |
| Inputs | Water 0.101325 MPa at 5-95 degC and 1 MPa at 5-175 degC (liquid). R-134a every NIST WebBook saturation row -38.8 to 59.9 degC (241 rows), R-32 -39.3 to 49.9 degC (307 rows). Humid air 10-45 degC dry bulb, RH 20/40/60/80/90 %, 101325 Pa (40 points). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 17 PASS, 5 CHECK, 1 FAIL |

## Result

Ran the hub tool-check kit, batch 2, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Water | iapws 1.5.5 (Python) | Independent code, same IAPWS-95 / IAPWS 2008 / 2011 formulations. Cross-implementation. |
| R-134a, R-32 | NIST Chemistry WebBook SRD 69 saturation tables (saved in references/) | Independent software (REFPROP), same reference equations of state. Same model, independent code and data path. |
| Humid air | psychrolib 2.5.0 | Independent code and a different model (ideal-gas ASHRAE-form psychrometrics, no enhancement factor) vs CoolProp real-gas model. Differences show the model gap, not a CoolProp error. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| PASS | 1 Water density vs iapws IAPWS-95 | 999.522 | 999.522 | 3.04826e-14 | 1e-06 - | 28 points, 0 outside limit, worst at 1.0 MPa 15 degC |
| PASS | 1 Water cp vs iapws IAPWS-95 | 4.1932 | 4.1932 | 3.08462e-11 | 1e-05 - | 28 points, 0 outside limit, worst at 0.101325 MPa 75 degC |
| PASS | 1 Water viscosity vs iapws IAPWS-95 | 0.00151817 | 0.00151817 | 6.02742e-14 | 0.0001 - | 28 points, 0 outside limit, worst at 0.101325 MPa 5 degC |
| PASS | 1 Water conductivity vs iapws IAPWS-95 | 0.673597 | 0.673597 | 1.71578e-13 | 0.0001 - | 28 points, 0 outside limit, worst at 1.0 MPa 175 degC |
| CHECK | 2 R134a NIST rows used | 241 |  |  |   | T range -38.80 to 59.91 degC |
| PASS | 2 R134a p_sat vs NIST | 0.135686 | 0.135686 | 1.81852e-06 | 0.0002 - | 241 points, 0 outside limit, worst at -19.49 degC |
| PASS | 2 R134a rho_liq vs NIST | 1071.39 | 1071.39 | 4.44367e-07 | 0.0002 - | 241 points, 0 outside limit, worst at 56.39 degC |
| PASS | 2 R134a rho_vap vs NIST | 10.4941 | 10.4941 | 3.76654e-07 | 0.0002 - | 241 points, 0 outside limit, worst at -8.82 degC |
| PASS | 2 R134a h_liq vs NIST | 283.127 | 283.127 | 0.000152754 | 0.2 kJ/kg | 241 points, 0 outside limit, worst at 57.29 degC |
| PASS | 2 R134a h_vap vs NIST | 425.755 | 425.755 | 0.000338192 | 0.2 kJ/kg | 241 points, 0 outside limit, worst at 56.93 degC |
| CHECK | 2 R32 NIST rows used | 307 |  |  |   | T range -39.30 to 49.87 degC |
| PASS | 2 R32 p_sat vs NIST | 1.15644 | 1.15644 | 1.80704e-06 | 0.0002 - | 307 points, 0 outside limit, worst at 11.48 degC |
| PASS | 2 R32 rho_liq vs NIST | 1004.84 | 1004.84 | 4.92214e-07 | 0.0002 - | 307 points, 0 outside limit, worst at 13.96 degC |
| PASS | 2 R32 rho_vap vs NIST | 11.3875 | 11.3875 | 5.02508e-07 | 0.0002 - | 307 points, 0 outside limit, worst at -19.44 degC |
| PASS | 2 R32 h_liq vs NIST | 289.774 | 289.774 | 0.000187354 | 0.2 kJ/kg | 307 points, 0 outside limit, worst at 46.58 degC |
| PASS | 2 R32 h_vap vs NIST | 516.782 | 516.781 | 0.000489818 | 0.2 kJ/kg | 307 points, 0 outside limit, worst at 22.08 degC |
| PASS | 3 Humid air W vs psychrolib | 0.0582617 | 0.0579323 | 0.00568598 | 0.01 - | 40 points, 0 outside limit, worst at 45 degC 90% |
| FAIL | 3 Humid air h vs psychrolib | 195.718 | 195.008 | 0.710213 | 0.5 kJ/kg da | 40 points, 3 outside limit, worst at 45 degC 90% |
| PASS | 3 Humid air dew point vs psychrolib | 16.8563 | 16.8422 | 0.0140817 | 0.1 K | 40 points, 0 outside limit, worst at 45 degC 20% |
| PASS | 3 Humid air v vs psychrolib | 0.803699 | 0.80408 | 0.000474438 | 0.005 - | 40 points, 0 outside limit, worst at 10 degC 20% |
| CHECK | 3 Humid air mean |dW|/W | 0.4729% |  |  |   | real-gas + enhancement factor (CoolProp) vs ideal-gas (psychrolib) |
| CHECK | 4 R-410A p_sat at 0 / 40 degC (pseudo-pure, bubble=dew) | 800.7 / 2425.6 |  |  |  kPa | no independent reference in hand; compare with a source you hold |
| CHECK | Reference state | R134a h_liq(0 degC) = 200.0000 kJ/kg |  |  |   | IIR (200 kJ/kg) as WebBook DEF |

## Known limits

- Humid air: the enthalpy FAIL is at 40 degC 90 %, 45 degC 80 % and 45 degC 90 % (0.50 to 0.71 kJ/kg vs psychrolib). Cause: CoolProp includes the water-vapour enhancement factor and real-gas effects; psychrolib does not. Mean humidity-ratio offset 0.47 %. Neither is a code reference; for issued work use the psychrometric method your adopted standard names.
- R-410A and other blends are pseudo-pure fluids (one saturation curve, no glide). Not checked here.
- Refrigerant enthalpy and entropy use the IIR reference state (h = 200 kJ/kg, s = 1 kJ/(kg K) for saturated liquid at 0 degC); other tools may use ASHRAE (0 at -40 degC). Compare differences, not absolute values.
- SI only in PropsSI (K, Pa, J/kg).

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: Run 1 of the humid-air block had a bug in the check script (psychrolib return values read in the wrong order), giving false h and v failures. Fixed the unpacking only; limits unchanged. Run 1 output kept in the hub project files.
