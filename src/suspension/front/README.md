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
- Left/right pivot shafts and lean-control arms at `x_CAD = ±PivotXOffset = ±286.79 mm`, driven by main side gears with `theta_left + theta_right = 0`.
- Independent left/right suspension arms pivot at `x_CAD = ±286.79 mm` and extend diagonally forward/outboard to the wheel-end fork eye centres at `x_CAD = ±ForkEyeXOffset = ±450 mm`, `y_CAD = +FrontWheelbasePosition (+350 mm neutral)`. The fork eye centre spacing remains **900 mm**; arm hub spacing reduces to `SuspensionArmPivotSpacing = 573.58 mm`; arm axis angle in the horizontal plane is `atan(ArmDiagonalOffset / FrontWheelbasePosition) = atan(tan(25°)) = 25°` (equal to `MaxSteeringAngle`).
- Frame bearing posts (shaft supports on the common pivot axis) move inboard with the hubs: `FrameBearingXOffset = PivotXOffset - FrameBearingInboardOffset = 286.79 - 150 = 136.79 mm` (post spacing 273.58 mm, down from 600 mm).
- Shock absorbers between suspension arms and lean-control-arm distal clevises.
- Lean-control arm side plates are vertical in the neutral position: `ShockUpperMountY = 0 mm`, `ShockUpperMountZ = 150 mm` (moved up 55.66 mm from 94.34 mm), giving `LeanArmPlateAngle = 90 deg`. The separate `LeanArmDistalExtension` parameter was removed; plate length is derived as `sqrt(ShockUpperMountY^2 + ShockUpperMountZ^2) + ShockEyeOuterRadius + 3 mm` = `168 mm`, retaining 3 mm of fork material above the 15 mm-radius shock eye while staying vertical at neutral. Shock absorbers lengthen automatically with the higher upper mount: neutral 281.8 mm (was 260.8 mm); all presets remain within 250-350 mm (252.9-308.4 mm).
- The previous two parallel lean-arm plates were replaced by a single main plate (`LeanArmPlateThickness = 44 mm`, `LeanArmPlateRootClearance = 10 mm`) with an integrated fork/clevis at the shock absorber mount end: `LeanArmForkSlotWidth = 34 mm`, producing two 5 mm fork cheeks around a slot from `z = ShockUpperMountZ - ShockEyeOuterRadius - 10 mm - ShockBarrelOuterRadius - 9 mm`. The shock absorber upper eye sits in the slot and is mounted through the fork cheeks with a pin (`UpperMountPin`, radius `ShockMountPinRadius = 6 mm`, length `LeanArmPlateThickness + 12 mm`) and matching ear hole. The deeper/wider slot clears the flipped shock barrel near the upper mount through the motion envelope.
- **Shock absorbers flipped upside-down:** the upper eye and lower eye remain at the same mounts and shock length is unchanged, but the barrel is now at the **upper** end and the piston rod extends from the **lower** eye: `Barrel` spans `z = ShockLength - ShockBarrelStartZ - ShockBarrelLength` to `ShockLength - ShockBarrelStartZ`; `PistonRod` starts at `z = ShockRodUpperEndOffset = 9 mm` from the lower eye and keeps its original length expression. Neutral shock length remains 281.8 mm (presets 252.9-308.4 mm).
- Rear derived parameters: `LeanAngle`, `LeftSuspensionArmAngle`, `RightSuspensionArmAngle`, `Shock*`, tire profile, etc.
- `Configurations` presets still drive lean and suspension-arm angles through `Parameters` (`UsePreset`, `SelectedConfig`, or manual mode).
- **Lean clarification:** in this rear-derived architecture the main differential counter-rotates the lean-control arms; the body-to-wheel lean relationship is structurally fixed at 1:1 and the wheels have no separate camber DOF. The `LeanAngle` presets represent chassis/body lean via opposite left/right arm deflection, not wheel camber. There is no independent `front_wheel_lean_ratio` parameter; see `specs/architecture/front-suspension-kinematics.md`.
- **Independent longitudinal wheel position:** `Parameters.FrontWheelbasePosition` (default 350 mm) is independent of `Parameters.SuspensionArmLength` and drives the arm beam/wheel-end boss, knuckle, wheel placements and steering rod endpoints.
- **Differential cluster tilt / steering column:** the differential housing, carrier, main pinions, driven/idler inner steering pinions and steering input shaft are grouped under `Differential_Cluster_Tilt` and rotated about the lean-arm lateral `X_CAD` axle through the differential centre by `DifferentialAssemblyRotationAngle = SteeringColumnAngle` (25°), i.e. reduced by 130° about the axle from the previous 155° arrangement. The differential centre and lateral outputs remain on the lean-arm axle while the steering column is inclined ~25° above horizontal **backward/up toward the driver**, with the steering wheel centre at global `(0, +889.97, 640) mm` neutral. The output side gears and steering output shafts/rods remain aligned with the lean arms and steering knuckles.
- **Steering wheel/column hierarchy:** `Steering_InputWheel` and `Steering_InputWheelHub` are PartDesign features inside the `Steering_Input_Shaft` body (underscore name), which is a child of `Differential_Cluster_Tilt`; they therefore inherit both the steering input rotation and the 25° cluster tilt. Their raw feature placements are in the untilted body-local frame (`Steering_InputWheel.Placement.Base.y = -SteeringInputShaftEndOffset = -981.97 mm`), while the evaluated global neutral placement is `(0, +889.97, 640) mm` and the torus/shaft axis maps to `(0, cos25°, sin25°)`. This is verified by `getGlobalPlacement()` and is not a separate world-vertical placement.
- **Steering column length and wheel height:** `SteeringInputShaftEndOffset` is derived from `FrameLowestPointZ (40 mm)`, `SteeringWheelHeightAboveFrameLowest (600 mm)`, `AxleHeight (225 mm)` and `SteeringColumnAngle (25°)`: `(40 + 600 - 225) / sin(25°) = 981.97 mm`. The steering wheel centre is therefore at `(0, +889.97, 640) mm` neutral: 600 mm above the frame lowest point, inclined 25° above horizontal.
- **Steering wheel size:** `SteeringWheelDiameter = 360 mm`, `SteeringWheelRimTubeRadius = 20 mm` (40 mm rim tube diameter); the steering wheel torus outer radius is 180 mm and inner radius is 140 mm.
- **Frame:** no frame clearance cut-outs are required or included in the current arrangement (`Frame_SteeringColumnClearance` and `Frame_PinionClearance` were removed). The tilted differential/steering assembly clears the original frame geometry at all validated presets.

