# Front Suspension Subsystem

## Purpose

This subsystem contains the front-suspension derivative of the TILTO rear suspension kinematic model. It preserves the rear suspension architecture and adds:

- A nested inner steering bevel differential inside the main tilt-control differential.
- Hollow main differential side gears, hollow main pivot shafts and bored lean-control arm hubs so that coaxial steering output shafts can pass through them.
- Coaxial steering output shafts ending in downward steering levers ("steering shaft knuckles").
- Steering rods connecting the steering-shaft levers to the wheel steering knuckles.
- Front wheel steering knuckles replacing the fixed rear wheel carriers, with wheels following both suspension arm travel and knuckle steering angle.

The existing rear components are retained: frame, main differential housing/carrier/side gears/pinions, left/right lean-control arms, left/right suspension arms, bearing supports, shock absorbers, springs/damper parameters, rim/wheel geometry and parametric motorcycle-profile tires.

**Orientation:** the front module is turned around back-to-front relative to the initial rear-copied layout, i.e. rotated 180° about the vertical `Z_CAD` axis. Front wheels are ahead of the pivot at `+Y_CAD` (`+FrontWheelbasePosition`), while the frame upper beam and cabin-side structure are behind at `-Y_CAD`. Left/Right labels and group contents are swapped accordingly so that Left remains the vehicle-left side (`-X_CAD`, `+Y_V`) and Right remains the vehicle-right side (`+X_CAD`, `-Y_V`).

## Files

- `FrontSuspension.FCStd` — native editable FreeCAD document derived from `src/suspension/rear/TILTO_Rear_Suspension.FCStd`.

## Base architecture inherited from the rear model

Local CAD frame (same mapping as the rear model):

- `+X_CAD`: lateral right; vehicle `Y_V = -X_CAD`.
- `+Y_CAD`: forward; vehicle `X_V = +Y_CAD`.
- `+Z_CAD`: vertical up.

Main geometry preserved from the rear model:

- Frame rotated 180° about `Z_CAD` relative to the rear model: upper beam behind at `y_CAD < 0`, wheels ahead at `y_CAD > 0`; differential centre at `(0, 0, 225) mm`.
- Main tilt-control differential: fixed housing and carrier; side-gear outputs on lateral `X_CAD`; carrier cross-pin along `Z_CAD`; top/bottom pinions.
- Left/right pivot shafts and lean-control arms at `x_CAD = ±450 mm`, driven by main side gears with `theta_left + theta_right = 0`.
- Independent left/right suspension arms at `x_CAD = ±450 mm`, extending forward to wheel end at `y_CAD = +FrontWheelbasePosition (+350 mm neutral)`.
- Shock absorbers between suspension arms and lean-control-arm distal clevises.
- Lean-control arm side plates are vertical in the neutral position: `ShockUpperMountY = 0 mm`, `ShockUpperMountZ = 150 mm` (moved up 55.66 mm from 94.34 mm), giving `LeanArmPlateAngle = 90 deg`. The separate `LeanArmDistalExtension` parameter was removed; plate length is derived as `sqrt(ShockUpperMountY^2 + ShockUpperMountZ^2) + ShockEyeOuterRadius + 3 mm` = `168 mm`, retaining 3 mm of fork material above the 15 mm-radius shock eye while staying vertical at neutral. Shock absorbers lengthen automatically with the higher upper mount: neutral 281.8 mm (was 260.8 mm); all presets remain within 250-350 mm (252.9-308.4 mm).
- The previous two parallel lean-arm plates were replaced by a single main plate (`LeanArmPlateThickness = 38 mm`, `LeanArmPlateRootClearance = 10 mm`) with an integrated fork/clevis at the shock absorber mount end: `LeanArmForkSlotWidth = 22 mm`, producing two 8 mm fork cheeks around a slot from `z = ShockUpperMountZ - (ShockEyeOuterRadius + 10 mm)`. The shock absorber upper eye sits in the slot and is mounted through the fork cheeks with a pin (`UpperMountPin`, radius `ShockMountPinRadius = 6 mm`, length `LeanArmPlateThickness + 12 mm`) and matching ear hole.
- Rear derived parameters: `LeanAngle`, `LeftSuspensionArmAngle`, `RightSuspensionArmAngle`, `Shock*`, tire profile, etc.
- `Configurations` presets still drive lean and suspension-arm angles through `Parameters` (`UsePreset`, `SelectedConfig`, or manual mode).
- **Lean clarification:** in this rear-derived architecture the main differential counter-rotates the lean-control arms; the body-to-wheel lean relationship is structurally fixed at 1:1 and the wheels have no separate camber DOF. The `LeanAngle` presets represent chassis/body lean via opposite left/right arm deflection, not wheel camber. There is no independent `front_wheel_lean_ratio` parameter; see `specs/architecture/front-suspension-kinematics.md`.
- **Independent longitudinal wheel position:** `Parameters.FrontWheelbasePosition` (default 350 mm) is independent of `Parameters.SuspensionArmLength` and drives the arm beam/wheel-end boss, knuckle, wheel placements and steering rod endpoints.
- **Differential cluster tilt / steering column:** the differential housing, carrier, main pinions, driven/idler inner steering pinions and steering input shaft are grouped under `Differential_Cluster_Tilt` and rotated about the lean-arm lateral `X_CAD` axle through the differential centre by `DifferentialAssemblyRotationAngle = SteeringColumnAngle` (25°), i.e. reduced by 130° about the axle from the previous 155° arrangement. The differential centre and lateral outputs remain on the lean-arm axle while the steering column is inclined ~25° above horizontal along `+Y_CAD`. The output side gears and steering output shafts/rods remain aligned with the lean arms and steering knuckles.
- **Steering column length and wheel height:** `SteeringInputShaftEndOffset` is derived from `FrameLowestPointZ (40 mm)`, `SteeringWheelHeightAboveFrameLowest (600 mm)`, `AxleHeight (225 mm)` and `SteeringColumnAngle (25°)`: `(40 + 600 - 225) / sin(25°) = 981.97 mm`. The steering wheel centre is therefore at `(0, +889.97, 640) mm` neutral: 600 mm above the frame lowest point, inclined 25° above horizontal.
- **Steering wheel size:** `SteeringWheelDiameter = 360 mm`, `SteeringWheelRimTubeRadius = 20 mm` (40 mm rim tube diameter); the steering wheel torus outer radius is 180 mm and inner radius is 140 mm.
- **Frame:** no frame clearance cut-outs are required or included in the current arrangement (`Frame_SteeringColumnClearance` and `Frame_PinionClearance` were removed). The tilted differential/steering assembly clears the original frame geometry at all validated presets.

## Front-specific additions

### Nested inner steering inverter

- Scaled bevel gears located in the free central cavity inside the main differential cavity (main gear inner clearance starts at 27 mm).
- Inner side gears: `x_CAD = ±9..±15 mm`, pitch radii `InnerGearInnerRadius = 9 mm` to `InnerGearOuterRadius = 15 mm`, with hubs to `±19 mm`.
- Driven inner pinion: at `y_CAD = +9..+19 mm` (ahead), axis `Y_CAD`, connected to the steering input shaft/wheel extending toward `+Y_CAD`.
- Idler inner pinion: at `y_CAD = -9..-19 mm` (behind), rotating on a fixed carrier stub added to `Differential_Carrier`. A bore in the idler clears the fixed stub.
- Inner sun hubs are attached to coaxial steering output shafts of radius `SteeringShaftRadius = 4 mm`.

### Nested shafts

- Bores of radius `SteeringBoreRadius = 5 mm` were added along the lateral axis through:
  - `Diff_SideGear_Left` / `Diff_SideGear_Right`,
  - `Left_Pivot_Shaft` / `Right_Pivot_Shaft`,
  - `Left_Lean_Control_Arm` / `Right_Lean_Control_Arm` hubs.
