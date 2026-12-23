# Task: Correct TILTO Rear Suspension Kinematic Architecture

You are working on an existing FreeCAD document containing the TILTO rear suspension assembly.

Your task is to correct the existing model according to the updated engineering description below.

IMPORTANT: Do not rebuild the assembly from scratch. Inspect the existing model, preserve its structure, dimensions, parameters, differential mechanism, and previously implemented kinematic relationships wherever possible.

The current model contains an incorrect shock absorber mounting architecture that must be fixed.

## 1. Fundamental architectural correction

There are TWO DIFFERENT mechanical arms on each side of the rear suspension:

A. Suspension arm (Рычаг подвески).

B. Lean-control arm (Рычаг управления наклоном).

These are separate components with separate mechanical functions.

They share a common rotational axis but MUST NOT be rigidly connected to each other.

### Suspension arm

The suspension arm:
- Supports the wheel assembly.
- Rotates freely around the lean-control arm pivot shaft.
- Is mounted concentrically around the lean-control arm pivot axis using an appropriate bearing/bushing arrangement.
- Has its own angular degree of freedom relative to the vehicle frame.
- Carries the lower shock absorber mounting point, located closer to the wheel.

### Lean-control arm

The lean-control arm:
- Rotates around the same geometrical pivot axis.
- Is mechanically connected to the differential-based counter-rotation mechanism.
- Receives its rotational input from the differential mechanism.
- Has an extended distal end that serves as the upper shock absorber mounting point.
- Does NOT directly carry the wheel.

The lean-control arm and suspension arm must be represented as separate solids and separate assembly components.

Their only common mechanical connection is the coaxial rotational support arrangement.

## 2. Correct shock absorber arrangement

This is the most important correction.

The shock absorber is mounted BETWEEN the two arms.

Its mounting points are:

LOWER MOUNT:
- Connected to the suspension arm.
- Located closer to the wheel.
- Moves together with the suspension arm.

UPPER MOUNT:
- Connected to the distal end of the lean-control arm.
- Moves together with the lean-control arm.

The shock absorber must NOT be attached to the vehicle frame.

The shock absorber must NOT be attached to an artificial protrusion on the suspension arm.

The shock absorber must NOT be a rigid structural connection between the suspension arm and frame.

It is a telescopic spring-damper assembly connecting the suspension arm to the lean-control arm.

## 3. Mechanical operating principle

The mechanism operates as follows:

1. The differential mechanism rotates the lean-control arms in opposite directions.
2. The distal ends of the lean-control arms move accordingly.
3. The upper shock absorber mounting points move together with the lean-control arms.
4. The shock absorbers transmit forces to the suspension arms through their lower mounting points.
5. The suspension arms consequently rotate around their common pivot axes.
6. The wheel assemblies follow the resulting suspension movement.

The shock absorbers perform TWO functions:

- Transmit mechanical force from the lean-control arms to the suspension arms.
- Isolate and damp external shocks caused by road irregularities, preventing excessive impact loads from propagating into the differential-based lean-control mechanism.

This force transmission and damping arrangement is a fundamental feature of the TILTO suspension concept.

## 4. Kinematic constraints

Preserve the existing differential-based counter-rotation mechanism.

Its relationship remains:

    theta_lean_left + theta_lean_right = 0

The differential controls ONLY the lean-control arms.

It must NOT directly constrain the suspension arms to the same angular positions.

The suspension arms must retain independent rotational freedom around their respective pivot axes.

The shock absorbers connect the two mechanical systems through variable-length spring-damper elements.

IMPORTANT:

Do not introduce a rigid kinematic constraint between the suspension arm and lean-control arm.

Do not force their angular positions to be identical.

Do not lock the suspension arm rotation to the differential output.

The actual relative angular position of the two arms is determined by the mechanical forces, spring characteristics, damping, external wheel loads, and geometry.

### 4.1 Coordinate frame, rotation signs, and operating envelope

Use the following conventions consistently in the model and documentation:

