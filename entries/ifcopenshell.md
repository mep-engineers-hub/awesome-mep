# IfcOpenShell

> **Unverified. Not for stamped or issued work. Check against the adopted code edition.**

| Field | Value |
| --- | --- |
| Link | <https://github.com/IfcOpenShell/IfcOpenShell> |
| What it does | IFC library and geometry engine; the repo also holds Bonsai, the Blender BIM add-on. |
| Area | CAD/BIM data exchange |
| License | LGPL-3.0 (flag in the index) |
| Platform | Library (C++, Python); tested from Python |
| Setup difficulty | Easy (pip install ifcopenshell; Windows wheel) |
| Units | As stored in the IFC file |
| Standard and edition | IFC schema as named in the file. Citation only. |
| Tier | Tried |
| Tested by | HusseinRagab |
| Test date | 28.12.2026 |
| Version tested | 0.9.0.post1 (Windows-11-10.0.26300-SP0, Python 3.12.3) |
| Worked example | n/a |
| Install | pip install ifcopenshell (binary wheel) |
| What was run | ifcopenshell.api: new IFC4 file, two IfcDuctSegment extrusions with Pset_DuctSegmentCommon; geom.create_shape + util.shape.get_volume; write and re-open; ifcopenshell.validate. |
| Inputs | Rectangular duct 600 x 400 mm x 3 m; round duct D 250 mm x 3 m. Project length unit millimetre (api default). |
| Limits | Fixed before the first run in the hub check kit's pre-registration file; not changed. |
| Summary | 3 CHECK, 4 PASS |

## Result

Ran the hub tool-check kit, batch 3, on Windows: Windows-11-10.0.26300-SP0, Python 3.12.3, 28.12.2026. The check scripts were written by Claude for the hub and run by Hussein; they are not yet published in `checks/`. The same kit gave the same statuses in a Linux cloud run (26.12.2026) and an earlier Windows run by Claude on the same day (largest difference 7.8e-12 relative). PASS and FAIL are against limits fixed before the first run; CHECK rows are values for the reader to compare with a source they hold.

## References and independence

| Check | Reference | Independent? |
| --- | --- | --- |
| Volumes | Prism and cylinder formulas | The hub check's own calculation. |
| Round trip | The file's own content before writing | Consistency. |

## Result rows

| Status | Check | Tool | Reference | Worst difference | Limit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| CHECK | version | 0.9.0.post1 |  |  |  |  |
| PASS | 5a rectangular duct 600x400 mm x 3 m volume | 0.72 | 0.72 | 0 | rel 1e-06 |  |
| PASS | 5b round duct 250 mm x 3 m volume vs pi r2 L | 0.146516 | 0.147262 | 0.00506923 | rel 0.01 |  |
| CHECK | 5b tessellation gap | -0.507 % |  |  |  | faceted circle; default geometry settings |
| PASS | 5d stored extrusion Depth in project units (mm) | 3000 | 3000 | 0 | 1e-09 mm | api took depth=3.0 (metres) and stored 3000 mm; profile dims are in project units (mm): mixed-unit trap |
| PASS | 5c write/read round trip (entity count, GlobalId, Pset value) | 1 | 1 |  |  | entities 50 -> 50 |
| CHECK | 5e ifcopenshell.validate on written file | 0 issues |  |  |  |  |

## Known limits

- Round sections are tessellated: the round duct volume came out 0.51 % low with default geometry settings.
- Unit trap: geometry.add_profile_representation takes depth in metres but the profile dimensions in project units (mm here). The stored Depth was 3000 mm, correct, but mixing the two is easy to get wrong.
- LGPL-3.0: fine to use as a library; check terms before bundling it in a product.

## Notes

Method notes from the first (cloud) run of these checks, 26.12.2026: All rows passed on the first run.
