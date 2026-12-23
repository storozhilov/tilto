# TILTO Rear Suspension — Corrected Architecture Report

Model file: `src/suspension/rear/TILTO_Rear_Suspension.FCStd`  
Original model backup: `backups/TILTO_Rear_Suspension_ORIGINAL_BACKUP.FCStd`

## 1. What was wrong with the previous model

The previous model had one combined arm per side (`Left_Lean_Arm` / `Right_Lean_Arm`) that served simultaneously as the lean-control arm and the wheel-supporting suspension arm. That single arm was directly driven by the differential output shaft and carried the wheel carrier, wheel, and the upper shock mounting bracket. The shock absorbers were mounted between the frame lower brackets and the upper brackets on that single arm.

Consequences of that architecture:

- The differential output constrained the same arm that carried the wheel.
- There was no independent suspension-arm rotational degree of freedom relative to the lean-control arm.
- The shock absorbers were attached to the vehicle frame at their lower ends, not to a suspension arm.
- The shock absorbers did not connect the lean-control system to the wheel-supporting suspension system.
- Road loads could not be isolated from the differential-based lean-control mechanism through a compliant shock absorber path.

## 2. Components modified

Modified incrementally in the existing document; the differential mechanism, frame main structure, wheels, carriers, rims, and overall dimensions were preserved.

- **Frame**
  - Removed the obsolete frame-mounted lower shock brackets `Frame_Shock_Bracket_Left` / `Frame_Shock_Bracket_Right`.
  - Kept `Frame_Main_Structure`, `Frame_Pivot_Bearing_Left` and `Frame_Pivot_Bearing_Right`.
- **Differential** (preserved)
  - `Differential_Housing`, `Differential_Carrier`, `Diff_SideGear_Left`, `Diff_SideGear_Right`, `Diff_Pinion_Top`, `Diff_Pinion_Bottom`.
  - The differential still drives only the lean-control arms through the pivot shafts.
- **Per-side suspension components**
  - **Suspension_Arm** — adapted from the existing `Left_Lean_Arm` / `Right_Lean_Arm` bodies rather than rebuilt from scratch. The arm beam, hub, and wheel-end boss were retained. The hub was bored concentrically, and a compact lower shock clevis/ mounting bracket was added near the wheel end. Internal body names remain `Left_Lean_Arm` / `Right_Lean_Arm` for continuity; labels are `Left_Suspension_Arm` / `Right_Suspension_Arm`.
  - **Lean_Control_Arm** — new separate bodies (`Left_Lean_Control_Arm`, `Right_Lean_Control_Arm`). Each has a hub centred on the common pivot station `x_CAD = ±450 mm`; the hub is a coaxial sleeve passing through the suspension-arm hub/bearing and extending outboard to the fork/side plates. The parallel side plates end in a distal clevis carrying the upper shock mount, offset outboard by `ShockLateralOffset = 57 mm` (shock plane `x_CAD = ±507 mm`). It does not carry the wheel.
  - **Bearing_Support** — new coaxial bushing sleeve bodies (`Left_Bearing_Support`, `Right_Bearing_Support`) fitted between the lean-control arm hub OD and the suspension-arm hub bore.
  - **Pivot_Shaft** — retained and sized to pass through the suspension-arm hub/bearing support and into the lean-control arm hub sleeve centred at `x_CAD = ±450 mm`. It is keyed/attached to the lean-control arm and differential side gear.
  - **Wheel_Carrier, Wheel, Wheel_Rim** — retained; their placement expressions now follow the independent suspension-arm angle instead of the lean-control angle.
  - **Shock_Absorber** — retained as a telescopic barrel + rod body per side, with feature labels `Upper_Mount`, `Lower_Mount`, `Cylinder`, `Piston_Rod`. Both mounting eyes now connect to the two arms, not to the frame.
  - Removed the obsolete `Left_Shock_Upper_Bracket` / `Right_Shock_Upper_Bracket` bodies from the old single-arm architecture.