## Front-specific additions

### Nested inner steering inverter

- Scaled bevel gears located in the free central cavity inside the main differential cavity (main gear inner clearance starts at 27 mm).
- Inner side gears: `x_CAD = ±9..±15 mm`, pitch radii `InnerGearInnerRadius = 9 mm` to `InnerGearOuterRadius = 15 mm`, with hubs to `±19 mm`.
- Driven inner pinion: at `y_CAD = +9..+19 mm` on the steering-column side, axis `Y_CAD`, connected to the steering input shaft/wheel extending along the column.
- Idler inner pinion: at `y_CAD = -9..-19 mm` on the opposite side, rotating on a fixed carrier stub added to `Differential_Carrier`. A bore in the idler clears the fixed stub.
- Inner sun hubs are attached to coaxial steering output shafts of radius `SteeringShaftRadius = 4 mm`.

### Nested shafts

- Bores of radius `SteeringBoreRadius = 5 mm` were added along the lateral axis through:
  - `Diff_SideGear_Left` / `Diff_SideGear_Right`,
  - `Left_Pivot_Shaft` / `Right_Pivot_Shaft`,
  - `Left_Lean_Control_Arm` / `Right_Lean_Control_Arm` hubs.
- Steering output shafts run inside those bores from the inner sun gears `x_CAD = ±19 mm` to outboard ends `x_CAD = ±SteeringShaftOutboardOffset`, where `SteeringShaftOutboardOffset = PivotXOffset + LeanArmHubOutboardReach + 10 mm = ±375.79 mm`. Steering-rod lever eyes move inward accordingly, putting the steering rods closer to the vehicle longitudinal centreline and giving a neutral rod length of **350.3 mm**. The lean-control arm hubs and main pivot/lean shafts were lengthened by the same 34 mm: hub length `LeanArmHubLength = InboardReach (45) + OutboardReach (79) = 124 mm`, pivot shaft length `DiffShaftLength = 308.79 mm`, so the hub outer face (`Face2` region) is coplanar with the lean-arm plate outer face (`Face13` plane) at `x_CAD = ±(PivotXOffset + OutboardReach) = ±365.79 mm`; the merged planar outer face spans the hub and plate.
- The main differential housing received a clearance hole for the steering input shaft along `+Y_CAD`.
- The steering input shaft is independent of the main differential output/tilt path.

### Steering shaft knuckles and steering rods