- **Vehicle frame (`AGENTS.md`):** right-handed Cartesian vehicle coordinates with `X_V` longitudinal positive forward, `Y_V` transverse positive toward vehicle left, `Z_V` vertical positive upward.
- **Rear-suspension CAD local frame:** the rear-suspension FreeCAD document and its parameter/expression coordinates use a right-handed local frame with origin on the nominal ground datum under the differential centre: `+X_CAD` lateral right, `+Y_CAD` longitudinal forward, `+Z_CAD` vertical up. Mapping: `X_V = +Y_CAD`, `Y_V = −X_CAD`, `Z_V = +Z_CAD`; inverse `X_CAD = −Y_V`, `Y_CAD = +X_V`, `Z_CAD = +Z_V`. Dimensions are in millimetres and angles in degrees unless stated otherwise.
- **Common pivot axis:** the rear arm pivot axis is parallel to local `+X_CAD` at `y_CAD = 0`, `z_CAD = AxleHeight = 225 mm` (neutral wheel-centre height). Both left/right suspension-arm hubs and lean-control-arm hubs are centred at `x_CAD = −450 mm` / `+450 mm` on this common axis. The fixed frame carries shaft support bearings on this same axis at `x_CAD = ±300 mm` (inboard of the arm hubs); these are shaft supports, not additional arm pivot centres. Any lateral shock-clevis offset (baseline `ShockLateralOffset = 57 mm`) is applied only to the shock clevis/mount geometry and outboard fork, not to the arm hubs.
- **Positive rotation:** right-hand rule about local `+X_CAD` (vehicle right, `−Y_V`). Because the arms extend rearward in the neutral position (`−Y_CAD`), a positive rotation moves the wheel/distal end downward (`−Z_CAD`).
- **Lean-control arms:** `LeftLeanControlAngle = +LeanAngle`, `RightLeanControlAngle = −LeanAngle`, with the differential constraint `theta_lean_left + theta_lean_right = 0`. Positive `LeanAngle` is a left-lean configuration (left side/wheel end down, right side/wheel end up).
- **Suspension arms:** independent angles `LeftSuspensionArmAngle` and `RightSuspensionArmAngle`. Positive suspension-arm angle moves the wheel centre downward relative to the frame (droop/rebound); negative moves it upward (bump/compression). Wheel-centre height is `z = AxleHeight − SuspensionArmLength·sin(phi)`.
- **Relative arm angle:** `delta = phi_suspension − theta_lean_control`, positive in the same right-hand sense about `+X`. Shock length is a function of this relative angle and the fixed mount geometry.
- **Lean limit:** baseline `MaxLeanAngle = ±30°` (`|LeanAngle| ≤ 30°`), with configurations at 0°, ±15°, and ±30°.
- **Suspension-arm limits:** baseline bump limit `−30°` (wheel up) and droop limit `+30°` (wheel down) relative to neutral. The validated operating envelope is `|LeanAngle| ≤ 30°`, `|SuspensionArmAngle| ≤ 30°`, and `|relative arm angle| ≤ 30°`, with shock length remaining within 250–350 mm. Existing presets use up to ±24° suspension-arm angle at ±30° lean and ±12° in road-irregularity cases. Operation outside this envelope requires rechecking geometric clearance, shock travel, and bump-stop engagement.
- **Differential vs suspension:** the differential constraint applies only to the lean-control arms. The two suspension arms retain independent bump/droop freedom and are not locked to the lean-control angles.

### 4.2 Shock absorber baseline parameters and force law

For reproducibility, use the following baseline telescopic spring-damper specification (all values editable in the `Parameters` group):

| Parameter | Baseline | Units | Meaning |
|---|---:|---|---|
| `ShockSpringStiffness` | 80 | N/mm (80,000 N/m) | Linear spring rate in compression/extension |
| `ShockDampingCoefficient` | 6 | N·s/mm (6,000 N·s/m) | Symmetric linear damping coefficient (compression and rebound) |
| `ShockAbsorberFreeLength` | 350 | mm | Zero-force spring free length; baseline equals extended length |
| `ShockSpringPreload` | 0 | N | Spring preload force at free length |
| `ShockAbsorberExtendedLength` | 350 | mm | Maximum allowed extended length / rebound hard stop |
| `ShockAbsorberMinimumLength` | 250 | mm | Minimum allowed compressed length / compression hard stop |
| `ShockMaxCompression` | 100 | mm | Derived maximum compressive stroke (`extended − minimum`) |
| `ShockBumpStopStartLength` | 260 | mm | Shock length at which auxiliary bump stop engages (10 mm before hard stop) |
| `ShockBumpStopStiffness` | 500 | N/mm (500,000 N/m) | Additional linear bump-stop rate after engagement |

