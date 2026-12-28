# pint

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/hgrecco/pint> |
| What it does | Units library for SI and inch-pound quantities. |
| Area | Python libraries |
| License | BSD-3-Clause |
| Platform | Python library |
| Setup difficulty | Easy (pip install Pint; pure Python) |
| Units | SI and inch-pound |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.26.2 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install pint (pure Python) |
| What was run | UnitRegistry conversions to SI and back; temperature offsets. |
| Inputs | One unit of each: in, ft, lb, US gal, US gpm, cfm, Btu, Btu/h, ton of refrigeration, hp, psi, inch of water (conventional, 4 degC, 60 degF), foot of water, Btu/(lb degF), Btu ft/(h ft2 degF), Btu/(h ft2 degF). Temperatures -40, 32, 212 degF. |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 46 PASS, 2 FAIL, 2 CHECK |

## Result

Ran the hub tool-check kit, batch 2, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Conversion factors | NIST SP 811 (2008, web), Appendix B.8 (saved in references/) | Independent published source. Bold (exact) factors held to 1e-12; rounded factors to half a unit of the last printed digit. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| PASS | 1 inch (in) -> m (exact) | 0.0254 | 0.0254 | 1.36592e-16 | 1e-12 - | pint unit 'inch' |
| PASS | 3 Round trip inch | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 foot (ft) -> m (exact) | 0.3048 | 0.3048 | 1.82123e-16 | 1e-12 - | pint unit 'foot' |
| PASS | 3 Round trip foot | 1 | 1 | 1.11022e-16 | 1e-14 - |  |
| PASS | 1 pound (avoirdupois) (lb) -> kg (rounded) | 0.453592 | 0.453592 | 6.61387e-08 | 1.10231e-07 - | pint unit 'pound' |
| PASS | 3 Round trip pound | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 gallon (U.S.) (gal) -> m**3 (rounded) | 0.00378541 | 0.00378541 | 5.70612e-08 | 1.32086e-07 - | pint unit 'gallon' |
| PASS | 3 Round trip gallon | 1 | 1 | 2.22045e-16 | 1e-14 - |  |
| PASS | 1 gallon (U.S.) per minute (gpm) -> m**3/s (rounded) | 6.30902e-05 | 6.30902e-05 | 5.70612e-08 | 7.92516e-08 - | pint unit 'gallon/minute' |
| PASS | 3 Round trip gallon/minute | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 cubic foot per minute (ft3/min) -> m**3/s (rounded) | 0.000471947 | 0.000471947 | 9.15356e-08 | 1.05944e-07 - | pint unit 'ft**3/minute' |
| PASS | 3 Round trip ft**3/minute | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 British thermal unitIT(BtuIT) -> J (rounded) | 1055.06 | 1055.06 | 0 | 4.73908e-07 - | pint unit 'Btu' |
| PASS | 3 Round trip Btu | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 British thermal unitIT per hour (BtuIT/h) -> W (rounded) | 0.293071 | 0.293071 | 3.79127e-08 | 1.70607e-07 - | pint unit 'Btu/hour' |
| PASS | 3 Round trip Btu/hour | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 ton of refrigeration (12 000 BtuIT/h) -> W (rounded) | 3516.85 | 3516.85 | 9.47817e-08 | 1.42173e-07 - | pint unit 'refrigeration_ton' |
| PASS | 3 Round trip refrigeration_ton | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 horsepower (550 ft · lbf/s) (hp) -> W (rounded) | 745.7 | 745.7 | 3.81088e-08 | 6.70511e-08 - | pint unit 'hp' |
| PASS | 3 Round trip hp | 1 | 1 | 1.11022e-16 | 1e-14 - |  |
| PASS | 1 pound-force per square inch (psi) (lbf/in2) -> Pa (rounded) | 6894.76 | 6894.76 | 4.25205e-08 | 7.25189e-08 - | pint unit 'psi' |
| PASS | 3 Round trip psi | 1 | 1 | 2.22045e-16 | 1e-14 - |  |
| PASS | 1 inch of water, conventional (inH2O) -> Pa (rounded) | 249.089 | 249.089 | 4.01463e-08 | 2.00732e-07 - | pint unit 'inch_H2O' |
| PASS | 3 Round trip inch_H2O | 1 | 1 | 1.11022e-16 | 1e-14 - |  |
| PASS | 1 inch of water (39.2 °F) -> Pa (rounded) | 249.082 | 249.082 | 2.58909e-07 | 2.00737e-06 - | pint unit 'inch_H2O_4C' |
| PASS | 3 Round trip inch_H2O_4C | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 inch of water (60 °F) -> Pa (rounded) | 248.84 | 248.84 | 2.82024e-07 | 2.00932e-05 - | pint unit 'inch_H2O_60F' |
| PASS | 3 Round trip inch_H2O_60F | 1 | 1 | 2.22045e-16 | 1e-14 - |  |
| PASS | 1 foot of water, conventional (ftH2O) -> Pa (rounded) | 2989.07 | 2989.07 | 2.67642e-08 | 1.67276e-07 - | pint unit 'foot_H2O' |
| PASS | 3 Round trip foot_H2O | 1 | 1 | 2.22045e-16 | 1e-14 - |  |
| FAIL | 1 British thermal unitIT per pound degree Fahrenheit -> J/(kg*K) (exact) | 4186.8 | 4186.8 | 1.39689e-07 | 1e-12 - | pint unit 'Btu/(lb*delta_degF)' |
| PASS | 3 Round trip Btu/(lb*delta_degF) | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 British thermal unitIT per pound degree Fahrenheit -> J/(kg*K) (exact) | 4186.8 | 4186.8 | 0 | 1e-12 - | pint unit 'Btu_it/(lb*delta_degF)' |
| PASS | 3 Round trip Btu_it/(lb*delta_degF) | 1 | 1 | 0 | 1e-14 - |  |
| PASS | 1 British thermal unitIT(BtuIT) -> J (rounded) | 1055.06 | 1055.06 | 1.39689e-07 | 4.73908e-07 - | pint unit 'Btu_it' |
| PASS | 3 Round trip Btu_it | 1 | 1 | 2.22045e-16 | 1e-14 - |  |
| PASS | 1 British thermal unitIT foot per hour square foot degree Fahrenheit -> W/(m*K) (rounded) | 1.73073 | 1.73073 | 5.30777e-08 | 2.88895e-07 - | pint unit 'Btu*ft/(hour*ft**2*delta_degF)' |
| PASS | 3 Round trip Btu*ft/(hour*ft**2*delta_degF) | 1 | 1 | 2.22045e-16 | 1e-14 - |  |
| FAIL | 1 British thermal unitIT per hour square foot degree Fahrenheit -> W/(m**2*K) (rounded) | 5.67826 | 5.67826 | 1.99763e-07 | 8.80551e-08 - | pint unit 'Btu/(hour*ft**2*delta_degF)' |
| PASS | 3 Round trip Btu/(hour*ft**2*delta_degF) | 1 | 1 | 2.22045e-16 | 1e-14 - |  |
| PASS | 2 -40.0 degF to degC | -40 | -40 | 2.84217e-14 | 1e-09 K |  |
| PASS | 2 -40.0 degF to K | 233.15 | 233.15 | 0 | 1e-09 K |  |
| PASS | 2 32.0 degF to degC | 5.68434e-14 | 0 | 5.68434e-14 | 1e-09 K |  |
| PASS | 2 32.0 degF to K | 273.15 | 273.15 | 5.68434e-14 | 1e-09 K |  |
| PASS | 2 212.0 degF to degC | 100 | 100 | 5.68434e-14 | 1e-09 K |  |
| PASS | 2 212.0 degF to K | 373.15 | 373.15 | 0 | 1e-09 K |  |
| PASS | 2 Interval 1 delta_degF to K | 0.555556 | 0.555556 | 0 | 1e-12 - |  |
| CHECK | 2 Offset-unit arithmetic | 10 degC * 2 raises OffsetUnitCalculusError |  |  |   | pint blocks ambiguous offset-unit math by default (safe) |
| CHECK | Default 'gallon' and 'Btu' | gallon = 3.785412 L; Btu = 1055.056000 J |  |  |   | pint 'gallon' is US liquid; pint 'Btu' = Btu_iso = 1055.056 J, NOT the IT Btu (pint 'Btu_it' = 1055.05585262 J) |
| PASS | 1 ton of refrigeration as 12000 Btu_it/hour -> W (rounded) | 3516.85 | 3516.85 | 4.49076e-08 | 1.42173e-07 - | built from Btu_it |

## Known limits

- pint 'Btu' is Btu_iso = 1055.056 J, not the IT Btu (1055.05585262 J, pint 'Btu_it'). Effect 1.3e-7 relative: negligible for design, but it FAILS exact checks: Btu/(lb degF) gives 4186.8006 instead of exactly 4186.8, and Btu/(h ft2 degF) gives 5.6782641 vs SP 811 5.678263. With 'Btu_it' both match. Use 'Btu_it' where exact IT values matter.
- 'refrigeration_ton' is built on Btu_iso (3516.8533 W); 12000 Btu_it/h gives 3516.8528 W. Both round to SP 811's 3516.853.
- Inch of water names: 'inch_H2O' (conventional), 'inch_H2O_4C' (39.2 degF), 'inch_H2O_60F'. There is no '_39F' name.
- Offset units are guarded: 10 degC * 2 raises OffsetUnitCalculusError (safe default). Use delta_degF / delta_degC for differences.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: Run 1 had three SKIP rows (the saved SP 811 page uses non-breaking spaces, so labels did not match) and one wrong unit name chosen by the check author ('inch_H2O_39F'). Run 2 added a 'Btu_it' comparison row and had one malformed unit expression. Fixed in the script only; limits unchanged. Run outputs kept in the hub project files.
