# RTHYM-MOC

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/jlillywh/RTHYM-MOC> |
| What it does | Water-hammer transient analysis by the method of characteristics. |
| Area | Duct and pipe sizing |
| License | MIT |
| Platform | Python |
| Setup difficulty | Easy on Windows (cp312 wheel); Medium elsewhere (C++ build) |
| Units | US units inside; SI conversion helpers |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.4.1 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install rthym-moc==0.4.1 (Windows cp312 wheel; on Linux cp313 it builds from source with a C++ compiler) |
| What was run | MOCSolver: reservoir - pipe - valve - short pipe - reservoir, instant valve closure in one time step (dt 0.001 s, 4 s run), rigid pipe and steel pipe. |
| Inputs | P1 1000 m, D 300 mm, Hazen-Williams C 150, initial flow 0.0707 m3/s (V0 1.000 m/s); P2 10 m; reservoirs 200 m and 195 m. Steel: E 200 GPa, nu 0.3, wall 6.35 mm. |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 8 CHECK, 1 SKIP, 2 FAIL, 1 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Head rise | Joukowsky dH = a V0 / g, g = 9.80665 m/s2 | The hub check's own calculation from the textbook relation. Independent of the code, same physics. |
| Wave period | 4 L / a for a reservoir-pipe-closed valve line | The hub check's own calculation. Independent of the code. |
| Steel wave speed | Korteweg thin-wall formula with water bulk modulus and sound speed from iapws 1.5.5 (IAPWS-95) at 20 degC | Independent calculation; the tool uses its own a0 and restraint factor, so this is a CHECK, not pass/fail. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.4.1 |  |  |  |  |
| SKIP | 1a rigid default wave speed (E=0) |  |  |  |  | 0.4.1 run() returns no pipe_wave_speed_* keys; README documents them (CHANGELOG: added in 0.4.2, not on PyPI) |
| CHECK | 1b reference wave speed used | 1219.2 m/s (README rigid default; adjusted value not exposed); Courant-snapped 1219.512 m/s with dt=0.001 s, N=820 |  |  |  |  |
| CHECK | 1b initial state | V0=1.00021 m/s, H0(valve)=196.2334 m |  |  |  |  |
| FAIL | 1b max head rise at valve vs Joukowsky a*V0/g | 280.26 | 124.35 | 1.2538 | rel 0.02 | max over run; includes line packing from friction; a as in the row above |
| CHECK | 1b-diag immediate rise / Joukowsky | 1.32247 |  |  |  |  |
| FAIL | 1c period of first pressure cycle vs 4L/a | nan | 3.28084 | nan | rel 0.02 | upward crossings at [np.float64(0.002)]; L=1000 m |
| PASS | 1e results finite and keys present | 1 | 1 |  |  |  |
| CHECK | 1d-diag steel run differs from rigid run | 1 |  |  |  | max /H_steel - H_rigid/ = 0.581 m; False means E, nu, wall thickness had no effect |
| CHECK | 1d Korteweg steel (thin wall c1=1) | tool nan m/s (from 4L/T) vs ref 1203.08 m/s, gap +nan % |  |  |  | a0 and K from iapws 20 degC; tool uses its own a0 and factor |
| CHECK | 1d Korteweg steel (anchored, no axial movement c1=1-nu^2) | tool nan m/s (from 4L/T) vs ref 1222.00 m/s, gap +nan % |  |  |  | a0 and K from iapws 20 degC; tool uses its own a0 and factor |
| CHECK | 1d Korteweg steel (expansion joints c1=1-nu/2) | tool nan m/s (from 4L/T) vs ref 1235.11 m/s, gap +nan % |  |  |  | a0 and K from iapws 20 degC; tool uses its own a0 and factor |

## Known limits

- PyPI 0.4.1 (03.06.2026) is behind the GitHub code (0.4.2 on 14.08.2026 and later). The README documents pipe_wave_speed_* result keys and get_grid_report(); 0.4.1 has neither.
- MAJOR: on PyPI 0.4.1 the valve head does not hold the Joukowsky plateau after an instant closure. It jumps by 1.32 x aV0/g and then keeps rising to 2.25 x aV0/g with no return wave inside 4 s (1b and 1c FAIL). The README's own example network shows the same rise on 0.4.1. The GitHub head (0.4.2, commit f78f8ab, built from source in the cloud) behaves physically: immediate rise 1.014 x aV0/g, period 3.282 s vs 4L/a 3.280 s (PASS). Do not use PyPI 0.4.1 for surge work.
- Even on 0.4.2 the max-over-run head rise is 5.2 % above aV0/g (1b FAIL at the 2 % limit). The immediate rise is within 1.4 %; the rest is line packing from friction. The limit was set on the max, so the FAIL stands.
- Wave speed for steel on 0.4.2: 1220.6 m/s vs Korteweg 1203.1 (c1 = 1), 1222.0 (anchored, c1 = 1 - nu2), 1235.1 (expansion joints). Closest to the anchored case. State the restraint case you design for.
- Column separation: with the reservoirs at 50 m / 45 m the valve node cavitated (min head -9.9 m). Joukowsky and 4L/a references do not apply then.
- The solver works in US units inside; node_si / pipe_si / results_to_si convert. Hazen-Williams C is the roughness input.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: RUN1 had a script bug (read wave-speed keys that 0.4.1 lacks; period counted noise crossings). RUN2 showed cavitation at the valve, so RUN3 raised both reservoirs by 150 m (input change only, logged in the pre-registration addendum). RUN3 period detector still counted from the wrong first crossing; RUN4 counts the closure jump as the first upward crossing. All run outputs are kept in the hub project files. Cloud figures also include a second column on the GitHub head 0.4.2; this kit runs PyPI 0.4.1 only.
