# Rear Suspension Subsystem

## Purpose

This subsystem contains the parametric FreeCAD kinematic model of the TILTO rear suspension module:

- Fixed reference frame and differential mounting structure.
- Differential-based counter-rotation mechanism (`theta_left + theta_right = 0`) driving only the lean-control arms.
- Independent left/right suspension arms coaxial with the lean-control arms and supported by bushing/bearing sleeves on the pivot shafts.
- Telescopic spring-damper shock absorbers connecting each suspension arm (lower mount near the wheel) to its lean-control arm (distal upper clevis).
- Wheel carriers, rims, and parametric motorcycle-profile tires.

The model is an expression-driven kinematic/geometry assembly. It represents the compliant shock-absorber topology and static spring/bump-stop forces, but it is not a dynamic multibody simulation.

## Files

- `TILTO_Rear_Suspension.FCStd` — native editable FreeCAD document.

## Interfaces

- **Frame interface:** fixed frame origin on nominal ground under the differential centre; frame pivot bearings at `x = ±300 mm`, `z = 225 mm`; differential housing mounted at centre.
- **Pivot axis:** common lateral axis parallel to model `+X` at `y = 0`, `z = 225 mm`; left/right pivot centres at `x = −450 mm` / `+450 mm`.
- **Differential output interface:** left/right side gears and pivot shafts rotate in opposite directions: `LeftLeanControlAngle = +LeanAngle`, `RightLeanControlAngle = −LeanAngle`.
- **Suspension interface:** independent `LeftSuspensionArmAngle` and `RightSuspensionArmAngle` drive the suspension arms, wheel carriers, wheels, rims, and tires.
- **Shock absorber interface:** lower clevis on suspension arm at local arm coordinates (`ShockLowerMountY = −250 mm`, `ShockLowerMountZ = +20 mm`); upper clevis on lean-control arm at local coordinates (`ShockUpperMountY = +50 mm`, `ShockUpperMountZ = +80 mm`), both on the outboard shock plane (`ShockLateralOffset = 57 mm`).
- **Wheel interface:** wheel centres at `x = ±TrackWidth/2 = ±600 mm`, following `z = AxleHeight − SuspensionArmLength·sin(SuspensionArmAngle)`; wheel assemblies contain separate rim and parametrically revolved motorcycle-profile tire bodies.

## Model organization

Top-level objects in `TILTO_Rear_Suspension.FCStd`:

- `Parameters` — primary dimensions, derived geometry, tire-profile parameters, and shock baseline parameters.
- `Configurations` — preset lean/suspension configurations (A–G) and manual independent angle inputs.
- `Kinematic_Constraints` — computed arm angles, shock lengths/orientations, spring/bump-stop static force, and validation flags.
- `Frame`
- `Differential`
- `Left_Assembly`
- `Right_Assembly`
- `Reference_Geometry`

## Coordinate conventions and operating envelope

- Model coordinates: `+X` lateral right, `+Y` longitudinal forward, `+Z` vertical up; lengths in mm and angles in degrees in user-facing parameters.
- Positive rotations follow the right-hand rule about `+X`; positive suspension-arm angle lowers the wheel end (droop), negative raises it (bump).
- Lean-control limit: `±30°`. Suspension-arm limits: `−30°` bump to `+30°` droop. Validated relative arm-angle envelope: `±30°`, with shock length maintained in `250–350 mm`.
- Shock baseline: `ShockSpringStiffness = 80 N/mm`, `ShockDampingCoefficient = 6 N·s/mm`, free/extended length `350 mm`, preload `0 N`, minimum length `250 mm`, bump-stop engagement `260 mm`, bump-stop stiffness `500 N/mm`.

## Dependencies

- FreeCAD with `PartDesign`, `Part`, and `Sketcher` modules (`PartDesign::Body`, `Part::Revolution`, `Sketcher::SketchObject`, `App::VarSet`).
- No external Python modules or macros are required to open or recompute the document.
- The model uses native expression graphs for all kinematic placements; no external assembly solver is required.

## Related documentation

- Specifications: `specs/tasks/001-rear-suspension-kinematic-cad-model.md`, `specs/tasks/002-correct-rear-suspension-architecture.md`, `specs/tasks/003-motorcycle-profile-tires.md`.
- Reports: `reports/engineering/REAR_SUSPENSION_ENGINEERING_REPORT.md`, `reports/engineering/TIRE_PROFILE_UPDATE_REPORT.md`.
- Screenshots: `screenshots/001-rear-suspension/`.
- Previous model backups: `backups/` (kept outside `src/`, ignored by Git; historical versions are also retained in Git history).
