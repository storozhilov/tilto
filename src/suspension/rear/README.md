# Rear Suspension Subsystem

## Purpose

This subsystem contains the refactored parametric FreeCAD kinematic model of the TILTO rear suspension module. It is derived from the latest front suspension model and uses the **same orientation** as the front module (not the opposite orientation of the previous rear model):

- Fixed reference frame, tilted differential mount and frame bearing posts.
- Main differential-based lean-control mechanism driving the lean-control arms (`theta_left + theta_right = 0`).
- Independent left/right suspension arms with fixed wheel axles and no steering knuckles or arm forks.
- Telescopic reversed (upside-down) shock absorbers between the suspension arms and lean-control arms.
- Internal motor-driven open differential with input gear, carrier, ring bevel pinion (hollow truncated cone), bevel pinions and side gears.
- Coaxial drive shafts, drive pulleys, driven wheel-hub pulleys and belt drives rotating the rear wheels.
- Motorcycle-profile rims and tires.

The model is an expression-driven kinematic/geometry assembly. Gear teeth are intentionally not modeled at this stage: the ring bevel pinion is represented as a hollow truncated cone, and the input pinion/side gears are simplified cones/hubs. Tooth contact/backlash/final-drive ratio are not solved; the model is not a dynamic multibody or belt-tension simulation.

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
  - `Drive_Diff_CarrierBody` contains `CarrierRingGear` (outer radius `DriveCarrierRingOuterRadius = 24 mm`, bore `DriveCarrierRingInnerRadius = 21.5 mm`, width `DriveCarrierRingWidth = 6 mm`, centred at differential origin, `x = −3..+3 mm`) and two carrier arms along ±Y (`CarrierArm_PosY`, `CarrierArm_NegY`) supporting the pinions;
  - the **ring bevel pinion** is added to the left side of the carrier ring/bore as a hollow truncated cone `RingBevelPinion` with axis `X_CAD`: axial width `DriveRingBevelPinionWidth = 8 mm`, spanning `x = −11..−3 mm`. The cone is flipped to widen away from the carrier ring: top/mounting base at `x = −3 mm` has outer radius `DriveRingBevelPinionTopRadius = 24 mm` (Ø48 mm, exactly equal to the carrier ring/bore outer diameter), secured to the carrier ring left face; bottom/free end at `x = −11 mm` has outer radius `DriveRingBevelPinionBottomRadius = 240/7 ≈ 34.286 mm` (Ø68.571 mm). The cone outer slope is `dr/dx = 9/7` (radius increases leftward);
  - `RingBevelPinionBore` is a coaxial subtraction of radius `DriveCarrierRingInnerRadius = 21.5 mm`, exactly continuous with `CarrierRingBore` (hole diameter 43 mm equal to the carrier bore inner diameter); the cone wall runs from radius 21.5 to 24 mm at the carrier-ring mounting/top face (2.5 mm wall) and from 21.5 to 34.286 mm at the free/bottom end (12.786 mm wall);
  - the ring cone is tilted at `atan(9/7) ≈ 52.13°` to the X axis. The input bevel pinion (`Drive_Input_Pinion`) is given slope `dr/dy = 7/9` (selection of its small-end radius `DriveInputPinionInnerRadius = 34/9 ≈ 3.778 mm`; outer radius 10 mm and y span 25..33 mm unchanged), so the two perpendicular-axis cones have tangent half-angles summing to 90° and share a common straight generator. The slanted surfaces touch along the straight line from differential-local `(x, y, z) = (−10, 33, 0)` to `(−34/9 ≈ −3.778, 25, 0)` mm: the ring radius there is 33→25 mm and the pinion radius is 10→3.778 mm, matching |x| exactly. The contact has zero solid overlap volume (OCC minimum distance ≈2×10⁻¹¹ mm) — an exact straight-line tangency, not a tooth mesh;
  - two bevel pinion bodies `Drive_Diff_Pinion_Front` / `Drive_Diff_Pinion_Back` (internal object names `Steering_Input_Shaft` / `Steering_Idler_Pinion` retained; cone/hub geometry unchanged from the front inner gearset) are children of `Drive_Diff_Carrier` at ±Y and spin about their own Y axes by `DrivePinionSpinAngle`;
  - the side gears are the inner sun cones/hubs of `Right_Drive_Shaft` / `Left_Drive_Shaft` (internal names `Left_Inner_Steering_Shaft` / `Right_Inner_Steering_Shaft`) on ±X, connected to the coaxial drive shafts.
