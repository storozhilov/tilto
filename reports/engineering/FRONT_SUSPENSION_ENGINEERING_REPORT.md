# Task 005 — Front Suspension: Rear-Derived Kinematic Architecture

Model file: `src/suspension/front/FrontSuspension.FCStd`  
Base model: `src/suspension/rear/TILTO_Rear_Suspension.FCStd`

## Summary

The front suspension model is derived from the TILTO rear suspension model. The rear frame, main differential, lean-control arms, suspension arms, bearing supports, shock absorbers, wheels and tires are preserved. The front-specific difference is a **steering shaft and nested inner steering inverter**, plus steering knuckles at the wheel ends and steering rods.

The front module is oriented with **vehicle forward = `-Y_CAD`** (`+Y_CAD` points aft): the lean-control shafts/pivot axis are forward of the wheel plane, front wheels sit aft of the pivot at `+FrontWheelbasePosition (+350 mm neutral)`, and the frame upper beam and cabin-side structure are forward at `-Y_CAD`. Vehicle-left is `+X_CAD` (`Left_*` objects). The steering output shafts are nested coaxially inside hollow main tilt output components. Each steering output shaft ends in a steering-shaft knuckle/lever, connected by a steering rod to the steering knuckle at the wheel. The model recomputes without errors.

## Implemented Changes

### Preserved rear architecture

- `Frame`, `Differential` main bevel gears, housing and carrier.
- Main differential output relationship: `LeftArmAngle = +LeanAngle`, `RightArmAngle = -LeanAngle`, `theta_left + theta_right = 0`.
- `Left/Right_Lean_Control_Arm`, `Left/Right_Lean_Arm`, `Left/Right_Bearing_Support`, pivot shafts and shock absorbers.
- Rim, tire profile and rounded motorcycle-style tires.
- `Configurations` presets retained for lean/suspension configurations.
- `Kinematic_Constraints` expressions restored/kept for lean, counter-rotation and shock geometry, plus new steering expressions.

### Front-specific modifications

- **Orientation and side labels**: the CAD frame uses vehicle forward = `-Y_CAD`; frame structure is forward at `y_CAD < 0`; front wheels are at `y_CAD = +350 mm` (aft of the pivot); vehicle-left is `x_CAD > 0` (`Left_*` objects) and vehicle-right is `-X_CAD`; positive `LeanAngle` lowers the left wheel / raises the right wheel.
- **Hollowed tilt output path** along lateral `X_CAD`:
  - `SideGear_Bore_Left/Right` radius 5 mm through main side gears.
  - `PivotShaft_Bore_Left/Right` radius 5 mm through `x = -520..-50` / `50..520 mm`.
  - `LeanHub_Bore_Left/Right` radius 5 mm through lean-control arm hubs.
- **Nested inner steering inverter** inside the main differential:
  - `Left_Inner_Steering_Shaft` / `Right_Inner_Steering_Shaft`: inner bevel sun gears (9–15 mm radius, hubs at ±15..±19 mm) and steering output shafts radius 4 mm from `x = ±19` to `x = ±SteeringShaftOutboardOffset = ±375.79 mm` (lengthened with the extended lean-arm hubs/plate plane).
  - `Steering_Input_Shaft`: driven inner bevel pinion at `+Y` on the steering-column side; input shaft extends along `+Y` to the steering wheel centre at `Y = +889.97 mm`, with the column tilted 25° upward/backward; rotates about its column axis.
  - `Steering_Idler_Pinion`: idler bevel pinion at `-Y` (opposite the steering-column side), bore radius 4.3 mm clearing fixed `Carrier_InnerIdlerStub` radius 4 mm added to `Differential_Carrier`.
  - `Housing_SteeringShaftHole` radius 8 mm through the main housing along `+Y` for steering input shaft clearance.
- **Steering shaft end knuckles and steering rods**:
  - Each steering output shaft carries a downward lever (`SteeringShaftKnuckle`) length 60 mm with an eye at `z = 165 mm` neutral.
  - Steering rods `Left_Steering_Rod` / `Right_Steering_Rod` connect the lever eyes to the wheel knuckle arm eyes.