- Each steering output shaft has an end lever (`Left_SteeringShaftKnuckle` / `Right_SteeringShaftKnuckle`) extending downward `-Z_CAD` by `SteeringLeverRadius = 60 mm`, with an eye at its tip.
- Each wheel steering knuckle (`Left_Steering_Knuckle` / `Right_Steering_Knuckle`) replaces the rear wheel carrier.
- The knuckle pivots about the arm-end kingpin axis through the fork eye centres at `(x_CAD = ±ForkEyeXOffset = ±450 mm, y_CAD = +FrontWheelbasePosition * cos(α), z_CAD = AxleHeight - FrontWheelbasePosition * sin(α))`, where `α` is the respective suspension-arm angle; the axis follows the arm fork tilt.
- **Arm-end kingpin fork:** the previous outer-tube `WheelEndBoss` and lateral `ArmSteeringBossBore` were removed and replaced by a fork made of two horizontal annular cheeks (`ArmForkCheekUpper` / `ArmForkCheekLower`) of outer radius `ArmEndBossRadius = 36 mm`, eye bore diameter 31 mm (`ArmForkHoleRadius = 15.5 mm`), thickness `ArmForkCheekThickness = 15 mm`, separated by `ArmForkCheekGap = 60 mm` (cheek inner faces at `z = ±30 mm`, outer faces at `±45 mm`). A rear bridge (`ArmForkBridge`, 34 mm wide, 30 mm long, 90 mm tall starting 32 mm behind the kingpin axis) joins the cheeks to the arm beam; the arm beam is trimmed to end at `FrontWheelbasePosition - ArmEndBossRadius = 314 mm` so it does not intrude into the fork eye or spindle path.
- **Vertical kingpin:** `LeftKnuckleVerticalKingpin` / `RightKnuckleVerticalKingpin` is radius `SteeringKnucklePinRadius = 15 mm` (30 mm diameter), length 115 mm (`SteeringKnuckleArmDrop + ArmForkCheekGap/2 + ArmForkCheekThickness + SteeringKnuckleKingpinOverhang = 60 + 30 + 15 + 10 mm`), extending from `z = -SteeringKnuckleArmDrop` (steering-arm level, 60 mm below axle) to 55 mm above the axle; it passes through both fork cheeks with 10 mm protrusion beyond the upper cheek. The 31 mm fork eye gives 0.5 mm radial clearance around the 30 mm kingpin.
- **Knuckle spindle:** `LeftKnuckleSpindle` / `RightKnuckleSpindle` diameter 30 mm (`SteeringKnuckleSpindleRadius = 15 mm`), length `SteeringKnuckleSpindleLength = 45 mm`, running only from the kingpin axis outboard to the axle stub/flange; the previous unused inboard spindle pin (old `Face5`/`Face10`) was removed.
- **Knuckle/fork alignment:** the knuckle is no longer world-vertical while the suspension arm moves. The knuckle placement rotation is `Rx(-α) * Rz(180° + θ)`, where `α` is the respective suspension-arm angle and `θ` the knuckle steer angle; its local `Z_CAD` kingpin axis therefore always coincides with the line through the centres of the two arm fork eyes. Wheel rim/tire placements and orientations follow the same transform, and wheel centres stay on the knuckle local spindle axis. Steering-rod eye endpoints also follow the tilted knuckle transform.
- **Horizontal steering arm:** the old vertical steering-arm post cylinder was removed; the knuckle steering eye now connects to the bottom of the extended vertical kingpin through a horizontal cylinder (`KnuckleSteeringArmHorizontal`, radius `SteeringKnuckleArmRadius = 10 mm` = 20 mm diameter, length `SteeringKnuckleArmLength = 60 mm`) at `z = -SteeringKnuckleArmDrop = -60 mm`. The existing `KnuckleSteeringEye` sphere (radius `SteeringKnuckleJointRadius/2 = 9 mm`) and steering-rod endpoints follow the knuckle transform; neutral rod length is **350.3 mm** and the neutral rod is approximately horizontal.
- **Diagonal arm-beam and shock lower mount:** each arm beam is a diagonal box from the hub to the fork bridge; `ArmBeam` is rotated in plan by `±MaxSteeringAngle`, and fork cheeks/bridge/bore are offset outboard by `ArmDiagonalOffset = FrontWheelbasePosition * tan(MaxSteeringAngle) = 163.21 mm`. The lower shock clevis remains at the existing arm-local outboard offset (`ShockLateralOffset = 57 mm`), which now lies on the **internal (vehicle-centre) side** of the diagonal arm beam. `LowerShockSupport` spans from the diagonal beam to the beam-side (outboard) shock ear without crossing the shock barrel; the shock absorber stays in the `x_CAD = ±(PivotXOffset + ShockLateralOffset) = ±343.79 mm` plane, still aligned with the lean-control arm upper clevis.
- **Narrowed wheel track:** `TrackWidth` was reduced from 1410 to **1120 mm**, `WheelXOffset` from 705 to **560 mm**, and `WheelCarrierLateralOffset` from 255 to **110 mm** while the fork centres remain at `x_CAD = ±450 mm`. Knuckle axle-stub length/position and flange position follow the wheel offset: axle stub runs from the 45 mm spindle to `WheelCarrierLateralOffset + WheelCarrierAxleExtra = 130 mm` from the fork station; the radius-38 flange sits at axial offsets 63–75 mm, inside the rim cavity (rim inner radius 122 mm) and 10 mm inboard of the wheel-hub inner face, leaving brake-disc packaging inside the wheel as a non-modelled space. At maximum steering ±25° the minimum tire-to-suspension-arm clearance is **33 mm**; minimum tire-to-lean-arm clearance is **99.5 mm** over the checked lean/suspension combinations. No new tire/arm, flange/arm, hub/knuckle or flipped-shock interference was found in presets A-G or the checked ±25° steering stress states.
- `Left_Steering_Rod` / `Right_Steering_Rod` connect the shaft-end lever eyes to the knuckle arm eyes.

