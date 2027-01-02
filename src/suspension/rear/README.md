# Rear Suspension Subsystem

## Purpose

This subsystem contains the refactored parametric FreeCAD kinematic model of the TILTO rear suspension module. It is derived from the latest front suspension model and uses the **same orientation** as the front module (not the opposite orientation of the previous rear model):

- Fixed reference frame, tilted differential mount and frame bearing posts.
- Main differential-based lean-control mechanism driving the lean-control arms (`theta_left + theta_right = 0`).
- Independent left/right suspension arms with fixed wheel axles and no steering knuckles or arm forks.
- Telescopic reversed (upside-down) shock absorbers between the suspension arms and lean-control arms.
- Internal motor-driven open differential with input gear, carrier, bevel pinions and side gears.
- Coaxial drive shafts, drive pulleys, driven wheel-hub pulleys and belt drives rotating the rear wheels.
- Motorcycle-profile rims and tires.

The model is an expression-driven kinematic/geometry assembly. Gear teeth are represented by simplified cones/rings and tooth contact is not solved; the model is not a dynamic multibody or belt-tension simulation.

## Files

- `TILTO_Rear_Suspension.FCStd` — native editable FreeCAD document.
- Previous rear architecture backup: `backups/TILTO_Rear_Suspension_BEFORE_TASK007.FCStd` (also retained in Git history).

## Coordinate orientation and main dimensions

- Same CAD/vehicle coordinate convention and orientation as the front model: `+X_CAD` lateral right, `+Y_CAD` longitudinal reference axis, `+Z_CAD` up; Left is `-X_CAD`, Right is `+X_CAD`.
- Wheels at `x_CAD = ±WheelXOffset = ±560 mm`, `y_CAD = +FrontWheelbasePosition * cos(α)` and `z_CAD = AxleHeight − FrontWheelbasePosition * sin(α)`, where `α` is the respective suspension-arm angle.
- `TrackWidth = 1120 mm`; fork/axle stations at `x_CAD = ±ForkEyeXOffset = ±450 mm`, `y_CAD = +FrontWheelbasePosition = +350 mm`.
- Pivot hubs/lean-control arm hubs at `x_CAD = ±PivotXOffset = ±286.79 mm`; the suspension arms are diagonal in plan view (`ArmDiagonalOffset = 163.21 mm`, arm axis angle `25° = MaxSteeringAngle` relative the longitudinal reference axis) and their hub spacing is `SuspensionArmPivotSpacing = 573.58 mm`.
- Frame bearing posts at `x_CAD = ±136.79 mm` (`FrameBearingXOffset`), spacing `273.58 mm`.
- Differential assembly is kept **horizontal**: `Parameters.DifferentialAssemblyRotationAngle = 0°` (no 25° steering-column tilt). `Differential_Housing`, `Differential_Carrier`, `Diff_Pinion_Top/Bottom` are horizontal children of `Differential_Assembly_Horizontal` (internal object name `Differential_Cluster_Tilt` retained from the front-derived model).

## Base architecture retained from the front model

- Frame: `Frame_Main_Structure`, `Frame_Pivot_Bearing_Left/Right`.
- Main tilt-control differential: fixed `Differential_Housing` and `Differential_Carrier`, outer `Diff_SideGear_Left/Right`, `Diff_Pinion_Top/Bottom`; side-gear outputs drive the lean-control arms as before (`LeftArmAngle = +LeanAngle`, `RightArmAngle = −LeanAngle`).
- Lean-control arms: hubs at ±286.79 mm, hub length 124 mm, outboard reach 79 mm to the side plates; outer hub face coplanar with the plate outer face at `x = ±365.79 mm`.
- Suspension arms: diagonal beams from hub to wheel-end axle station, independent of lean-control arms; shock lower clevis on the internal side of the diagonal beam at arm-local `ShockLateralOffset = 57 mm`.
- Shocks: flipped upside-down (barrel at upper lean-arm clevis, piston rod from lower suspension-arm eye); neutral length 281.8 mm; upper mount `ShockUpperMountZ = 150 mm`, `ShockUpperMountY = 0 mm`; lean-arm plate thickness 44 mm and fork slot width 34 mm clear the upper barrel.
- Wheel rims/tires: 450 mm diameter, 120 mm width motorcycle-profile tires (`WheelRimWidth = 90 mm`, rim inner radius 122 mm, hub radius 48 mm, hub width 50 mm, hub bore radius 21 mm).