- **Steering knuckles**:
  - `Left_Steering_Knuckle` / `Right_Steering_Knuckle` replace the rear wheel carriers, pivoting about the fork kingpin axis; the rotation follows `Rx(-α) * Rz(180° + θ)` and is not world-vertical during arm travel.
  - Each has an explicit long vertical kingpin (`Left/RightKnuckleVerticalKingpin`, radius 10 mm, length 96 mm along `Z_CAD`) extending from `z = -50 mm` (steering-arm level) to `z = +46 mm`; it passes through both fork cheeks with 10 mm overhang above the upper cheek.
  - **Arm-end kingpin fork:** two horizontal annular fork cheeks (outer radius `ArmEndBossRadius = 36 mm`, eye bore diameter 31 mm / `ArmForkHoleRadius = 15.5 mm`, thickness `ArmForkCheekThickness = 15 mm`, gap `ArmForkCheekGap = 60 mm`) plus a rear bridge (`ArmForkBridge`, 34 x 30 x 90 mm) join the cheeks to the arm beam. The arm beam ends at `FrontWheelbasePosition - ArmEndBossRadius = 314 mm` to clear the fork eye/spindle. The vertical fork eye gives 0.5 mm radial clearance around the 30 mm kingpin.
  - Each knuckle has a central spindle radius 15 mm (30 mm diameter) of length `SteeringKnuckleSpindleLength = 45 mm` outboard only. The vertical kingpin is radius 15 mm (30 mm diameter), length 115 mm. The horizontal inboard steering arm cylinder is radius 10 mm (20 mm diameter) and length 60 mm at `z = -SteeringKnuckleArmDrop = -60 mm`, with steering eye sphere radius 9 mm, axle stub radius 20 mm to the wheel hub, and flange radius 38 mm. `SteeringKnuckleArmDrop = 60 mm` clears the enlarged horizontal steering arm from the thicker lower fork cheek.
  - **Knuckle–fork alignment:** the knuckle placement rotation is `Rx(-α) * Rz(180° + θ)`, where `α` is the respective suspension-arm angle and `θ` the knuckle steer angle. The knuckle vertical kingpin axis coincides with the line through both fork eye centres for all arm and steering angles; wheel rims/tires use the same rotation and their centres follow the tilted knuckle spindle axis.
  - **Horizontal steering-arm cylinder:** the steering arm is a horizontal cylinder from the bottom of the extended kingpin to the steering eye (no vertical steering-arm post).
  - **Close-fit interference check:** presets A-G show zero arm-knuckle intersection volume with the 31 mm eye around the 30 mm kingpin; a sweep over ±24° arm / ±25° steering also gives zero arm-knuckle intersection. Steering-rod eye endpoints follow the tilted knuckle transform, so rod length varies with suspension arm angle (neutral 350.3 mm; 325.9-374.7 mm at ±24° arm).
  - **Diagonal suspension arms and narrowed pivot stations:** `ForkEyeXOffset = 450 mm` keeps both fork eye centres at `x = ±450 mm`, `y = FrontWheelbasePosition`, spacing 900 mm. `ArmDiagonalOffset = FrontWheelbasePosition * tan(MaxSteeringAngle) = 163.21 mm`, so `PivotXOffset = 450 - 163.21 = 286.79 mm` and `SuspensionArmPivotSpacing = 573.58 mm`; the horizontal-plane arm axis angle equals `MaxSteeringAngle = 25°`. Frame bearing posts are at `FrameBearingXOffset = PivotXOffset - 150 mm = 136.79 mm` (spacing 273.58 mm). Arm beams are rotated diagonal boxes connecting hub to fork bridge; fork cheeks/bridge/bore are offset by `ArmDiagonalOffset`; knuckle/wheel x stations are at `ForkEyeXOffset` and the steering/wheel transforms are unchanged.
  - **Shock lower mounts on arm internal side:** the suspension-arm lower shock clevis is at arm-local `ShockLateralOffset = 57 mm`, on the internal (centreline) side of the diagonal arm beam. `LowerShockSupport` connects the diagonal beam to the beam-side (outboard) shock ear without passing through the shock barrel; shock upper/lower mounts are aligned in the `x = ±(PivotXOffset + 57) = ±343.79 mm` plane and shock lengths are unchanged.
  - **Shock absorbers installed upside-down:** lower/upper eye positions and shock length are unchanged; `Barrel` is at the upper end (`Placement.Base.z = ShockLength - ShockBarrelStartZ - ShockBarrelLength`) and `PistonRod` starts at `ShockRodUpperEndOffset = 9 mm` from the lower eye with the same rod height expression. To clear the barrel near the upper clevis throughout travel, the lean-arm plate is `LeanArmPlateThickness = 44 mm`, the fork slot is `LeanArmForkSlotWidth = 34 mm` (two 5 mm cheeks), and the slot bottom is at `ShockUpperMountZ - ShockEyeOuterRadius - 10 - ShockBarrelOuterRadius - 9 = 100 mm` in arm-local Z. Presets A-G and the checked ±25° steering/arm/lean stress states show no shock/lean-arm interference.
  - **Steering rod position:** steering output shaft outboard ends and lever eyes are at `±SteeringShaftOutboardOffset = ±375.79 mm`, close to the longitudinal centreline; steering-rod neutral length is 350.3 mm with lever start `x = ±375.79`, knuckle eye end `x = ±390`, improving steering-link packaging.
  - **Lean-control arm hub/plate alignment and shaft length:** `LeanArmHubInboardReach = 45 mm`, `LeanArmHubOutboardReach = ShockLateralOffset + LeanArmPlateThickness/2 = 79 mm` (with 44 mm plate), hub length `LeanArmHubLength = 124 mm`; main pivot/lean shaft length `DiffShaftLength = 308.79 mm` (outer ends at `x = ±365.79 mm`) and steering output shafts reach `±375.79 mm`. The lean-control arm hub outer face is coplanar with the lean-arm plate outer face at `x = ±365.79 mm` (one merged planar face). Lean-arm hub and plate/shaft clearances are maintained over presets and steering/arm sweeps.
  - **Wheel track and axle length:** `TrackWidth = 1120 mm`, `WheelXOffset = 560 mm`, `WheelCarrierLateralOffset = 110 mm`, with fork centres at ±450 mm. `Left/RightKnuckleAxleStub` spans from the 45 mm spindle station to `WheelCarrierLateralOffset + WheelCarrierAxleExtra = 130 mm` from the fork; the radius-38 `Left/RightKnuckleFlange` sits at axial offsets 63–75 mm (`WheelCarrierFlangeXOffset = 75 mm` outboard face), inside the rim inner radius 122 mm and 10 mm inboard of the wheel-hub inner face. At maximum steering ±25°: minimum tire-to-suspension-arm clearance **33.0 mm**, minimum tire-to-lean-arm clearance **99.5 mm** over the checked lean/suspension states; no tire/arm, flange/arm or hub/knuckle interference. Brake discs/calipers are not modelled; the in-wheel space is reserved packaging space.
