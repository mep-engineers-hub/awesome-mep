# ezdwg

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/monozukuri-ai/ezdwg> |
| What it does | Reads DWG files from Python. Small repo. |
| Area | CAD/BIM data exchange |
| License | MIT |
| Platform | Python library (Rust core) |
| Setup difficulty | Easy (pip install ezdwg; Windows wheel) |
| Units | Drawing units |
| Standard and edition | none |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.24.0 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install ezdwg (abi3 wheel) |
| What was run | ezdwg.read() on LibreDWG sample drawings; modelspace entities, layers, LINE and ARC geometry. |
| Inputs | LibreDWG test/test-data example_2000.dwg, example_2018.dwg (paired DXF files) and example_r14.dwg, commit 36803bb, fetched by fetch_data.py with sha256. |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 4 CHECK, 2 FAIL, 4 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Entities, layers, geometry | ezdxf 1.4.5 reading the DXF that sits beside each DWG in the LibreDWG test data | Independent reader and a different file format. Provenance of the DXF pair not confirmed (assumed exported from the same drawing). |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.24.0 |  |  |  | reference reader ezdxf 1.4.5 |
| FAIL | 6a 2000: entity count per type, ezdwg vs ezdxf on paired DXF | 0 | 1 |  |  | ezdwg 67 / ezdxf 68; differing types (ezdwg, ezdxf): {'ACAD_TABLE': (0, 1), 'ARC_DIMENSION': (0, 1), 'ATTRIB': (2, 0), 'LIGHT': (0, 1), 'POLYLINE': (0, 2), 'POLYLINE_3D': (1, 0), 'POLYLINE_PFACE': (1, 0)} |
| CHECK | 6a-diag 2000: after POLYLINE_* -> POLYLINE and ATTRIB (owned by INSERT) left out | {'ACAD_TABLE': (0, 1), 'ARC_DIMENSION': (0, 1), 'LIGHT': (0, 1)} |  |  |  |  |
| PASS | 6b 2000: layer name sets equal | 1 | 1 |  |  | only ezdwg: []; only ezdxf: [] |
| PASS | 6c 2000: LINE/ARC/CIRCLE geometry matched by handle (10 entities, 0 unmatched) | 5.45697e-12 | 0 | 5.45697e-12 | 1e-06 drawing units | file has no CIRCLE; ARC used as the curved entity. Matched by handle, not by order |
| FAIL | 6a 2018: entity count per type, ezdwg vs ezdxf on paired DXF | 0 | 1 |  |  | ezdwg 67 / ezdxf 68; differing types (ezdwg, ezdxf): {'ACAD_TABLE': (0, 1), 'ARC_DIMENSION': (0, 1), 'ATTRIB': (2, 0), 'LIGHT': (0, 1), 'POLYLINE': (0, 2), 'POLYLINE_3D': (1, 0), 'POLYLINE_PFACE': (1, 0)} |
| CHECK | 6a-diag 2018: after POLYLINE_* -> POLYLINE and ATTRIB (owned by INSERT) left out | {'ACAD_TABLE': (0, 1), 'ARC_DIMENSION': (0, 1), 'LIGHT': (0, 1)} |  |  |  |  |
| PASS | 6b 2018: layer name sets equal | 1 | 1 |  |  | only ezdwg: []; only ezdxf: [] |
| PASS | 6c 2018: LINE/ARC/CIRCLE geometry matched by handle (10 entities, 0 unmatched) | 5.45697e-12 | 0 | 5.45697e-12 | 1e-06 drawing units | file has no CIRCLE; ARC used as the curved entity. Matched by handle, not by order |
| CHECK | 6d example_r14.dwg opens | 64 entities, version AC1014 |  |  |  | [('LWPOLYLINE', 11), ('INSERT', 10), ('DIMENSION', 9), ('LINE', 8), ('3DFACE', 2)] |

## Known limits

- Silently leaves out three modelspace entities that the DXF holds: ACAD_TABLE, ARC_DIMENSION and LIGHT (67 vs 68). Counts per type therefore FAIL on both files.
- Names differ from DXF: POLYLINE_3D and POLYLINE_PFACE instead of POLYLINE; ATTRIB entities are listed in modelspace instead of under their INSERT.
- Where it reads them, LINE and ARC geometry matches ezdxf to 5e-12 drawing units and layer names match.
- R14 file opens (64 entities); no DXF pair to compare.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: The sample files have no CIRCLE, so ARC was used; entities were matched by handle (both logged in the pre-registration addendum).
