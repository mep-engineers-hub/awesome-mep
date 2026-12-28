# psychrochart

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/azogue/psychrochart> |
| What it does | Draws psychrometric charts with overlays of points, lines and zones. |
| Area | HVAC loads and psychrometrics |
| License | MIT |
| Platform | Python library |
| Setup difficulty | Easy (pip install psychrochart) |
| Units | SI or IP (selectable) |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.11.1 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install psychrochart (pure Python; pulls matplotlib, pydantic, psychrolib) |
| What was run | PsychroChart.create() default chart (0-50 degC, sea level), process_chart(), make_svg(), save PNG. |
| Inputs | Default chart; saturation curve and RH 50 % curve data, 51 points each. |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 3 CHECK, 4 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Saturation curve | CoolProp 8.1.0 HAPropsSI (real-gas humid air with enhancement factor) | Independent code and model. |
| Saturation and RH 50 % curves | psychrolib 2.5.0 direct calls | Same library psychrochart uses underneath: consistency only, not independent. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.11.1 |  |  |  | psychrolib 2.5.0, CoolProp 8.1.0 |
| CHECK | chart pressure | 101325 |  |  |  | default chart, altitude 0 m |
| CHECK | 4 saturation points used | 51 |  |  |  | T 0 to 50 degC |
| PASS | 4a saturation W vs CoolProp HAPropsSI | 0.0863267 | 0.0868629 | 0.00617265 | rel 0.01 | 51 points, 0 outside limit, worst at 50.00 degC |
| PASS | 4b saturation W vs psychrolib direct (class C) | 0.0256167 | 0.0256167 | 2.70874e-16 | rel 1e-06 | 51 points, 0 outside limit, worst at 29.00 degC |
| PASS | 4c RH 50 % curve W vs psychrolib direct (class C) | 0.0177655 | 0.0177655 | 3.90583e-16 | rel 1e-06 | 51 points, 0 outside limit, worst at 35.00 degC |
| PASS | 4d SVG and PNG render | 1 | 1 |  |  | svg 122473 chars, png 792993 bytes |

## Known limits

- Chart humidity ratio follows psychrolib (ideal-gas, no enhancement factor): up to 0.62 % below CoolProp at 50 degC saturation. Inside the 1 % limit.
- Default chart is sea level; set altitude or pressure for sites above sea level.
- Curves only; no process or coil calculations are checked.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: All rows passed on the first run.
