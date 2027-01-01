# Task 005 — Front Suspension: Rear-Derived Kinematic Architecture

Model file: `src/suspension/front/FrontSuspension.FCStd`  
Base model: `src/suspension/rear/TILTO_Rear_Suspension.FCStd`

## Summary

The front suspension model was re-created starting directly from the existing TILTO rear suspension model. The rear frame, main differential, lean-control arms, suspension arms, bearing supports, shock absorbers, wheels and tires are preserved. The front-specific difference is a **steering shaft and nested inner steering inverter**, plus steering knuckles at the wheel ends and steering rods.

The steering output shafts are nested coaxially inside hollow main tilt output components. Each steering output shaft ends in a steering-shaft knuckle/lever, connected by a steering rod to the steering knuckle at the wheel. The model recomputes without errors.

## Implemented Changes

### Preserved rear architecture

- `Frame`, `Differential` main bevel gears, housing and carrier.
- Main differential output relationship: `LeftArmAngle = +LeanAngle`, `RightArmAngle = -LeanAngle`, `theta_left + theta_right = 0`.
- `Left/Right_Lean_Control_Arm`, `Left/Right_Lean_Arm`, `Left/Right_Bearing_Support`, pivot shafts and shock absorbers.
- Rim, tire profile and rounded motorcycle-style tires.
- `Configurations` presets retained for lean/suspension configurations.
- `Kinematic_Constraints` expressions restored/kept for lean, counter-rotation and shock geometry, plus new steering expressions.

### Front-specific modifications

- **Hollowed tilt output path** along lateral `X_CAD`:
  - `SideGear_Bore_Left/Right` radius 5 mm through main side gears.
  - `PivotShaft_Bore_Left/Right` radius 5 mm through `x = -520..-50` / `50..520 mm`.
  - `LeanHub_Bore_Left/Right` radius 5 mm through lean-control arm hubs.
- **Nested inner steering inverter** inside the main differential:
  - `Left_Inner_Steering_Shaft` / `Right_Inner_Steering_Shaft`: inner bevel sun gears (9–15 mm radius, hubs at ±15..±19 mm) and steering output shafts radius 4 mm from `x = ±19` to `x = ±505 mm`.
  - `Steering_Input_Shaft`: driven inner bevel pinion at `-Y`, input shaft along `-Y` to `Y = -155 mm`, steering input wheel; rotates about `+Y`.
  - `Steering_Idler_Pinion`: idler bevel pinion at `+Y`, bore radius 4.3 mm clearing fixed `Carrier_InnerIdlerStub` radius 4 mm added to `Differential_Carrier`.
  - `Housing_SteeringShaftHole` radius 8 mm through the main housing along `-Y` for steering input shaft clearance.
- **Steering shaft end knuckles and steering rods**:
  - Each steering output shaft carries a downward lever (`SteeringShaftKnuckle`) length 60 mm with an eye at `z = 165 mm` neutral.
  - Steering rods `Left_Steering_Rod` / `Right_Steering_Rod` connect the lever eyes to the wheel knuckle arm eyes.
- **Steering knuckles**:
  - Removed rear `Left_Wheel_Carrier` / `Right_Wheel_Carrier`.
  - Added `Left_Steering_Knuckle` / `Right_Steering_Knuckle`, pivoting about the **vertical** `+Z_CAD` axis at the arm wheel-end point (`Placement.Rotation.Axis = vector(0;0;1)`).
  - Each has an explicit vertical kingpin (`Left/RightKnuckleVerticalKingpin`, radius 10 mm, length 44 mm along `Z_CAD`) inside the 25 mm radius arm-boss bore; this is the steering pivot axis.
  - Each also has a central spindle radius 10 mm through the arm-boss bore, inboard steering arm length 60 mm with 50 mm downward drop, steering eye, axle stub radius 20 mm to the wheel hub, and flange radius 38 mm.