## Refactored rear-specific architecture

### Steering removal and rigid wheel axles

- Removed steering knuckles, steering rods, steering wheel/column, inner steering inverter pinions/shaft, and the arm-end kingpin forks.
- Each suspension arm beam extends diagonally to its wheel-end station (`ArmBeam` length = full diagonal hub-to-axle length). At the arm end is a fixed `WheelAxleBoss` (radius `WheelAxleBossRadius = 28 mm`, length `WheelAxleBossLength = 40 mm`, axis `X_CAD`) and a fixed `WheelAxle` (radius `WheelCarrierStubRadius = 20 mm`, length 150 mm):
  - axle spans from `10 mm` inboard of the arm-end station (`WheelAxleInboardOffset`) to `WheelCarrierLateralOffset + WheelHubWidth/2 + 5 = 140 mm` outboard;
  - the wheel hub bore radius 21 mm rotates around the fixed 20 mm axle with 1 mm radial clearance;
  - there is no wheel steering degree of freedom in the rear module.
- Wheels/tires are positioned by suspension-arm angle only and spin about the lateral `X_CAD` axis by `LeftWheelSpinAngle` / `RightWheelSpinAngle` (no steering rotation).

### Full internal drive differential

- The previous internal steering “rotation inverter” is removed. The outer tilt-control differential remains as the lean-control mechanism; inside it is now a motor-driven open bevel differential:
  - `Drive_Diff_Carrier` (App::Part) is centred at `(0, 0, AxleHeight)` and rotates about `X_CAD` by `DriveCarrierAngle`;
  - `Drive_Diff_CarrierBody` contains `CarrierRingGear` (outer radius `DriveCarrierRingOuterRadius = 24 mm`, bore `DriveCarrierRingInnerRadius = 21.5 mm`, width `DriveCarrierRingWidth = 6 mm`) and two carrier arms along ±Y (`CarrierArm_PosY`, `CarrierArm_NegY`) supporting the pinions;
  - two bevel pinion bodies `Drive_Diff_Pinion_Front` / `Drive_Diff_Pinion_Back` (internal object names `Steering_Input_Shaft` / `Steering_Idler_Pinion` retained; cone/hub geometry unchanged from the front inner gearset) are children of `Drive_Diff_Carrier` at ±Y and spin about their own Y axes by `DrivePinionSpinAngle`;
  - the side gears are the inner sun cones/hubs of `Right_Drive_Shaft` / `Left_Drive_Shaft` (internal names `Left_Inner_Steering_Shaft` / `Right_Inner_Steering_Shaft`) on ±X, connected to the coaxial drive shafts.
- Motor input: `Drive_Input_Gear` is a horizontal App::Part on `+Y` at differential centre height, rotating about `Y_CAD` by `DriveInputAngle`. It contains `Drive_Input_GearBody` with horizontal input shaft radius 4 mm along +Y and a simplified bevel/taper input pinion at `y = DriveInputPinionInnerY .. + DriveInputPinionLength` (`25..33 mm`), radii 4..10 mm, plus a timing lug. The shaft passes through the former steering-shaft clearance hole in the differential housing (radius 8 mm).
- Differential kinematics (`Kinematic_Constraints`):
  - `DriveCarrierAngle = DriveInputAngle` (direct 1:1 demonstration ratio; gear tooth ratio not modeled);
  - `DriveLeftOutputAngle = DriveCarrierAngle + DriveDifferentialSplitAngle`;
  - `DriveRightOutputAngle = DriveCarrierAngle − DriveDifferentialSplitAngle`;
  - `DrivePinionSpinAngle = DriveDifferentialSplitAngle * DriveDifferentialPinionRatio`;
  - straight drive (`DriveDifferentialSplitAngle = 0°`) rotates carrier, pinions, side gears and both drive shafts together; nonzero split demonstrates differential action.

