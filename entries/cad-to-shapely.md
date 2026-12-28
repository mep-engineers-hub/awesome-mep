# cad-to-shapely

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/aegis1980/cad-to-shapely> |
| What it does | Turns DXF geometry into shapely polygons, for example room outlines. |
| Area | CAD/BIM data exchange |
| License | MIT |
| Platform | Python library |
| Setup difficulty | Easy (pip install cad_to_shapely) |
| Units | Drawing units |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.3.3 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install cad-to-shapely (pure Python; pulls ezdxf, shapely, geomdl) |
| What was run | DxfImporter(file).process(), cleanup() (polygonize), utils.find_holes() on DXF files written with ezdxf. |
| Inputs | Closed LWPOLYLINE rectangle 5 x 4 m, L-shape, rectangle with a 1 x 1 m hole, circle r 1 m, closed polyline with one semicircular bulge. |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 2 CHECK, 5 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Areas | Hand-calculated polygon, circle and semicircle areas | The hub check's own calculation. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.3.3 |  |  |  | DXF files written with ezdxf 1.4.5 |
| PASS | 7a rectangle 5 x 4 m | 20 | 20 | 0 | rel 1e-09 | 1 polygon(s) from polygonize; area of find_holes() result (largest shape minus holes) |
| PASS | 7a L-shape | 14 | 14 | 0 | rel 1e-09 | 1 polygon(s) from polygonize; area of find_holes() result (largest shape minus holes) |
| PASS | 7a room 5 x 4 m with 1 x 1 m shaft hole | 19 | 19 | 0 | rel 1e-09 | 2 polygon(s) from polygonize; area of find_holes() result (largest shape minus holes) |
| PASS | 7b circle r 1 m | 3.14143 | 3.14159 | 5.07688e-05 | rel 0.01 | 1 polygon(s) from polygonize; area of find_holes() result (largest shape minus holes) |
| PASS | 7c polyline with semicircular bulge end (4 x 2 m + half circle r 1 m) | 9.57072 | 9.5708 | 8.33237e-06 | rel 0.01 | 1 polygon(s) from polygonize; area of find_holes() result (largest shape minus holes) |
| CHECK | 7-diag import style | package appends its own folder to sys.path and imports top-level 'utils', 'geometry', 'dxf', 'svg' |  |  |  | name clash risk with a user's own utils.py or geometry.py |

## Known limits

- Arcs and circles are faceted (1 degree per segment by default): circle area 5e-5 low, bulge 8e-6 low.
- cleanup() and find_holes() are marked deprecated in favour of polygonize() / filter_polygons().
- The package adds its own folder to sys.path and imports top-level modules named utils, geometry, dxf and svg. A user's own utils.py or geometry.py can clash with it.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: RUN1 had a script bug (find_holes returns one Polygon; the script iterated it). Fixed in the script only; output kept.
