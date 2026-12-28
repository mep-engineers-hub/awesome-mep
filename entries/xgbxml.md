# xgbxml

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/stevenkfirth/xgbxml> |
| What it does | Create and edit gbXML; inactive since 2023. |
| Area | CAD/BIM data exchange |
| License | MIT |
| Platform | Python library |
| Setup difficulty | Medium (pip install xgbxml; dependencies not declared, install lxml yourself) |
| Units | As stored in the gbXML file |
| Standard and edition | gbXML schema 6.01. Citation only. |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.0.10 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install xgbxml lxml triangle. xgbxml declares no dependencies but imports lxml and triangle, so a clean install fails on import until both are added. |
| What was run | create_gbXML(); campus, building, space, construction, six surfaces with PlanarGeometry; validate with lxml against the official gbXML 6.01 XSD; get_area; save and reload. |
| Inputs | Box 5 x 4 x 3 m (floor, roof, four walls). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 3 CHECK, 3 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Schema | gbXML 6.01 XSD from GreenBuildingXML/gbXML-Schema at commit 4541f22 (sha256 checked) | Independent published schema. |
| Areas | Hand-calculated rectangle areas | The hub check's own calculation. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.0.10 |  |  |  |  |
| PASS | 8a gbXML built with xgbxml validates against official gbXML 6.01 XSD | 1 | 1 |  |  |  |
| PASS | 8b surface get_area vs analytic | 20 | 20 | 0 | rel 1e-09 | 6 points, 0 outside limit, worst at floor |
| PASS | 8c save and reload: surface ids and areas equal | 1 | 1 |  |  | 6 -> 6 surfaces |
| CHECK | 8-diag set_shell with an open 4-point loop | 3 vertices kept, area 10.0 m2 (20 expected) |  |  |  | no warning or error raised |
| CHECK | 8d declared dependencies (Requires-Dist) | none |  |  |  | package imports lxml and triangle at run time |

## Known limits

- set_shell() expects a closed point list (first point repeated) and silently drops the last point if it is not closed: a 4-point open loop keeps 3 vertices and returns half the area, with no warning.
- The 6.01 schema requires Surface/@constructionIdRef; xgbxml does not add or enforce it, so a file can be built that fails validation.
- Undeclared dependencies (lxml, triangle).

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: RUN1 built surfaces without constructionIdRef and with open loops (8a and 8b FAIL). RUN2 closed the loops and added a Construction (inputs only, logged in the pre-registration addendum). RUN1 output kept.