### Drive shafts, pulleys and belts

- `Right_Drive_Shaft` / `Left_Drive_Shaft` (front-derived inner output shaft bodies) carry the inner sun side gears and coaxial drive shafts radius `DriveShaftRadius = 4 mm`, passing inside the hollow main differential side gears, pivot shafts and lean-control arm hubs as before.
- Drive shaft outboard face: `DriveShaftOutboardOffset = DrivePulleyPlaneX + DrivePulleyWidth/2 = 496 mm`; each shaft carries an added `DrivePulley` at the outboard end, radius `DrivePulleyRadius = 55 mm`, width `DrivePulleyWidth = 12 mm`, with an outboard timing lug so rotation is visible.
- Pulley/belt plane `DrivePulleyPlaneX = WheelXOffset − WheelWidth/2 − 10 mm = 490 mm` places the belt and pulleys inboard of the tire inner sidewall (tire inner face at `x = ±500 mm`), while remaining inside the rim cavity radially.
- Each wheel rim body receives a `DrivenPulley` (same radius 55 mm, width 12 mm) attached through a `DrivenPulleyMount` extension (radius 48 mm, length 52 mm) to the wheel hub inboard face; a `DrivenPulleyBore` radius 21 mm clears the fixed wheel axle and the wheel rim retains 1 mm radial clearance on the axle.
- Each side has a closed belt body (`Right_Drive_Belt` at +X, `Left_Drive_Belt` at −X; internal names `Drive_Belt_PosX` / `Drive_Belt_NegX`):
  - belt loop is a stadium around equal radius pulleys, radial inner/outer radii 55/58 mm (`DriveBeltThickness = 3 mm`), width `DriveBeltWidth = 8 mm`;
  - built from two half-ring bands plus overlapping straight top/bottom runs, fused into a single solid;
  - belt body is centred on the drive pulley axis and rotates about `X_CAD` with the suspension-arm angle (`−Right/LeftSuspensionArmAngle`), so the loop follows the wheel end as the arm moves (pulley centre distance remains `FrontWheelbasePosition = 350 mm`);
  - minimum clearance to tire inner sidewall is 6 mm; no belt/tire/wheel/arm interference at presets A–G or rotated drivetrain angles checked.
- Wheels, rims, tires and driven pulleys rotate by `LeftWheelSpinAngle` / `RightWheelSpinAngle`; drive shafts, drive pulleys, carrier and input gear rotate by their drive angles; belts stay aligned with their pulleys.

## Kinematic constraints and parameters (rear additions)

| Parameter / constraint | Default / expression |
|---|---:|
| `DifferentialAssemblyRotationAngle` | `0 deg` (horizontal differential assembly) |
| `DriveInputAngle` | `0 deg` |
| `DriveDifferentialSplitAngle` | `0 deg` |
| `DriveDifferentialPinionRatio` | `1.0` |
| `DriveCarrierAngle` | `DriveInputAngle` |
| `DriveLeftOutputAngle` / `DriveRightOutputAngle` | `DriveCarrierAngle ± DriveDifferentialSplitAngle` |
| `DrivePinionSpinAngle` | `DriveDifferentialSplitAngle * DriveDifferentialPinionRatio` |
| `DrivePulleyRadius` / `DrivePulleyWidth` | 55 / 12 mm |
| `DriveBeltThickness` / `DriveBeltWidth` | 3 / 8 mm |
| `DrivePulleyPlaneX` | `WheelXOffset − WheelWidth/2 − 10 mm = 490 mm` |
| `DriveShaftOutboardOffset` | `DrivePulleyPlaneX + DrivePulleyWidth/2 = 496 mm` |
| `DriveShaftRadius` | 4 mm |
| `WheelAxleInboardOffset` | 10 mm |
| `WheelAxleBossRadius` / `WheelAxleBossLength` | 28 / 40 mm |
| `DriveCarrierRingOuterRadius` / `InnerRadius` / `Width` | 24 / 21.5 / 6 mm |
| `DriveCarrierArmRadius` | 4 mm |
| `DriveInputPinionInnerY` / `Length` / `InnerRadius` / `OuterRadius` | 25 / 8 / 4 / 10 mm |
| `DriveInputShaftLength` | 100 mm |