- Steering output shafts run inside those bores from the inner sun gears `x_CAD = ±19 mm` to outboard ends `x_CAD = ±SteeringShaftOutboardOffset = ±505 mm`.
- The main differential housing received a clearance hole for the steering input shaft along `+Y_CAD` (forward).
- The steering input shaft is independent of the main differential output/tilt path.

### Steering shaft knuckles and steering rods

- Each steering output shaft has an end lever (`Left_SteeringShaftKnuckle` / `Right_SteeringShaftKnuckle`) extending downward `-Z_CAD` by `SteeringLeverRadius = 60 mm`, with an eye at its tip.
- Each wheel steering knuckle (`Left_Steering_Knuckle` / `Right_Steering_Knuckle`) replaces the rear wheel carrier.
- The knuckle pivots about a vertical steering axis at the arm wheel-end point `(x_CAD = ±450 mm, y_CAD = +FrontWheelbasePosition * cos(α), z_CAD = AxleHeight - FrontWheelbasePosition * sin(α))`, where `α` is the respective suspension-arm angle.
- The knuckle has an explicit vertical kingpin (`LeftKnuckleVerticalKingpin` / `RightKnuckleVerticalKingpin`, radius 10 mm, length 44 mm, along `Z_CAD`) that sits inside the 25 mm radius arm-boss bore and defines the vertical steering pivot; the knuckle and wheel rotate about this vertical axis.
- Inboard steering arm length `SteeringKnuckleArmLength = 60 mm` with vertical drop `SteeringKnuckleArmDrop = 50 mm` (to keep the steering rod below the suspension arm and shock absorber).
- `Left_Steering_Rod` / `Right_Steering_Rod` connect the shaft-end lever eyes to the knuckle arm eyes.
- The suspension arm wheel-end boss received a lateral bore radius 25 mm (`Left/RightArmSteeringBossBore`) that accepts the knuckle central spindle through the full steering range and keeps the arm–knuckle interface clear.

### Wheel placement and provisional front geometry

- Wheels are driven by the same suspension arm angle and additionally steer with their knuckle angle about `+Z_CAD`.
- Because the rear-model shock absorbers sit close to the wheel inner envelope, front track/outboard offset were increased provisionally:
  - `WheelCarrierLateralOffset = 255 mm` (rear was 150 mm).
  - `WheelXOffset = 705 mm`, `TrackWidth = 1410 mm` (rear 600/1200 mm).
  - This keeps the steered tire envelope clear of the shocks through ±25° steering.
- Knuckle axle stub extended to reach the outboard wheel hub bore.

## Interfaces

- **Main differential/tilt output:** `Left/RightSideGearAngle = ±LeanAngle`, `LeftArmAngle = +LeanAngle`, `RightArmAngle = -LeanAngle`; `theta_left + theta_right = 0`.
- **Steering input:** `Parameters.SteeringAngle` drives `Steering_Input_Shaft`; positive = steer left. The steering input shaft/column is inclined 25° above horizontal by `SteeringColumnAngle = 25°` via the `Differential_Cluster_Tilt` parent; the differential outputs stay on the lean-arm axle.
- **Inner inverter:** `SteeringPlanetAngle = -SteeringAngle`; `SteeringIdlerAngle = -SteeringPlanetAngle` about `+Y_CAD`; inner sun/steering output shafts for the flipped orientation: `LeftSteeringShaftAngle = +SteeringPlanetAngle / InnerDifferentialRatio`, `RightSteeringShaftAngle = -SteeringPlanetAngle / InnerDifferentialRatio` about `+X_CAD`; `SteeringThetaSum = 0`.
- **Knuckles:** `LeftKnuckleSteerAngle = -LeftSteeringShaftAngle * LeftSteeringGain`; `RightKnuckleSteerAngle = +RightSteeringShaftAngle * RightSteeringGain`; both same sign about `+Z_CAD` (parallel steering provision; gains are separate for future Ackermann work).
- **Suspension:** independent `Left/RightSuspensionArmAngle` through `Parameters`/`Configurations`; shock lengths and angles recomputed by expressions from mounts.
- **Steering rods:** endpoint expressions in `Kinematic_Constraints` (`*SteeringRodStart*`, `*SteeringRodEnd*`, `*SteeringRodLength`).

