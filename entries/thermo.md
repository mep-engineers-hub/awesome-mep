# thermo

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/CalebBell/thermo> |
| What it does | Thermodynamic properties of chemicals and mixtures, sister to fluids and ht. |
| Area | Python libraries |
| License | MIT |
| Platform | Python library |
| Setup difficulty | Easy (pip install thermo) |
| Units | SI only |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.6.1 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install thermo |
| What was run | Chemical('water') liquid properties; Mixture('air') gas properties. |
| Inputs | Liquid water 10-90 degC at 101325 Pa (9 points). Air -10 to 50 degC at 101325 Pa (7 points). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 8 PASS, 2 CHECK |

## Result

Ran the hub tool-check kit, batch 2, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Water | iapws 1.5.5 | Independent code. thermo's water methods are fits to the reference EOS and REFPROP (HEOS_FIT, REFPROP_FIT), so agreement is close. |
| Air | CoolProp 8.1.0 'Air' (Lemmon pseudo-pure EOS) | Independent code and model: thermo builds air from N2/Ar/O2 with ideal-gas volume and mixing rules (Brokaw viscosity, Lindsay-Bromley conductivity). thermo did not call CoolProp (method names recorded). |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| PASS | 1 Water liquid density vs iapws | 998.208 | 998.207 | 6.66102e-07 | 0.002 - | 9 points, 0 outside limit, worst at 20 degC |
| PASS | 1 Water liquid cp vs iapws | 4.19006 | 4.19007 | 1.37923e-06 | 0.01 - | 9 points, 0 outside limit, worst at 70 degC |
| PASS | 1 Water liquid viscosity vs iapws | 0.000466035 | 0.000466035 | 3.25701e-14 | 0.02 - | 9 points, 0 outside limit, worst at 60 degC |
| PASS | 1 Water liquid conductivity vs iapws | 0.578777 | 0.578777 | 4.89146e-14 | 0.02 - | 9 points, 0 outside limit, worst at 10 degC |
| CHECK | 1 Water methods chosen | rho HEOS_FIT, cp HEOS_FIT, mu REFPROP_FIT, k REFPROP_FIT |  |  |   | fits to reference EOS / REFPROP built into thermo; CoolProp not called |
| PASS | 2 Air density vs CoolProp Air | 1.34109 | 1.34239 | 0.000972379 | 0.002 - | 7 points, 0 outside limit, worst at -10 degC |
| PASS | 2 Air cp vs CoolProp Air | 1003.61 | 1005.57 | 0.00194958 | 0.01 - | 7 points, 0 outside limit, worst at -10 degC |
| PASS | 2 Air viscosity vs CoolProp Air | 1.96349e-05 | 1.96352e-05 | 2.01917e-05 | 0.02 - | 7 points, 0 outside limit, worst at 50 degC |
| PASS | 2 Air conductivity vs CoolProp Air | 0.0232433 | 0.0235907 | 0.0147272 | 0.03 - | 7 points, 0 outside limit, worst at -10 degC |
| CHECK | 2 Air model | Mixture('air') = N2/Ar/O2 mole fractions [0.7812, 0.00921, 0.2096]; mixing rules V LINEAR_MISSING_IDEAL, cp LINEAR, mu BROKAW, k LINDSAY_BROMLEY |  |  |   | density is ideal gas; CoolProp not called |

## Known limits

- Air density is ideal gas (0.10 % low at -10 degC vs real-gas EOS); conductivity up to 1.5 % low (Lindsay-Bromley mixing). Fine for HVAC duct work; state it if you quote it.
- Property method is chosen automatically and can change if CoolProp is installed or with versions; record the method names.
- The Chemical class is the older API; newer code uses ChemicalConstantsPackage / flashers.

## Notes

None.