- Motor input: `Drive_Input_Gear` is a horizontal App::Part on `+Y` at differential centre height, rotating about `Y_CAD` by `DriveInputAngle`. It contains `Drive_Input_GearBody` with horizontal input shaft radius 4 mm along +Y and a simplified bevel/taper input pinion at `y = DriveInputPinionInnerY .. + DriveInputPinionLength` (`25..33 mm`), radii `34/9 ≈ 3.778..10 mm`. The input pinion no longer has a lug; the timing lug (internal object `Drive_Input_PinionLug`, labelled `Drive_Input_ShaftLug`) is moved onto the input shaft at `y = 35..40 mm`, `x = 3..7 mm`, `z = −2..+2 mm`. The shaft passes through the former steering-shaft clearance hole in the differential housing (radius 8 mm).
- Outer differential clearance and crosspin space: `DiffGearInnerRadius` is increased from `27 mm` to `39 mm` (outer radius remains 45 mm, so the outer bevel cone radial width / face width `DiffGearFaceWidth = DiffGearOuterRadius − DiffGearInnerRadius = 6 mm`) to provide radial space for the 34.286 mm ring bottom radius (4.714 mm radial clearance). The upper/lower carrier crosspin stubs `CarrierCrossPin` / `CarrierCrossPinBottom` now start at local `z = ±38.286 mm` (`DriveRingBevelPinionBottomRadius + DriveRingBevelPinionRadialClearance = 34.286 + 4 mm`) and extend to ±74 mm, leaving a 76.571 mm central gap with 4 mm radial clearance to the ring cone's 34.286 mm maximum radius; no collisions remain with outer bevel pinions, side gears or housing.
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
- Wheels, rims, tires and driven pulleys rotate by `LeftWheelSpinAngle` / `RightWheelSpinAngle`; drive shafts, drive pulleys, carrier and input gear rotate by their drive angles; belts stay aligned with their pulleys. The drive-shaft placement axis expressions use the same `-sin(angle/2)` sign convention as the wheel rims, so drive shafts and drive pulleys rotate in the direction of the wheels/belts (not backwards).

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
| `DriveRingBevelPinionTopRadius` / `BottomRadius` / `Width` | 24 / 240/7 ≈ 34.286 / 8 mm (top Ø48 at x=−3, bottom Ø68.571 at x=−11) |
| `DriveRingBevelPinionRadialClearance` | 4 mm (crosspin stub gap = 34.286 + 4 = 38.286 mm) |
| `DriveCarrierArmRadius` | 4 mm |
| `DriveInputPinionInnerY` / `Length` / `InnerRadius` / `OuterRadius` | 25 / 8 / 34/9 ≈ 3.778 / 10 mm |
| `DriveInputShaftLength` | 100 mm |

Legacy steering parameter/constraint names remain in the document because internal object/expression names were inherited from the front-derived model; `SteeringAngle` and steering shaft/knuckle constraints are unused (`0 deg`) and steering geometry has been removed. User-facing labels distinguish the drive components.

## Configurations

`Configurations` presets A–G and manual mode still drive `LeanAngle`, `LeftSuspensionArmAngle` and `RightSuspensionArmAngle`:
- A neutral (`0°, 0°, 0°`).
- B/C left lean: `(LeanAngle, LeftSuspensionArmAngle, RightSuspensionArmAngle) = (15°, +15°, −15°)` and `(30°, +30°, −30°)`.
- D/E right lean: `(−15°, −15°, +15°)` and `(−30°, −30°, +30°)`.
- F left road bump: `(0°, 0°, −12°)`; G right road droop: `(0°, +12°, 0°)`. F/G road-side labels follow the front-view convention used in the animation; in model arm terms F applies −12° to `RightSuspensionArmAngle` and G applies +12° to `LeftSuspensionArmAngle`.
- For B–E the suspension arms track the lean-control arms (`LeftSuspensionArmAngle = LeftArmAngle = +LeanAngle`, `RightSuspensionArmAngle = RightArmAngle = −LeanAngle`), so pure tilting does not change shock length. Road irregularity offsets (`±12°` relative to the lean-following arm angle) are the only inputs that change shock length.
- Drive inputs are independent parameters (`DriveInputAngle`, `DriveDifferentialSplitAngle`) and can be animated/changed without affecting suspension kinematics.

## Validation summary

