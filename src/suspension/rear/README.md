# Rear Suspension Subsystem

## Purpose

This subsystem contains the parametric FreeCAD kinematic model of the TILTO rear suspension module:

- Fixed reference frame and differential mounting structure.
- Differential-based counter-rotation mechanism (`theta_left + theta_right = 0`) driving only the lean-control arms.
- Independent left/right suspension arms coaxial with the lean-control arm hub sleeves at pivot stations `x_CAD = ±450 mm` and supported by bushing/bearing sleeves around the lean-control hubs (`BearingInnerRadius = LeanArmHubRadius + BearingRadialClearance = 20.5 mm`).
- Telescopic spring-damper shock absorbers connecting each suspension arm (lower mount near the wheel) to its lean-control arm (distal upper clevis).
- Wheel carriers, rims, and parametric motorcycle-profile tires.

The model is an expression-driven kinematic/geometry assembly. It represents the compliant shock-absorber topology and static spring/bump-stop forces, but it is not a dynamic multibody simulation.

## Files

- `TILTO_Rear_Suspension.FCStd` — native editable FreeCAD document.

## Interfaces

- **Frame interface:** fixed frame origin on nominal ground under the differential centre; the frame carries the common pivot-shaft support bearings at local model coordinates `x_CAD = ±300 mm`, `y_CAD = 0`, `z_CAD = 225 mm`. These are shaft support bearings located inboard of the arm hubs, not separate arm pivot centres. The differential housing is mounted at the centre.
- **Pivot axis:** one common lateral pivot-shaft axis parallel to local model `+X_CAD` at `y_CAD = 0`, `z_CAD = 225 mm`. Both left/right suspension-arm hubs and left/right lean-control-arm hubs are centred at `x_CAD = −450 mm` / `+450 mm` on this axis. The lean-control arm hub is a long coaxial sleeve passing through the suspension-arm hub bore/bearing and extending outboard to the fork; frame support bearings at `x_CAD = ±300 mm` act on the same shaft axis and do not define a second pivot axis.
- **Differential output interface:** left/right side gears and pivot shafts rotate in opposite directions: `LeftLeanControlAngle = +LeanAngle`, `RightLeanControlAngle = −LeanAngle`.
- **Suspension interface:** independent `LeftSuspensionArmAngle` and `RightSuspensionArmAngle` drive the suspension arms, wheel carriers, wheels, rims, and tires.
- **Shock absorber interface:** lower clevis on suspension arm at local arm coordinates (`ShockLowerMountY = −250 mm`, `ShockLowerMountZ = +20 mm`); upper clevis on the lean-control arm fork at local coordinates (`ShockUpperMountY = +50 mm`, `ShockUpperMountZ = +80 mm`). `ShockLateralOffset = 57 mm` is applied only to the shock clevises/mount geometry (both shock eyes lie on local outboard plane `x_CAD = ±(450 + 57) = ±507 mm`); it does not offset either arm hub from the common pivot stations `x_CAD = ±450 mm`.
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

- **Vehicle coordinate frame (`AGENTS.md`):** `X_V` longitudinal, positive forward; `Y_V` transverse, positive toward the vehicle left; `Z_V` vertical, positive upward.
- **Rear-suspension CAD local frame:** the FreeCAD document and its parameter/expression coordinate names use a right-handed local frame with `+X_CAD` lateral right, `+Y_CAD` longitudinal forward, `+Z_CAD` vertical upward, with origin on nominal ground under the differential centre. Mapping to the vehicle frame: `X_V = +Y_CAD`, `Y_V = −X_CAD`, `Z_V = +Z_CAD` (inverse: `X_CAD = −Y_V`, `Y_CAD = +X_V`, `Z_CAD = +Z_V`). All coordinates quoted below for the model use this local CAD frame unless marked `_V`.
- Lengths are in millimetres and angles in degrees in user-facing parameters.
- Positive rotations follow the right-hand rule about local `+X_CAD` (which points toward vehicle right, i.e. `−Y_V`); positive suspension-arm angle lowers the wheel end (droop), negative raises it (bump).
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