Baseline force law for shock length `L` (within the hard limits `250 mm ≤ L ≤ 350 mm`):

```text
Spring force:       F_s = k_spring·(L_free − L) + F_preload
Bump-stop force:    F_b = k_bump·max(0, L_bump_start − L)   (active when L < 260 mm)
Damper force:       F_d = c·v_rel                          (opposes relative axial velocity; symmetric)
Total axial force:  F_shock = F_s + F_b + F_d
```

Hard stop behaviour: a compression hard stop prevents `L < 250 mm`; an extension/rebound hard stop prevents `L > 350 mm`. The bump stop engages progressively at `L ≤ 260 mm`; beyond the validated envelope or outside 250–350 mm the model should flag a limit violation. In the CAD model, spring and bump-stop static forces are computed from geometry; damper force requires relative velocity and is not simulated without a dynamic model.

For the CAD model, represent the shock absorbers as telescopic assemblies with:
- Two articulated mounting points.
- Variable length.
- Configurable spring stiffness, damping coefficient, preload/free length, compression/extension limits, and bump-stop parameters as specified above.

If FreeCAD's available assembly tools cannot simulate compliant mechanical behavior, implement the correct mechanical topology and document the limitation.

## 5. Required component structure

Update the existing document tree to reflect the corrected architecture.

Expected structure:

TILTO_Rear_Suspension
    Parameters
    Frame
    Differential
    Left_Assembly
        Lean_Control_Arm
        Suspension_Arm
        Pivot_Shaft
        Bearing_Support
        Wheel_Carrier
        Wheel
        Shock_Absorber
            Upper_Mount
            Lower_Mount
            Cylinder
            Piston_Rod
    Right_Assembly
        Lean_Control_Arm
        Suspension_Arm
        Pivot_Shaft
        Bearing_Support
        Wheel_Carrier
        Wheel
        Shock_Absorber
            Upper_Mount
            Lower_Mount
            Cylinder
            Piston_Rod
    Kinematic_Constraints
    Configurations
    Reference_Geometry

Adapt the actual structure to the existing document rather than duplicating objects unnecessarily.

## 6. Geometrical requirements

Preserve the existing overall suspension dimensions where possible.

Make sure:

- Both arms have a common geometrical pivot axis.
- Both arms can rotate independently around that axis.
- The suspension arm extends toward the wheel.
- The lean-control arm has a distal extension for the upper shock absorber mount.
- The lower shock absorber mount is located on the suspension arm, closer to the wheel.
- The shock absorber is positioned between the two arms.
- There is sufficient clearance throughout the operating range.

Use appropriate coaxial bearing/bushing geometry to represent the independent rotational connection.

Do not create a rigid connection between the two arms just because they share an axis.

## 7. Validation

After modifying the model, verify:

1. Differential outputs still rotate in opposite directions.
2. Differential outputs drive the lean-control arms.
3. Suspension arms remain independent rotational components.
4. Shock absorbers connect the correct two components.
5. No shock absorber is attached to the vehicle frame.
6. Shock absorber length changes when the relative angular position of the two arms changes.
7. No obvious interference occurs throughout the operating range.
8. The wheel assemblies remain connected to their suspension arms.

Demonstrate the mechanism in several configurations.

At minimum:
- Neutral position.
- Positive lean-control angle.
- Negative lean-control angle.
- A configuration where the suspension arm is displaced relative to the lean-control arm, simulating a road irregularity.

## 8. Engineering report

After completing the modifications, provide a concise report describing:

- What was wrong with the previous model.
- What components were modified.
- How the suspension arm and lean-control arm are mechanically connected.
- How the shock absorber transmits force between them.
- How road irregularities are isolated from the differential mechanism.
- Which degrees of freedom are implemented.
- Which aspects still require dynamic simulation.

## 9. Execution requirements

Use the existing FreeCAD MCP connection.

First inspect the currently open document and identify the existing components and constraints.

Modify the existing document incrementally.

Recompute and validate after each major modification.

Save the corrected model, preserving the original file as a backup.

Do not stop after describing the changes.

Actually modify the FreeCAD model and provide the resulting native FCStd file and screenshots.

Engineering correctness takes priority over visual appearance.