## Parameters (front-specific)

| Parameter | Provisional default |
|---|---:|
| `FrontWheelbasePosition` | 350 mm (independent longitudinal pivot-to-wheel centre distance) |
| `SteeringAngle` | 0° |
| `MaxSteeringAngle` | 25° |
| `InnerDifferentialRatio` | 1.0 |
| `LeftSteeringGain` / `RightSteeringGain` | 1.0 / 1.0 |
| `SteeringBoreRadius` | 5 mm |
| `SteeringShaftRadius` | 4 mm |
| `SteeringShaftOutboardOffset` | 505 mm |
| `SteeringInputShaftEndOffset` | 981.97 mm derived (forward/column distance from differential centre to steering wheel centre; from height/angle formula) |
| `SteeringColumnAngle` | 25° (steering column inclination above horizontal) |
| `SteeringWheelHeightAboveFrameLowest` | 600 mm |
| `FrameLowestPointZ` | 40 mm |
| `SteeringWheelDiameter` | 360 mm |
| `SteeringWheelRimTubeRadius` | 20 mm (40 mm rim tube diameter) |
| `DifferentialAssemblyRotationAngle` | 25° derived (`= SteeringColumnAngle`, about lean-arm X axle; reduced by 130° from previous 155°) |
| `SteeringLeverRadius` | 60 mm |
| `SteeringKnuckleArmLength` | 60 mm |
| `SteeringKnuckleArmDrop` | 50 mm |
| `InnerGearConeHeight/InnerRadius/OuterRadius/Hub*` | 6 / 9 / 15 / 8 mm, hubs 4 mm |

## Dependencies

- FreeCAD `Part`, `PartDesign`, `App::VarSet`/`App::DocumentObjectGroup`.
- No external Python modules required to open or recompute.

## Known limitations

- Gear teeth are not modeled; simplified cones/hubs are used as in the rear model.
- Steering rod closure is approximate: rod length is expression-driven between actual endpoints; it changes slightly with steering/lean/suspension (about 1.7–2.2 mm over tested ±20° steering and ±15° lean).
- The wheel-end steering pivot is a simplified vertical kingpin/spindle arrangement; detailed bearing/ball-joint geometry and bump-steer optimization are deferred.
- The front track and wheel outboard offset were increased relative to the rear model for steered-wheel clearance; these are provisional packaging values.
- Left/Right user-facing Labels, group labels and expression side names are swapped for the new orientation. FreeCAD's internal object `Name` identifiers are read-only through the API and may retain pre-flip tokens (for example the internal `Left_Lean_Arm` carries the `Right_Suspension_Arm` label); use the Labels as the authoritative side names.
- The steering column extends ~982 mm from the differential centre to place the 360 mm steering wheel 600 mm above the frame lowest point; the steering wheel sits ~890 mm along `+Y_CAD` from the differential in the current arrangement and should be checked against the future cockpit/chassis envelope.
- No dynamic simulation, strength or manufacturing validation was performed.

## Related documentation

- Specification: `specs/tasks/005-front_suspension_kinematic_architecture.md`.
- Architecture decisions: `specs/architecture/front-suspension-kinematics.md`.
- Report: `reports/engineering/FRONT_SUSPENSION_ENGINEERING_REPORT.md`.
- Screenshots and animation: `media/005-front-suspension/`, including `front-suspension-animation.mp4`.
- Base model: `src/suspension/rear/TILTO_Rear_Suspension.FCStd`.