- **Parameters**
  - Preserved primary dimensions: track width, wheel diameter/width, arm length, pivot spacing, maximum lean angle, shock extended/minimum lengths, frame/differential parameters.
  - Changed shock mount coordinates to local arm coordinates:
    - Lower mount on suspension arm: `ShockLowerMountY = -250 mm`, `ShockLowerMountZ = +20 mm` in the suspension-arm pivot frame, near the wheel end.
    - Upper mount on lean-control arm: `ShockUpperMountY = +50 mm`, `ShockUpperMountZ = +80 mm` in the lean-control-arm pivot frame.
    - `ShockLateralOffset = 57 mm` applied only to the shock clevises/mount geometry and outboard fork; both arm hubs remain centred at the common pivot stations `x_CAD = ±450 mm`.
  - Added `LeftSuspensionArmAngle` and `RightSuspensionArmAngle` as independent suspension-arm angle parameters (driven from `Configurations`).
  - Added `ShockSpringStiffness = 80` (numeric N/mm) and `ShockDampingCoefficient = 6` (numeric N·s/mm).
  - Added bearing/lean-arm geometry parameters (`ArmHubBoreRadius`, `BearingOuterRadius`, `BearingInnerRadius`, `BearingEndInset`, `LeanArmHubRadius`, `LeanArmHubLength`, `LeanArmPlateWidth`, `LeanArmDistalExtension`, etc.).
  - Extended `DiffShaftLength` to reach the outboard end of the lean-control arm hub sleeve (hub centred at `x_CAD = ±450 mm`).
  - Removed obsolete old frame/upper shock-bracket parameters that no longer belong to the corrected load path.
- **Kinematic_Constraints**
  - Preserved the differential constraint `LeftArmAngle + RightArmAngle = 0`.
  - Added explicit lean-control and independent suspension-arm angle properties, relative arm angle properties, shock compression, and a static spring-force estimate.
  - Updated shock length and orientation expressions to use the new lower/upper arm mount positions.
  - Retained/updated validation flags.
- **Configurations**
  - Preserved configurations A–E with the previous lean angle presets and added suspension-arm follow angles.
  - Added configuration F (left road irregularity/bump) and G (right road irregularity/droop) where suspension arms are displaced independently relative to the lean-control arms.
  - Manual mode now has independent `ManualLeanAngle`, `ManualLeftSuspensionAngle`, and `ManualRightSuspensionAngle`.

## 3. Mechanical connection between suspension arm and lean-control arm

Both arms share the same geometrical lateral pivot axis at each side (`x = ±450 mm`, `y = 0`, `z = AxleHeight = 225 mm` in neutral).

The actual connection arrangement is:

```text
Differential side gear
    -> pivot shaft (differential output / lean-control input)
        -> lean-control arm hub sleeve centred at x_CAD = ±450 mm (keyed to shaft)
        -> radial running clearance around lean-control hub OD
        -> bearing sleeve (rotates with suspension arm)
        -> suspension-arm hub bore (rotates with suspension arm)
        -> suspension arm / wheel carrier / wheel
```

- The suspension-arm hub is annular and concentrically supports a separate bearing/bushing sleeve (`Bearing_Support`).
- The bearing sleeve outer radius matches the suspension-arm hub bore radius (24 mm).
- The lean-control arm hub is a coaxial sleeve of radius `LeanArmHubRadius = 20 mm` and length `LeanArmHubLength = 90 mm`, centred at `x_CAD = ±450 mm`. It passes through the bearing sleeve and suspension-arm hub bore; the bearing sleeve inner radius is `LeanArmHubRadius + BearingRadialClearance = 20.5 mm`, giving 0.5 mm radial running clearance around the lean-control hub.
- Both suspension-arm and lean-control-arm hubs therefore share the same pivot stations `x_CAD = ±450 mm` and are not separated axially. The 57 mm shock lateral offset is applied only outboard of the hub: the lean-control arm's side plates/fork and upper shock clevis are placed on the `x_CAD = ±507 mm` shock plane, while the lower shock clevis on the suspension arm is also at `x_CAD = ±507 mm`.
- The suspension arm is free to rotate independently about the same axis as the lean-control arm.
- The two arms are separate solids and are not rigidly joined. There is no expression or geometric joint locking `SuspensionArmAngle` to the lean-control angle.

## 4. How the shock absorber transmits force

Each shock absorber is a telescopic spring-damper element mounted **between the two arms**:

- **Lower mount** is on the suspension arm, outboard near the wheel end. The suspension arm has an integral clevis near the wheel; the lower shock eye is carried on the clevis pin.
- **Upper mount** is on the distal fork/clevis of the lean-control arm. The upper shock eye is carried on the lean-control arm clevis pin.
- The shock body is oriented from the lower mount to the upper mount. Its length and orientation are computed from the two arm angles by expressions:

```text
Lower mount world position = R_x(SuspensionArmAngle) * local_lower_mount
Upper mount world position = R_x(LeanControlAngle)    * local_upper_mount
ShockLength = distance(LowerWorld, UpperWorld)
ShockAngle  = atan2(-DeltaY, DeltaZ)
```

When the differential rotates the lean-control arms in opposite directions, the distal upper shock mounts move. Because the suspension arms are not rigidly tied to the lean-control arms, the change in mount-to-mount distance compresses or extends the shock. The resulting spring/damper force reacts against the suspension arm lower mount, transferring force to the suspension arm and rotating the wheel assembly.

No frame bracket is in this force path. The frame supports the pivot shaft bearings and differential housing, but the shock absorber is not attached to the frame.