### Wheel placement and provisional front geometry

- Wheels are driven by the same suspension arm angle and additionally steer with their knuckle angle about `+Z_CAD`.
- Because the rear-model shock absorbers sit close to the wheel inner envelope, front track/outboard offset were adjusted provisionally during development; the current minimized values are:
  - `WheelCarrierLateralOffset = 110 mm` (was 255 mm; fork station to wheel centre).
  - `WheelXOffset = 560 mm`, `TrackWidth = 1120 mm` (was 705/1410 mm).
  - At ±25° steering the minimum tire-to-suspension-arm clearance is 33 mm; the radius-38 knuckle flange remains inside the rim cavity (inner radius 122 mm) with 10 mm clearance to the wheel hub inner face.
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
| `SteeringShaftOutboardOffset` | 375.79 mm derived (`PivotXOffset + LeanArmHubOutboardReach + 10 mm`) |
| `TrackWidth` | 1120 mm (minimized track; was 1410 mm) |
| `WheelXOffset` | 560 mm derived (`= TrackWidth/2`) |
| `WheelCarrierLateralOffset` | 110 mm derived (`WheelXOffset - ForkEyeXOffset`) |
| `WheelCarrierFlangeXOffset` | 75 mm derived (`WheelCarrierLateralOffset - WheelHubWidth/2 - WheelCarrierFlangeInset`) |
| `LeanArmPlateThickness` / `LeanArmForkSlotWidth` | 44 mm / 34 mm (5 mm fork cheeks; clears flipped shock barrel) |
| `LeanArmHubInboardReach` | 45 mm |
| `LeanArmHubOutboardReach` | 79 mm derived (`ShockLateralOffset + LeanArmPlateThickness/2`) |
| `LeanArmHubLength` | 124 mm derived (`InboardReach + OutboardReach`) |
| `DiffShaftLength` | 308.79 mm derived (pivot shaft to hub outer face) |
| `SteeringInputShaftEndOffset` | 981.97 mm derived (column/axial distance from differential centre to steering wheel centre; from height/angle formula) |
| `SteeringColumnAngle` | 25° (steering column inclination above horizontal) |
| `SteeringWheelHeightAboveFrameLowest` | 600 mm |
| `FrameLowestPointZ` | 40 mm |
| `SteeringWheelDiameter` | 360 mm |
| `SteeringWheelRimTubeRadius` | 20 mm (40 mm rim tube diameter) |
| `DifferentialAssemblyRotationAngle` | 25° derived (`= SteeringColumnAngle`, about lean-arm X axle; reduced by 130° from previous 155°) |
| `SteeringLeverRadius` | 60 mm |
| `ForkEyeXOffset` | 450 mm (fork eye centres remain ±450 mm; spacing 900 mm) |
| `ArmDiagonalOffset` | 163.21 mm derived (`FrontWheelbasePosition * tan(MaxSteeringAngle)`) |
| `PivotXOffset` | 286.79 mm derived (`ForkEyeXOffset - ArmDiagonalOffset`) |
| `SuspensionArmPivotSpacing` | 573.58 mm derived (`2 * PivotXOffset`; reduced from 900 mm) |
| `FrameBearingInboardOffset` | 150 mm |
| `FrameBearingXOffset` | 136.79 mm derived (`PivotXOffset - FrameBearingInboardOffset`) |
| `SteeringKnuckleArmLength` | 60 mm |
| `SteeringKnuckleArmDrop` | 60 mm |
| `SteeringKnuckleArmRadius` | 10 mm (20 mm diameter horizontal steering arm cylinder) |
| `SteeringKnucklePinRadius` | 15 mm (30 mm diameter vertical kingpin) |
| `SteeringKnuckleSpindleRadius` | 15 mm (30 mm diameter knuckle spindle) |
| `SteeringKnuckleSpindleLength` | 45 mm outboard from kingpin axis (unused inboard pin removed) |
| `SteeringKnuckleJointRadius` | 18 mm (steering eye diameter; radius 9 mm) |
| `SteeringKnuckleKingpinOverhang` | 10 mm above upper fork cheek |
| `ArmEndBossRadius` | 36 mm (fork cheek outer radius) |
| `ArmForkCheekGap` | 60 mm between fork cheek inner faces |
| `ArmForkCheekThickness` | 15 mm |
| `ArmForkHoleRadius` | 15.5 mm (cheek eye diameter 31 mm) |
| `ArmForkBridgeLength` / `ArmForkBridgeStartOffset` | 30 mm / 32 mm |
| `InnerGearConeHeight/InnerRadius/OuterRadius/Hub*` | 6 / 9 / 15 / 8 mm, hubs 4 mm |