- `doc.recompute()` completes with no invalid/error objects.
- Ring bevel pinion checks: `RingBevelPinion` + `RingBevelPinionBore` fuse into `Drive_Diff_CarrierBody` as one valid solid (body volume ≈12,314 mm³, bbox `x = −11..+4 mm`, radial `y/z ≈ ±34.286 mm`). Ring bore radius 21.5 mm equals `CarrierRingBore` radius (diameter 43 mm); cone outer diameters are 48 mm at the top/mounting face (`x = −3 mm`, equal to carrier ring outer diameter 48 mm) and 68.571 mm at the free bottom end (`x = −11 mm`). Ring maximum radius 34.286 mm clears the outer carrier crosspin stubs at `z = ±38.286 mm` by 4 mm and clears the outer bevel gears (`DiffGearInnerRadius = 39 mm`) by 4.714 mm.
- Ring/input straight-line contact: the slanted cone surfaces touch along the generator segment from `(−10, 33, 0)` to `(−34/9 ≈ −3.778, 25, 0)` mm (differential-local; world `z = 225 mm`), length ≈10.135 mm; `Shape.common` solid volume is 0 and OCC minimum distance is ≈2×10⁻¹¹ mm (exact tangency within tolerance). The input pinion small-end radius is adjusted to `34/9 mm` (slope 7/9) to make this line exact and keep the top diameter at 48 mm; the outer radius 10 mm and `y = 25..33 mm` span are unchanged. The input pinion is lug-free and the timing lug is on the shaft (`Drive_Input_ShaftLug` at `y = 35..40 mm`); `Drive_Input_GearBody` remains one valid solid.
- Presets A–G and drive-angle checks (`DriveInputAngle = 90°/180°/360°`; `DriveDifferentialSplitAngle = 0°/±20°/30°`): no invalid/error objects and no new volume-overlap contacts beyond the baseline structural contacts (frame/bearing posts, frame/differential housing, housing/carrier, pivot shafts/lean-control hubs). No collisions involving wheels, axles, drive shafts, pulleys, belts, outer crosspin, outer bevel gears, inner differential pinions/side gears or suspension arms.
- Neutral geometry: wheel centres `(±560, 350, 225) mm`; drive pulley plane `x = ±490 mm`; belt envelope `x = ±486..±494 mm`; belt clear of tire by 6 mm; fixed axle clears wheel hub/pulley bores by 1 mm.
- Shock-length behavior: neutral shock length is 281.780 mm. Pure tilt presets B–E and pure tilt animation phases (±15°) keep both shocks at 281.780 mm because the suspension arms follow the lean-control arms. Road offsets of −12° (bump) / +12° (droop) change only the affected shock to 252.859 / 308.423 mm respectively; the opposite shock remains 281.780 mm. Shock range 252.859–308.423 mm stays within the model limits [250, 350] mm. Across all 500 animation frames the shock lengths range 252.859–308.423 mm and depend only on the road-offset component, not on lean angle.
- Tilt/kinematic behavior: pure tilt left (+15°) gives opposite wheel-centre heights `z = 134.4 / 315.6 mm` with both shocks unchanged; pure tilt right mirrors this at `315.6 / 134.4 mm`. Road bump/droop moves only the affected wheel and its shock: a −12° bump raises the affected wheel by 72 mm (shock shortens to 252.859 mm), while +12° droop lowers the affected wheel (shock extends to 308.423 mm); the opposite wheel/shock stays unchanged. No new body contacts were found at the tested tilt/road phase states.
- Screenshots: `media/007-rear-suspension/neutral-overview.png`, `three-quarter-front-view.png`, `differential-internals.png` (updated to show the inner drive differential, ring bevel pinion, input pinion contact/shaft lug, semi-transparent outer rotation-inverter assembly and lean shafts), `opposite-view.png`; `ring-bevel-pinion-detail.png` is a copy of the updated differential detail.
- Animation: `media/007-rear-suspension/rear-suspension-animation.mp4` (25.0 s, 20 fps, 1920×1440, 2×2 mosaic, H.264 CRF 16). It uses the current model including the ring bevel pinion and shows continuous drive motion for the entire 25 s: the wrapped `DriveInputAngle` advances at 8 revolutions/25 s, so wheels, input shaft/lug, internal differential carrier/pinions, drive shafts and pulleys keep rotating throughout (with `DriveDifferentialSplitAngle = ±10° sin(2πt/5)`). Drive shafts/pulleys now rotate in the same direction as the wheels. The "Three-quarter front view" (replacing the previous belt-drive/wheel close-up) shows the assembly from a three-quarter front angle; the "Driven diff + inverter + lean shafts" view shows the inner drive differential/ring bevel pinion/input gear/drive shafts plus the semi-transparent outer rotation-inverter assembly (`Differential_Carrier`, `Diff_Pinion_Top/Bottom`, `Diff_SideGear_Left/Right`) and lean shafts (`Left/Right_Pivot_Shaft`); Suspension phases cover neutral, tilt left/right and bump/droop transitions. Tilt phases use lean-following suspension arm angles so shocks stay at 281.780 mm; only the ±12° road irregularity phases change the corresponding shock to 252.859/308.423 mm, and the opposite shock stays at 281.780 mm. Each bump/droop is a discrete excursion: it starts from the base tilt state, reaches its offset, and returns fully to the base tilt state before the next bump/droop or re-lean begins; baseline holds separate consecutive events.

## Known limitations

- Gear teeth are intentionally not modeled: the ring bevel pinion is a hollow truncated cone per the current task specification; the input pinion and side gears are simplified cones/hubs, and tooth contact/backlash/final-drive ratio are not solved. Straight-line surface contact is achieved by matching cone slopes (ring 9/7, pinion 7/9) and adjusting the pinion small-end radius from 4 to 34/9 mm; the surfaces touch with zero solid overlap. The outer bevel cones have a reduced 6 mm radial face width for ring clearance. `DriveCarrierAngle = DriveInputAngle` is a 1:1 visualization choice, not a gear ratio.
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