- **Wheels**: rim and tire placements now include knuckle steering rotation about `+Z_CAD` and follow suspension arm travel.
- **Provisional front packaging**:
  - `FrontWheelbasePosition = 350 mm` is an independent longitudinal pivot-to-wheel-centre parameter, separate from `SuspensionArmLength`. It drives the arm beam length/end boss, steering knuckle placement, wheel placement and steering-rod endpoints. A verification change to 400 mm moved the arm beam, arm end boss, knuckles, wheels and rod endpoints consistently without editing arm angles.
  - `WheelCarrierLateralOffset = 255 mm`, `WheelXOffset = 705 mm`, `TrackWidth = 1410 mm` (increased from rear 150/600/1200 mm) to keep the steered tire envelope clear of the rear-derived shock absorbers over ±25° steering.
- **Lean arm plate orientation**: lean-control arm side plates are vertical in neutral. `ShockUpperMountY` was changed from 50 mm to `0 mm` and `ShockUpperMountZ` from 80 mm to `94.34 mm` (`sqrt(50^2 + 80^2)`), preserving the original 94.34 mm radial mount distance and 112.34 mm plate length while setting `LeanArmPlateAngle = 90 deg`. Recompute succeeds with no invalid objects, and interference checks at presets A-G show no new unintended intersections. Shock lengths change as a consequence: neutral 260.8 mm (was 305.9 mm); presets B/C/D/E remain within 250-350 mm, while the left-bump preset F reaches 241.5 mm, below the provisional 250 mm minimum - shock stroke/mount geometry should be revisited if bump travel is required.
- **Single lean-arm plate with mount-end fork**: removed the two full-length `SidePlate` features and replaced them with a single vertical plate (`LeanArmPlateThickness = 38 mm`, `LeanArmPlateRootClearance = 10 mm`, width `LeanArmPlateWidth = 26 mm`) and a fork slot (`LeanArmForkSlotWidth = 22 mm`) at the shock absorber mount end. The slot leaves two 8 mm fork cheeks around the shock upper eye; the upper eye is mounted to the fork using the `UpperMountPin` (radius 6 mm, length `LeanArmPlateThickness + 12 mm`) through the fork ear holes. The slot extends down to `ShockUpperMountZ - (ShockEyeOuterRadius + 10 mm)` to clear the shock rod through the full motion envelope. A final steering-shaft clearance bore (`SteeringBoreRadius = 5 mm`) is cut through the plate root/hub. Interference checks passed at presets A-G and the animation/road-irregularity combined configurations.
- **Steering input rear-end parameter**: `Parameters.SteeringInputShaftRearEndOffset` (default 155 mm) is a positive-length parameter driving the steering input shaft length, steering input wheel Y position (`-offset`) and wheel hub position (`-offset - 7 mm`). Verified with `155 -> 180 mm`: shaft height changed 136 -> 161 mm, wheel Y changed -155 -> -180 mm, hub Y changed -162 -> -187 mm.
- **Lean relationship clarification**: the rear-derived architecture fixes the body-to-wheel lean relationship at 1:1 through equal main-differential side gears, counter-rotating lean-control arms and shocks acting on independent suspension arms. Wheels have no separate camber DOF; `LeanAngle` presets represent chassis/body lean by opposite arm deflection, not wheel camber. No `front_wheel_lean_ratio` parameter is implemented; see `specs/architecture/front-suspension-kinematics.md`.
- **Groups**: added `Steering_Mechanism`; new left/right steering components added to `Left_Assembly` / `Right_Assembly`.

## Engineering Decisions

### Kinematic definitions

- Local CAD frame follows the rear model: `+X_CAD` lateral right, `+Y_CAD` forward, `+Z_CAD` up. Vehicle mapping: `X_V = +Y_CAD`, `Y_V = -X_CAD`, `Z_V = +Z_CAD`.
- Positive `LeanAngle`: lean toward vehicle left; `LeftArmAngle = +LeanAngle`, `RightArmAngle = -LeanAngle`.
- Positive `SteeringAngle`: steer left.
- Inner steering inverter kinematics:
  - Driven planet at `-Y_CAD`: `SteeringPlanetAngle = -SteeringAngle` about `+Y_CAD`.
  - Idler planet at `+Y_CAD`: `SteeringIdlerAngle = -SteeringPlanetAngle` about `+Y_CAD`.
  - Output suns/steering shafts: `LeftSteeringShaftAngle = +SteeringAngle/ratio`, `RightSteeringShaftAngle = -SteeringAngle/ratio` about `+X_CAD`.
  - `SteeringThetaSum = LeftSteeringShaftAngle + RightSteeringShaftAngle = 0`.