The model stores `ShockSpringStiffness` and `ShockDampingCoefficient` and computes a static spring-force estimate:

```text
Compression = ShockAbsorberExtendedLength - ShockLength
Static spring force estimate = ShockSpringStiffness * Compression
```

Damping force is not computed because it requires relative velocity; the damping coefficient is stored for a future dynamic model.

## 5. How road irregularities are isolated from the differential

The shock absorber is the only compliant force-transmission element between the wheel/suspension-arm side and the differential-driven lean-control side.

- A road input moves the wheel and suspension arm about the common pivot axis.
- The suspension arm rotates relative to the lean-control arm; this changes shock length independently of the differential output angle.
- The shock spring/damper absorbs and dissipates the relative motion and force before it reaches the lean-control arm.
- Because the suspension arm has its own rotational degree of freedom and is not locked to the differential output, shock/road impacts do not directly impose the same angular motion on the differential-based lean-control mechanism.
- The differential still imposes `theta_lean_left + theta_lean_right = 0` on the lean-control arms only.

## 6. Implemented degrees of freedom

- **Differential lean-control DOF:** 1 independent input (`Parameters.LeanAngle`, clamped by `MaxLeanAngle`) drives:
  - `LeftLeanControlAngle = +LeanAngle`
  - `RightLeanControlAngle = -LeanAngle`
  - `theta_left + theta_right = 0`
- **Left suspension-arm DOF:** `LeftSuspensionArmAngle`, independent.
- **Right suspension-arm DOF:** `RightSuspensionArmAngle`, independent.
- **Shock absorbers:** telescopic dependent elements. Their lengths/orientations follow the independent arm positions. They do not add a rigid kinematic constraint in the CAD model.
- **Wheel spin / rolling:** not modelled (wheel/carrier treated as following the suspension arm; rear steering absent).

The CAD model is a parametric kinematic/geometry model, not a dynamic multibody simulation. In reality the relative suspension-arm angle is determined by spring/damper forces, wheel loads and dynamics; in this CAD model the two suspension-arm angles are independently settable inputs, and the shock geometry responds to them.

## 7. Configurations

`Configurations.SelectedConfig` with `UsePreset = True`:

| Config | Description | Lean-control angle | Left suspension angle | Right suspension angle | Left shock (mm) | Right shock (mm) |
|---:|---|---:|---:|---:|---:|---:|
| 1 | A Neutral | 0° | 0° | 0° | 305.94 | 305.94 |
| 2 | B Positive lean 15° | +15° | +12° | −12° | 302.28 | 309.46 |
| 3 | C Max positive lean 30° | +30° | +24° | −24° | 298.48 | 312.84 |
| 4 | D Negative lean 15° | −15° | −12° | +12° | 309.46 | 302.28 |
| 5 | E Max negative lean 30° | −30° | −24° | +24° | 312.84 | 298.48 |
| 6 | F Road irregularity, left bump (wheel up) | 0° | −12° | 0° | 290.50 | 305.94 |
| 7 | G Road irregularity, right droop (wheel down) | 0° | 0° | +12° | 305.94 | 319.15 |

All listed configurations satisfy:

- Left/right lean-control angles opposite; `ConstraintThetaSum = 0`.
- Suspension arm angles are independent preset values, not forced equal to the lean-control angles.
- Shock lengths remain within 250–350 mm.
- Shock upper-eye centres coincide with the lean-control arm clevis pins and lower-eye centres coincide with the suspension-arm clevis pins (alignment residual below 1e-4 mm).
- No unintended solid intersections in the checked moving/fixed and moving/moving component pairs at configurations A–G.

### Validated operating envelope and shock travel

With the chosen mount geometry, shock length depends on the relative arm angle between the suspension arm and lean-control arm. Over the validated envelope `|LeanAngle| <= 30°`, `|SuspensionArmAngle| <= 30°`, and `|relative arm angle| <= 30°`, the shock length remains approximately **264–334 mm**, inside the 250–350 mm limits. At large out-of-envelope combinations (e.g., relative angles beyond about ±30° or suspension-arm rotation beyond ±45°), the tire/arm can approach the frame or the shock can approach the lean-control arm hub. The shock length and geometric checks should be re-run if the mounting coordinates or travel limits are changed.

## 8. What still requires dynamic simulation

The corrected CAD model implements the correct load topology and independent DOFs, but the following need a multibody/dynamic model or test validation:

- Actual time response of suspension arms under road inputs, including spring force, damping force (`c * relative velocity`), shock preload/free length, bump stops, and gas/oil behavior.
- Coupled motion where shock forces determine the instantaneous suspension-arm angles from wheel loads and lean-control actuator torque.
- Loads transmitted into the differential mechanism, pivot shafts, bearing supports, clevis pins, and frame bearings.
- Compliance/deflection of arms, bearings, brackets and shafts (all bodies are treated as rigid in the CAD geometry).
- Friction, bearing clearance, manufacturing tolerances, and contact/impact behavior.
- Wheel spin, tire contact patch forces, and ground-plane contact; the frame-referenced model allows wheel centres to move above/below the nominal ground datum as the mechanism articulates.