- **Wheels**: rim and tire placements include knuckle steering rotation about `+Z_CAD` and follow suspension arm travel.
- **Provisional front packaging**:
  - `FrontWheelbasePosition = 350 mm` is an independent longitudinal pivot-to-wheel-centre parameter, separate from `SuspensionArmLength`. It drives the arm beam length/end boss, steering knuckle placement, wheel placement and steering-rod endpoints. Setting `FrontWheelbasePosition = 400 mm` verified that the arm beam, arm end boss, knuckles, wheels and rod endpoints move consistently without editing arm angles.
  - `WheelCarrierLateralOffset = 110 mm`, `WheelXOffset = 560 mm`, `TrackWidth = 1120 mm`, giving 33 mm minimum tire-to-suspension-arm clearance at ±25° steering and 10 mm flange-to-wheel-hub clearance; see validation.
- **Lean arm plate orientation, length and upper shock mount**: lean-control arm side plates are vertical in neutral. `ShockUpperMountY = 0 mm` and `ShockUpperMountZ = 150 mm`, giving `LeanArmPlateAngle = 90 deg`. `LeanArmDistalExtension` is not a parameter; plate length is derived as `sqrt(ShockUpperMountY^2 + ShockUpperMountZ^2) + ShockEyeOuterRadius + 3 mm = 168 mm` (retaining fork material above the 15 mm-radius upper eye). Recompute succeeds with no invalid objects, and interference checks at presets A-G show no unintended intersections. Shock lengths: neutral 281.8 mm; all presets A-G are within the provisional 250-350 mm range (minimum 252.9 mm at left-bump preset F, maximum 308.4 mm at right-droop preset G). Preset F applies `-12°` to the left suspension arm (left wheel up/bump); preset G applies `+12°` to the right suspension arm (right wheel down/droop), matching the rear-architecture naming.
- **Single lean-arm plate with mount-end fork**: a single vertical plate (`LeanArmPlateThickness = 44 mm`, `LeanArmPlateRootClearance = 10 mm`, width `LeanArmPlateWidth = 26 mm`) and a fork slot (`LeanArmForkSlotWidth = 34 mm`) at the shock absorber mount end. The slot leaves two 5 mm fork cheeks around the shock upper eye/barrel; the upper eye is mounted to the fork using the `UpperMountPin` (radius 6 mm, length `LeanArmPlateThickness + 12 mm`) through the fork ear holes. The slot extends down to `ShockUpperMountZ - ShockEyeOuterRadius - 10 mm - ShockBarrelOuterRadius - 9 mm` to clear the shock barrel through the full motion envelope. A final steering-shaft clearance bore (`SteeringBoreRadius = 5 mm`) is cut through the plate root/hub. Interference checks passed at presets A-G and the checked combined configurations.
- **Steering input end parameter, column tilt and wheel size**:
  - `Parameters.SteeringColumnAngle = 25°` (inclination above horizontal plane).
  - `Parameters.DifferentialAssemblyRotationAngle = SteeringColumnAngle = 25°` about the lean-arm lateral `X_CAD` axle. `Differential_Cluster_Tilt` parent rotates `Differential_Housing`, `Differential_Carrier`, `Diff_Pinion_Top/Bottom`, `Steering_Input_Shaft` and `Steering_Idler_Pinion` about the axle through the differential centre `(0,0,225)`. Side gears, steering output shafts, steering rods and wheel kinematics stay aligned with the lean arms.
  - `Parameters.SteeringInputShaftEndOffset` is derived: `(FrameLowestPointZ + SteeringWheelHeightAboveFrameLowest - AxleHeight) / sin(SteeringColumnAngle) = (40 + 600 - 225) / sin(25°) = 981.97 mm`. Steering wheel centre is at `(0, +889.97, 640) mm` neutral; height above the frame lowest point (`FrameLowestPointZ = 40 mm`) is 600 mm. It drives the steering input shaft length, wheel placement and hub placement.
  - `Parameters.SteeringWheelDiameter = 360 mm`, `SteeringWheelRimTubeRadius = 20 mm` (40 mm rim tube diameter); steering wheel torus outer diameter is 360 mm (outer radius 180 mm, inner radius 140 mm).
  - The frame has no clearance cuts; with the 25° cluster rotation the tilted differential/steering assembly clears the frame. Presets A-G show no intersections.
  - **Steering column parent/child and global placement check:** `Steering_InputWheel` and `Steering_InputWheelHub` are features inside the PartDesign body `Steering_Input_Shaft` (underscore name), whose parent is `Differential_Cluster_Tilt`; the cluster group contains `Steering_Input_Shaft`, `Differential_Housing`, `Differential_Carrier`, the top/bottom pinions and `Steering_Idler_Pinion`. The local feature placement `Steering_InputWheel.Placement.Base.y = -981.97 mm` is in the body-local untilted frame; after the body steering rotation and the inherited 25° parent tilt, `getGlobalPlacement()` gives wheel centre `(0, +889.97, 640) mm` neutral and wheel/shaft axis `(0, cos25°, sin25°) = (0, 0.9063, 0.4226)`. Thus the wheel is globally at the documented **aft/up tilted** position (inclined 25° above horizontal toward the driver), not at local y=-981.97 or frame height.