- Both wheels steer in the same vehicle direction:
  - `LeftKnuckleSteerAngle = +LeftSteeringShaftAngle * LeftSteeringGain`.
  - `RightKnuckleSteerAngle = -RightSteeringShaftAngle * RightSteeringGain`.
  - With default ratio 1 and gains 1: both equal `+SteeringAngle` about `+Z_CAD`.
  - Separate left/right gains are provided to allow future Ackermann differentiation.
- Steering rods are expression-positioned between actual lever and knuckle eye endpoints.

### Gear ratios / assumptions

- Main tilt inverter: rear model `DifferentialPinionRatio = 1.0` retained; equal main gears counter-rotate outputs.
- Inner steering inverter: `InnerDifferentialRatio = 1.0` (equal inner bevel sun/planet scale), `InnerGearInnerRadius = 9 mm`, `InnerGearOuterRadius = 15 mm`, cone height 6 mm, hub radius 8 mm, axial stations ±9..±15 mm and hubs ±15..±19 mm.
- Tooth geometry not modeled; bevel cones/hubs are simplified as in the rear model.

### Packaging decisions

- Inner inverter side gears occupy lateral `|x| = 9..19 mm`, inside the main differential's central cavity (main gears start at `|x| = 27 mm`), preserving the nested arrangement.
- Steering input shaft routed along `-Y_CAD` from the inner driven pinion; its rear end is at `y = -155 mm` local.
- Steering shaft levers point downward (`-Z_CAD`) so the steering rods run below the suspension arms and shock absorbers.
- Steering knuckle arms extend inboard (`+X_CAD` left, `-X_CAD` right) with a 50 mm vertical drop.

## Validation

### Recompute

`doc.recompute()` completes with no invalid/error objects. `Kinematic_Constraints` state is `Up-to-date`.

### Kinematic configurations

Using `Configurations.UsePreset = False` manual angles (or preserved presets) and `Parameters.SteeringAngle`:

| Configuration | Tilt L/R (°) | Susp arm L/R (°) | Steering shaft L/R (°) | Knuckle L/R (°) | Rod L/R (mm) | Shock L (mm) |
|---|---:|---:|---:|---:|---:|---:|
| Neutral | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 368.5 / 368.5 | 260.8 |
| Lean +15° | +15 / -15 | +12 / -12 | 0 / 0 | 0 / 0 | 366.6 / 370.5 | 256.1 |
| Lean -15° | -15 / +15 | -12 / +12 | 0 / 0 | 0 / 0 | 370.5 / 366.6 | 265.5 |
| Lean +30° | +30 / -30 | +24 / -24 | 0 / 0 | 0 / 0 | 364.7 / 372.4 | 251.2 |
| Lean -30° | -30 / +30 | -24 / +24 | 0 / 0 | 0 / 0 | 372.4 / 364.7 | 270.1 |
| Steer +20° | 0 / 0 | 0 / 0 | +20 / -20 | +20 / +20 | 367.4 / 367.4 | 260.8 |
| Steer -20° | 0 / 0 | 0 / 0 | -20 / +20 | -20 / -20 | 367.4 / 367.4 | 260.8 |
| Steer +25° | 0 / 0 | 0 / 0 | +25 / -25 | +25 / +25 | 366.7 / 366.7 | 260.8 |
| Combined (+20° steer, +15° lean, +12/-12° susp) | +15 / -15 | +12 / -12 | +20 / -20 | +20 / +20 | 366.1 / 368.6 | 256.1 |
| Left bump | 0 / 0 | -12 / 0 | 0 / 0 | 0 / 0 | 370.5 / 368.5 | 241.5 |

Checks:

- Tilt outputs remain equal/opposite: `theta_left + theta_right = 0`.
- Steering outputs remain equal/opposite: `SteeringThetaSum = 0`.
- Both wheel rim rotations at ±20° steering are identical: wheel axle/heading rotates together (`(1,0,0)` neutral to `(0.94, ±0.34, 0)`), i.e., both wheels steer the same direction.
- Steering input rotation does not change tilt outputs (`LeftArmAngle/RightArmAngle` stay at lean values); lean/suspension inputs do not change steering shaft angles.
- Shock lengths change with lean/suspension as in the rear model.
- Nested shafts rotate independently: steering shaft angles change while hollow tilt output angles remain independent; geometry has full bore clearance.

### Interference checks

Pairwise solid intersection checks were run for neutral, ±20°/±25° steering, ±15°/±30° lean, independent suspension travel, and combined configurations over the new steering components.

Results:

- No new unintended interference between the steering shafts/inner inverter/knuckles/rods and the rear-derived suspension components outside the steering rod end joints.
- Intentional/expected contacts excluded from the new-interference count:
  - Steering rod ends inside the shaft-end lever eye and knuckle steering eye (pin-joint connection regions).
  - Rear-model baseline assembly contacts preserved unchanged: frame/bearing posts, frame/differential housing, housing/carrier, pivot shafts inside lean-control arm hubs, rim/tire intersections of the revolved tire profile inside the rim envelope.
- Wheel steering clearance to the rear-derived shock absorbers was achieved by the provisional outboard wheel offset increase (`WheelCarrierLateralOffset = 255 mm`); at ±20° and ±25° steering no tire/shock overlap remained.
- At ±25° steering the knuckle spindle cleared the arm-boss bore (bore radius 25 mm).

### Screenshots

Updated actual FreeCAD screenshots in `media/005-front-suspension/`:

- `neutral-position.png` — neutral preset
- `lean-positive.png` — preset B (+15° lean, +12/-12° suspension arms)
- `lean-negative.png` — preset D (-15° lean, -12/+12° suspension arms)
- `steering-left.png` — +20° steering, neutral lean/suspension
- `steering-right.png` — -20° steering, neutral lean/suspension
- `combined-motion.png` — +20° steering with +15° lean preset
- `nested-shafts-detail.png` — isolated main differential outputs with nested steering input shaft, idler, inner sun gears and steering output shafts with end levers (housing/frame/suspension hidden)

Animation: `media/005-front-suspension/front-suspension-animation.mp4` (25.0 s, 20 fps, 800×600) demonstrates transitions through neutral, tilt left, tilt-left + steer left, left-wheel bump, right-wheel pothole, transition to steer right while tilted left, right-wheel bump, left-wheel pothole, tilt right + steer right, right-wheel bump and left-wheel pothole while tilted right, then return to straight/vertical.

## Known Limitations

1. **Steering link closure is approximate**: steering rods are expression-oriented rods between actual attachment endpoints; rod length varies slightly (e.g., 368.5 mm neutral, 366.7–367.4 mm near ±25° steering, 364.7–372.4 mm at ±30° lean). Rigid four-bar closure, Ackermann synthesis and bump-steer optimization are deferred.
2. **Simplified gears**: inner and main bevel gears are cones/hubs without tooth geometry; tooth contact/backlash/ratios are kinematic expressions, not geometric meshing.
3. **Simplified steering pivot**: knuckle turns about an explicit vertical kingpin axis (`+Z_CAD`) at the arm wheel-end; the vertical kingpin/spindle clearance in the arm boss bore is checked geometrically for the tested steering range, but detailed bearing/ball-joint design is not modeled.
4. **Provisional front packaging**: front track/outboard wheel offset was increased relative to the rear model (TrackWidth 1410 mm, WheelXOffset 705 mm, WheelCarrierLateralOffset 255 mm) to fit steering wheel sweep beside the rear-derived shocks. This should be revisited in final packaging.
5. **Inherited rear-model limitations**: detailed springs/dampers dynamics, bearing/seal design, strength/fatigue analysis and manufacturing details remain out of scope.
6. **Steering input location**: inner inverter input shaft runs along `-Y_CAD` at differential-centre height with a steering input wheel at its rear end; final steering column layout is not defined.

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