Legacy steering parameter/constraint names remain in the document because internal object/expression names were inherited from the front-derived model; `SteeringAngle` and steering shaft/knuckle constraints are unused (`0 deg`) and steering geometry has been removed. User-facing labels distinguish the drive components.

## Configurations

`Configurations` presets A–G and manual mode still drive `LeanAngle`, `LeftSuspensionArmAngle` and `RightSuspensionArmAngle`:
- A neutral, B/C left lean (+15°/+30°), D/E right lean (−15°/−30°), F left road bump (`LeftSuspensionArmAngle = −12°`), G right road droop (`RightSuspensionArmAngle = +12°`).
- Drive inputs are independent parameters (`DriveInputAngle`, `DriveDifferentialSplitAngle`) and can be animated/changed without affecting suspension kinematics.

## Validation summary

- `doc.recompute()` completes with no invalid/error objects.
- Presets A–G: only the 8 expected internal/reference contacts remain (frame/bearing posts, frame/differential housing, housing/carrier, pivot shafts/lean-control hubs, rim/tire profile overlap); no new collisions involving wheels, axles, drive shafts, pulleys, belts, input gear, carrier, differential pinions or suspension arms.
- Neutral geometry: wheel centres `(±560, 350, 225) mm`; drive pulley plane `x = ±490 mm`; belt envelope `x = ±486..±494 mm`; belt clear of tire by 6 mm; fixed axle clears wheel hub/pulley bores by 1 mm.
- Drive rotation smoke test: `DriveInputAngle = 90°/180°/360°` with split `0°/±20°/30°` produced no invalid geometry and no additional drivetrain collisions.
- Animation: `media/007-rear-suspension/rear-suspension-animation.mp4` (25.0 s, 20 fps, 1920×1440, 2×2 mosaic, H.264 CRF 16). Continuous `DriveInputAngle` = 4 revolutions over 25 s and sinusoidal `DriveDifferentialSplitAngle` ±10° demonstrate rotating wheels, belts/pulleys, drive shafts, carrier/pinions/side gears and input gear throughout suspension lean and wheel bump/droop phases.
- Screenshots: `media/007-rear-suspension/neutral-overview.png`, `belt-drive-closeup.png`, `differential-internals.png`, `opposite-view.png`.

## Known limitations

- Bevel/spur gear teeth are not modeled; pinions and side gears are simplified cones/hubs, the carrier ring gear and input pinion are toothless/simplified, and tooth contact/backlash/final-drive ratio are not solved. `DriveCarrierAngle = DriveInputAngle` is a 1:1 visualization choice, not a gear ratio.
- Belt is a smooth closed loop without teeth, compliance, slip or tension dynamics; it follows suspension arm rotation kinematically and does not model belt deflection or pulley wrap changes.
- No motor/gearbox housing, fasteners, bearings/seals, brake discs/calipers or manufacturing details are modeled.
- Differential assembly tilt is fixed horizontal (`0°`); no steering mechanism exists in the rear module.
- Internal FreeCAD object names and some legacy parameter/constraint names retain front-derived tokens (`Steering_*`, `Inner_Steering_Shaft`, `Differential_Cluster_Tilt`); use Labels and the drive parameter/constraint names for the current architecture.
- No dynamic simulation, structural strength/fatigue analysis, belt-tension calculation or physical testing was performed.

## Related documentation

- Task specification: `specs/tasks/007-rear_suspension_kinematic_refactoring.md`.
- Architecture: `specs/architecture/rear-suspension-kinematics.md`.
- Report: `reports/engineering/REAR_SUSPENSION_ENGINEERING_REPORT.md`.
- Media: `media/007-rear-suspension/` (2×2 mosaic animation and stills).
- Base model: `src/suspension/front/FrontSuspension.FCStd`.