- **Lean relationship clarification**: the rear-derived architecture fixes the body-to-wheel lean relationship at 1:1 through equal main-differential side gears, counter-rotating lean-control arms and shocks acting on independent suspension arms. Wheels have no separate camber DOF; `LeanAngle` presets represent chassis/body lean by opposite arm deflection, not wheel camber. No `front_wheel_lean_ratio` parameter is implemented; see `specs/architecture/front-suspension-kinematics.md`.
- **Groups**: `Steering_Mechanism` contains the steering components; the left/right steering components are in `Left_Assembly` / `Right_Assembly`.

## Engineering Decisions

### Kinematic definitions

- Local CAD frame: `+X_CAD` lateral, vehicle-left; `+Y_CAD` longitudinal aft; `+Z_CAD` up. **Vehicle forward = `-Y_CAD`**. Vehicle mapping: `X_V = -Y_CAD`, `Y_V = +X_CAD`, `Z_V = +Z_CAD`. Front wheels are at `+Y_CAD = +350 mm` (aft of the pivot), frame structure is forward at `-Y_CAD`, vehicle-left is `+X_CAD` (`Left_*` objects), vehicle-right is `-X_CAD`.
- Positive `LeanAngle`: lean toward vehicle left; `LeftArmAngle = +LeanAngle`, `RightArmAngle = -LeanAngle`; preset left arm angle lowers left wheel and raises right wheel.
- Positive `SteeringAngle`: steer left.
- Inner steering inverter kinematics:
  - Driven planet at `+Y_CAD`: `SteeringPlanetAngle = -SteeringAngle` about `+Y_CAD`.
  - Idler planet at `-Y_CAD`: `SteeringIdlerAngle = -SteeringPlanetAngle` about `+Y_CAD`.
  - Output suns/steering shafts: `LeftSteeringShaftAngle = +SteeringPlanetAngle/ratio`, `RightSteeringShaftAngle = -SteeringPlanetAngle/ratio` about `+X_CAD`.
  - `SteeringThetaSum = LeftSteeringShaftAngle + RightSteeringShaftAngle = 0`.