## 9. Screenshots

Updated screenshots are in `screenshots/001-rear-suspension/`:

- `01_neutral.png` — neutral configuration
- `02_positive_lean_control_15.png` — positive lean-control angle +15°
- `03_negative_lean_control_15.png` — negative lean-control angle −15°
- `04_max_positive_lean_30.png` — maximum positive lean +30°
- `05_max_negative_lean_30.png` — maximum negative lean −30°
- `06_road_irregularity_left_bump.png` — left suspension arm displaced relative to lean-control arm
- `07_road_irregularity_right_droop.png` — right suspension arm displaced relative to lean-control arm
- `08_overall_rear_view.png` — rear elevated overview
- `09_shock_between_arms_closeup.png` — isolated left shock absorber between suspension arm and lean-control arm
- `10_differential_closeup.png` — isolated differential mechanism

Color key: frame grey; suspension arms red (left) / blue (right); lean-control arms magenta (left) / teal (right); bearing supports steel grey; shock absorbers orange; tires charcoal; rims light alloy; differential housing dark blue-grey; side gears gold; pinions copper.

## 10. Review clarifications: conventions and shock absorber baseline

### Coordinate frame and angle conventions

- Vehicle frame (`AGENTS.md`): right-handed; `X_V` longitudinal positive forward, `Y_V` transverse positive left, `Z_V` vertical up.
- Rear-suspension CAD local model frame: origin on nominal ground under differential centre; `+X_CAD` lateral right, `+Y_CAD` longitudinal forward, `+Z_CAD` vertical up. Mapping: `X_V = +Y_CAD`, `Y_V = −X_CAD`, `Z_V = +Z_CAD` (inverse: `X_CAD = −Y_V`, `Y_CAD = +X_V`, `Z_CAD = +Z_V`).
- Pivot axis is one common lateral axis parallel to local `+X_CAD` at `y_CAD = 0`, `z_CAD = AxleHeight = 225 mm`; left/right arm pivot centres at `x_CAD = −450 / +450 mm`. Frame shaft support bearings at `x_CAD = ±300 mm` support the same pivot shaft inboard of the arm hubs and do not define additional pivots.
- Positive rotations follow the right-hand rule about local `+X_CAD` (vehicle right, `−Y_V`). Because arms extend rearward (`−Y_CAD`) at neutral, a positive arm angle moves the wheel/distal end downward. Positive `LeanAngle` is a left-lean configuration (`LeftLeanControlAngle = +LeanAngle`, `RightLeanControlAngle = −LeanAngle`).
- Suspension arm positive angle lowers the wheel centre (droop/rebound); negative raises it (bump/compression): `z_wheel = AxleHeight − SuspensionArmLength·sin(phi)`.
- Relative angle `delta = phi_suspension − theta_lean_control`. Validated operating envelope: `|LeanAngle| <= 30°`, `|SuspensionArmAngle| <= 30°` (bump limit −30°, droop limit +30°), `|relative arm angle| <= 30°`, shock length 250–350 mm. Presets use up to ±24° suspension angle at ±30° lean and ±12° for road irregularities.

### Shock absorber baseline (model `Parameters` group)

| Parameter | Baseline | Units |
|---|---:|---|
| `ShockSpringStiffness` | 80 | N/mm (80,000 N/m) |
| `ShockDampingCoefficient` | 6 | N·s/mm (6,000 N·s/m), symmetric compression/rebound |
| `ShockAbsorberFreeLength` | 350 | mm (zero-force spring length) |
| `ShockSpringPreload` | 0 | N at free length |
| `ShockAbsorberExtendedLength` | 350 | mm (rebound hard stop) |
| `ShockAbsorberMinimumLength` | 250 | mm (compression hard stop) |
| `ShockMaxCompression` | 100 | mm (derived: extended − minimum) |
| `ShockBumpStopStartLength` | 260 | mm (bump stop engages 10 mm before hard stop) |
| `ShockBumpStopStiffness` | 500 | N/mm additional linear bump-stop rate |

Static force law implemented in `Kinematic_Constraints`: `F_spring = preload + k·(free_length − L) + k_bump·max(0, bump_start − L)`; `Left/RightShockBumpStopEngaged` flags engagement (`L <= 260 mm`); `Left/RightShockWithinLimits` enforces 250–350 mm. Damper force `F_d = c·v_rel` is defined by the baseline but not computed without relative velocity in this kinematic CAD model.