## Dependencies

- FreeCAD `Part`, `PartDesign`, `App::VarSet`/`App::DocumentObjectGroup`.
- No external Python modules required to open or recompute.

## Known limitations

- Gear teeth are not modeled; simplified cones/hubs are used as in the rear model.
- Steering rod closure is approximate: rod length is expression-driven between actual endpoints; it changes slightly with steering/lean/suspension (about 1.7–2.2 mm over tested ±20° steering and ±15° lean).
- The wheel-end steering pivot is a simplified vertical kingpin/fork arrangement with the knuckle aligned to the arm fork; detailed bearing/ball-joint geometry is deferred. Because the steering eye follows the tilted knuckle, steering-rod length varies with suspension-arm angle (neutral 350.3 mm; 325.9-374.7 mm at ±24° arms), and bump-steer optimization is deferred. Preset configurations A-G and tested steering/arm/lean states remain free of new unintended interference. Brake discs/calipers are not modeled; only the in-wheel flange/rim/hub packaging space is reserved.
- The front track and wheel outboard offset were increased relative to the rear model for steered-wheel clearance; these are provisional packaging values.
- Left/Right user-facing Labels, group labels and expression side names are swapped for the new orientation. FreeCAD's internal object `Name` identifiers are read-only through the API and may retain pre-flip tokens (for example the internal `Left_Lean_Arm` carries the `Right_Suspension_Arm` label); use the Labels as the authoritative side names. Newly added fork/knuckle features were also relabelled so their user-facing Labels match the physical side (`RightArmFork*` on the world-right suspension arm, `LeftArmFork*` on the world-left suspension arm; likewise `RightKnuckleSteeringArmHorizontal` / `LeftKnuckleSteeringArmHorizontal`). Configurations F (`RoadLeft`) applies `-12°` to the left suspension arm (left wheel bump/up) and G (`RoadRight`) applies `+12°` to the right suspension arm (right wheel droop/down), consistent with the rear model convention.
- The steering column extends ~982 mm from the differential centre to place the 360 mm steering wheel 600 mm above the frame lowest point; the steering wheel sits ~890 mm along `+Y_CAD` from the differential in the current arrangement and should be checked against the future cockpit/chassis envelope.
- No dynamic simulation, strength or manufacturing validation was performed.

## Related documentation

- Specification: `specs/tasks/005-front_suspension_kinematic_architecture.md`.
- Architecture decisions: `specs/architecture/front-suspension-kinematics.md`.
- Report: `reports/engineering/FRONT_SUSPENSION_ENGINEERING_REPORT.md`.
- Screenshots and multi-view animation: `media/005-front-suspension/`, including the 1920×1440 2×2 mosaic `front-suspension-animation.mp4` (current isometric, driver view, inside-vehicle suspension close-up, and left-upper-front view).
- Base model: `src/suspension/rear/TILTO_Rear_Suspension.FCStd`.