- Both wheels steer in the same vehicle direction:
  - `LeftKnuckleSteerAngle = -LeftSteeringShaftAngle * LeftSteeringGain`.
  - `RightKnuckleSteerAngle = +RightSteeringShaftAngle * RightSteeringGain`.
  - With default ratio 1 and gains 1: both equal `+SteeringAngle` about `+Z_CAD`.
  - Separate left/right gains are provided to allow future Ackermann differentiation.
- Steering rods are expression-positioned between actual lever and knuckle eye endpoints.

### Gear ratios / assumptions

- Main tilt inverter: rear model `DifferentialPinionRatio = 1.0` retained; equal main gears counter-rotate outputs.
- Inner steering inverter: `InnerDifferentialRatio = 1.0` (equal inner bevel sun/planet scale), `InnerGearInnerRadius = 9 mm`, `InnerGearOuterRadius = 15 mm`, cone height 6 mm, hub radius 8 mm, axial stations ±9..±15 mm and hubs ±15..±19 mm.
- Tooth geometry not modeled; bevel cones/hubs are simplified as in the rear model.

### Packaging decisions

- Inner inverter side gears occupy lateral `|x| = 9..19 mm`, inside the main differential's central cavity (main gears start at `|x| = 27 mm`), preserving the nested arrangement.
- Steering input shaft routed along the inclined steering column: the column axis points along `(0, cos25°, sin25°)` in the Y-Z plane from the differential centre to the steering wheel at `y ≈ +890 mm`, `z = 640 mm`; the column is tilted **aft/up** 25° above horizontal toward the driver.
- Steering shaft levers point downward (`-Z_CAD`) so the steering rods run below the suspension arms and shock absorbers.
- Steering knuckle arms extend inboard (`+X_CAD` left, `-X_CAD` right) with a 60 mm vertical drop in the knuckle frame; the knuckle frame follows the arm fork rotation about X and steering rotation about the fork kingpin axis.

## Validation

### Recompute

`doc.recompute()` completes with no invalid/error objects. `Kinematic_Constraints` state is `Up-to-date`.

### Kinematic configurations

Using `Configurations.UsePreset = False` manual angles (or preserved presets) and `Parameters.SteeringAngle`:

| Configuration | Tilt L/R (°) | Susp arm L/R (°) | Steering shaft L/R (°) | Knuckle L/R (°) | Rod L/R (mm) | Shock L (mm) |
|---|---:|---:|---:|---:|---:|---:|
| Neutral | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 350.3 / 350.3 | 281.8 |
| Lean +15° | +15 / -15 | +12 / -12 | 0 / 0 | 0 / 0 | 337.8 / 362.8 | 274.7 |
| Lean -15° | -15 / +15 | -12 / +12 | 0 / 0 | 0 / 0 | 362.8 / 337.8 | 288.7 |
| Lean +30° | +30 / -30 | +24 / -24 | 0 / 0 | 0 / 0 | 325.9 / 374.7 | 267.6 |
| Lean -30° | -30 / +30 | -24 / +24 | 0 / 0 | 0 / 0 | 374.7 / 325.9 | 295.4 |
| Steer +20° | 0 / 0 | 0 / 0 | -20 / +20 | +20 / +20 | 350.5 / 350.5 | 281.8 |
| Steer -20° | 0 / 0 | 0 / 0 | +20 / -20 | -20 / -20 | 350.5 / 350.5 | 281.8 |
| Steer +25° | 0 / 0 | 0 / 0 | -25 / +25 | +25 / +25 | 350.6 / 350.6 | 281.8 |
| Combined (+20° steer, +15° lean, +12/-12° susp) | +15 / -15 | +12 / -12 | -20 / +20 | +20 / +20 | 339.3 / 361.8 | 274.7 |
| Left bump | 0 / 0 | -12 / 0 | 0 / 0 | 0 / 0 | 362.8 / 350.3 | 252.9 |

Checks:

- Tilt outputs remain equal/opposite: `theta_left + theta_right = 0`.
- Steering outputs remain equal/opposite: `SteeringThetaSum = 0`.
- Both wheel rim rotations at ±20° steering are identical: both wheels share the same heading rotation (rotation about `+Z_CAD` of `180° + knuckle angle` on the rotated geometry), i.e., both wheels steer the same direction. Positive steering lowers/widens the left-wheel path and narrows/turns the right-wheel path consistently: at +20°, wheel centres are left `(-689.6, 262.8, 225)` and right `(689.6, 437.2, 225)`.
- Lean +15° with preset arms (+12/-12°) puts left wheel centre at `(-560, 342.4, 152.2)` (down) and right at `(560, 342.4, 297.8)` (up), preserving the left-lean direction.
- Steering input rotation does not change tilt outputs (`LeftArmAngle/RightArmAngle` stay at lean values); lean/suspension inputs do not change steering shaft angles.
- Shock lengths change with lean/suspension as in the rear model.
- Nested shafts rotate independently: steering shaft angles change while hollow tilt output angles remain independent; geometry has full bore clearance.

### Interference checks

Pairwise solid intersection checks were run for neutral, ±20°/±25° steering, ±15°/±30° lean, independent suspension travel, and combined configurations over the steering components.

Results:

- No new unintended interference between the steering shafts/inner inverter/knuckles/rods and the rear-derived suspension components outside the steering rod end joints.
- Intentional/expected contacts excluded from the new-interference count:
  - Steering rod ends inside the shaft-end lever eye and knuckle steering eye (pin-joint connection regions).
  - Rear-model baseline assembly contacts preserved unchanged: frame/bearing posts, frame/differential housing, housing/carrier, pivot shafts inside lean-control arm hubs, rim/tire intersections of the revolved tire profile inside the rim envelope.
- Wheel steering clearance to the rear-derived shock absorbers is maintained with the minimized wheel offset (`WheelCarrierLateralOffset = 110 mm`); at ±20° and ±25° steering no tire/shock/arm overlap occurred. Minimum tire-to-suspension-arm clearance at ±25° steering is 33 mm; minimum tire-to-lean-control-arm clearance is 99.5 mm in the checked lean/suspension states.
- Presets A-G: the arm-end fork clears the knuckle with zero arm-knuckle intersection on both sides (the only knuckle/rod hits are the pre-existing intentional steering-rod end pin joints). A sweep over ±24° suspension arm and ±25° steering also gives zero arm-knuckle intersection. The close-fit 31 mm eye remains aligned with the 30 mm kingpin throughout because the knuckle follows the fork rotation about X.
- With the 25° differential cluster rotation, interference checks at presets A-G show no intersections with the frame.

### Screenshots

Actual FreeCAD screenshots in `media/005-front-suspension/`:

- `neutral-position.png` — neutral preset
- `lean-positive.png` — preset B (+15° lean, +12/-12° suspension arms)
- `lean-negative.png` — preset D (-15° lean, -12/+12° suspension arms)
- `steering-left.png` — +20° steering, neutral lean/suspension
- `steering-right.png` — -20° steering, neutral lean/suspension
- `combined-motion.png` — +20° steering with +15° lean preset
- `nested-shafts-detail.png` — isolated main differential outputs with nested steering input shaft, idler, inner sun gears and steering output shafts with end levers (housing/frame/suspension hidden)

Animation: `media/005-front-suspension/front-suspension-animation.mp4` (**25.0 s, 20 fps, 1920×1440 2×2 mosaic, H.264 CRF 16**) demonstrates transitions through neutral, tilt left, tilt-left + steer left, right-wheel bump, left-wheel pothole, transition to steer right while tilted left, left-wheel bump, right-wheel pothole, tilt right + steer right, left-wheel bump and right-wheel pothole while tilted right, then return to straight/vertical. The four synchronized panels show: (1) current isometric view, (2) driver view through the steering wheel toward the front suspension, (3) close-up of the suspension/fork/shock/steering-rod elements from inside the vehicle, and (4) left-upper-front view. Phase captions and view labels are burned into the mosaic.

## Known Limitations

1. **Steering link closure is approximate**: steering rods are expression-oriented rods between actual attachment endpoints; rod length varies substantially with suspension-arm angle because the knuckle steering eye follows the fork tilt (350.3 mm neutral; 350.5–350.6 mm near ±20/±25° steering; 325.9–374.7 mm at ±24° arms). Rigid four-bar closure, Ackermann synthesis and bump-steer optimization are deferred.
2. **Simplified gears**: inner and main bevel gears are cones/hubs without tooth geometry; tooth contact/backlash/ratios are kinematic expressions, not geometric meshing.
3. **Simplified steering pivot and bump steer**: knuckle turns about an explicit vertical kingpin axis inside a close-fit arm-end fork (31 mm eye around 30 mm kingpin) and follows the arm fork rotation about X. Neutral and checked sweeps are interference-free; steering-rod length varies substantially with suspension-arm angle (325.9–374.7 mm at ±24° arms) and the steering rods are inboard (outboard shaft ends ±375.79 mm). Detailed bearing/ball-joint design and bump-steer compensation are not modeled.
4. **Minimized front packaging**: TrackWidth is 1120 mm (`WheelXOffset = 560 mm`, `WheelCarrierLateralOffset = 110 mm`) with 33 mm minimum tire-to-arm clearance at full ±25° steering. Brake discs and calipers are not modeled; the radius-38 knuckle flange is kept inside the rim cavity (inner radius 122 mm) with 10 mm clearance to the wheel hub, reserving in-wheel brake packaging space. Final brake and wheel-housing design should recheck this envelope.
5. **Inherited rear-model limitations**: detailed springs/dampers dynamics, bearing/seal design, strength/fatigue analysis and manufacturing details remain out of scope.
6. **Steering input location**: the inner inverter input shaft is inclined 25° above horizontal backward/up by the `Differential_Cluster_Tilt` rotation, with a 360 mm steering wheel centred ~600 mm above the frame lowest point; final steering column/cockpit mounting is not defined.
7. **Internal object names**: user-facing Labels, group labels and expression side names reflect the vehicle sides. FreeCAD's internal object `Name` identifiers are read-only via the API and may not match the Labels (e.g., internal `Left_Lean_Arm` has label `Right_Suspension_Arm`); use Labels as authoritative side names.

## Unresolved Questions

- Final inner steering inverter tooth counts, cone dimensions and load capacity.
- Exact steering shaft routing/steering wheel location and whether the inner inverter ratio should differ from 1.
- Final steering pivot geometry, Ackermann geometry, steering arm lengths and bump-steer compensation.
- Final front track width and wheel outboard offset (current values are provisional for clearance).
- Required steering and lean travel limits and mechanical stops.
- Front body-to-wheel lean ratio is fixed at 1:1 by the current rear-derived architecture; revisiting it would require an architecture change or separate actuator.

## References

- `specs/tasks/005-front_suspension_kinematic_architecture.md`
- `specs/architecture/front-suspension-kinematics.md`
- `AGENTS.md`
- `src/suspension/rear/TILTO_Rear_Suspension.FCStd`
- `src/suspension/rear/README.md`
- `src/suspension/front/FrontSuspension.FCStd`
- `src/suspension/front/README.md`
