# Task 005 — Front Suspension: Kinematic Architecture

## 1. Objective

Develop the first kinematic CAD model of the TILTO front suspension.

The primary objective is to demonstrate the mechanical feasibility of the front suspension architecture, including:

- Tilting front wheels.
- Independent left/right wheel suspension.
- Steering of both front wheels.
- Mechanical transmission of steering input through the tilt-control mechanism.
- Independent operation of steering and tilt-control systems.

The result must be an actual parametric FreeCAD assembly with meaningful mechanical relationships, not merely a visual concept.

This task is intended to establish the front suspension architecture. Detailed engineering design, strength calculations and manufacturing preparation are explicitly out of scope.

## 2. Background and Architectural Concept

TILTO is a multi-wheel tilting vehicle.

Both front wheels tilt together with the vehicle chassis. The exact relationship between chassis lean angle and front wheel lean angle is not yet established and must remain configurable.

The front suspension uses a mechanical architecture with two nested differential-based motion inverters.

### 2.1. Front Suspension Arms

The front suspension consists of left and right suspension arms.

Each arm terminates in a steering knuckle.

The steering knuckle has:
- A wheel axle on its outer side.
- A steering linkage attachment point on its inner side.
- A mechanical connection allowing the wheel to rotate around its axle.
- A steering degree of freedom allowing the wheel to change its heading.

The steering linkage connects each knuckle to the steering-control mechanism.

The wheels must tilt together with the chassis and the associated suspension architecture.

### 2.2. Main Tilt-Control Inverter

The main tilt-control inverter is a modified differential mechanism.

Its architecture:

- Differential housing fixed relative to the vehicle frame.
- Differential carrier rigidly fixed to the housing.
- Two sun gears.
- Planet gears (differential pinions).
- One planet gear receives the control input.

The control input is supplied by:
- An electric motor, if active tilt control is implemented.
- An external mechanical input or a passive configuration, if active control is not used.

The sun gears provide the output rotations for the left and right tilt-control mechanisms.

For equal sun gears and a fixed carrier, the intended relationship is equal-magnitude counter-rotation:

`theta_left + theta_right = 0`

Do not confuse this mechanism with a conventional drivetrain differential.

It is a mechanical motion inverter.

### 2.3. Nested Steering Inverter

A smaller differential-based motion inverter is located inside the main tilt-control inverter.

Its purpose is to transmit steering input independently of the tilt-control mechanism.

Its architecture:

- A steering shaft connected to the steering wheel.
- A steering shaft extension passing through the hollow tilt-control shaft.
- A small differential-based steering inverter.
- A fixed differential carrier.
- Sun gears and planet gears.
- One planet gear receiving steering input through its rotational axis.

The steering input is transmitted from the steering wheel to the axis of one planet gear.

The steering inverter outputs are connected to the steering-control linkage.

The nested arrangement must preserve independent rotation of:

1. The tilt-control shaft.
2. The steering shaft passing through it.

The steering shaft must not be rigidly coupled to the hollow tilt-control shaft.

Both systems must remain independently operable.

## 3. Coordinate System

Use the coordinate system defined in AGENTS.md:

- X: longitudinal axis, positive forward.
- Y: transverse axis, positive toward the left side.
- Z: vertical axis, positive upward.

The vehicle coordinate system is the primary reference for vehicle-level interpretation. The front suspension CAD model uses the rear-model local CAD frame (`+X_CAD` lateral right, `+Y_CAD` forward, `+Z_CAD` up) and is turned back-to-front relative to the initial rear-copied layout: front wheels are ahead at `+Y_CAD`, the frame upper beam is behind at `-Y_CAD`, and Left/Right component labels and expressions are swapped accordingly. See `specs/architecture/front-suspension-kinematics.md`.

Use consistent local coordinate systems for rotating assemblies.

All dimensions must be expressed in millimetres.

All user-facing angular parameters must use degrees.

Document rotational axis directions and positive rotation conventions.

## 4. Required CAD Components

Create the front suspension assembly using logically separated FreeCAD objects.

Suggested hierarchy:

```text
FrontSuspension
│
├── ReferenceGeometry
│   ├── VehicleCoordinateSystem
│   ├── FrontAxleReference
│   └── ChassisReference
│
├── TiltMechanism
│   ├── TiltHousing
│   ├── TiltCarrier
│   ├── TiltPlanetGears
│   ├── TiltSunGears
│   ├── LeftTiltShaft
│   └── RightTiltShaft
│
├── SteeringMechanism
│   ├── SteeringInputShaft
│   ├── SteeringHollowShaft
│   ├── SteeringCarrier
│   ├── SteeringPlanetGears
│   ├── SteeringSunGears
│   └── SteeringOutputs
│
├── LeftSuspension
│   ├── SuspensionArm
│   ├── SteeringKnuckle
│   ├── WheelHub
│   ├── Wheel
│   └── SteeringLink
│
└── RightSuspension
    ├── SuspensionArm
    ├── SteeringKnuckle
    ├── WheelHub
    ├── Wheel
    └── SteeringLink
```

This hierarchy is indicative. Adapt it to the existing repository architecture and FreeCAD modeling conventions.

## 5. Kinematic Requirements

### 5.1. Independent Degrees of Freedom

The assembly must expose at least three independent control parameters:

| Parameter | Description |
|---|---|
| `lean_angle` | Vehicle/front-module lean control |
| `steering_angle` | Steering wheel input |
| `suspension_travel` | Suspension displacement |

Additional parameters may be introduced where necessary.

### 5.2. Lean Control

Implement a configurable relationship between chassis lean and front wheel lean.

Introduce:

`front_wheel_lean_ratio`

Initially use 1.0 as a provisional configuration, but do not hardcode this relationship into the geometry.

The model must allow subsequent investigation of alternative ratios.

The left and right sides must behave symmetrically in the vehicle coordinate system.

Pay particular attention to the relationship between local shaft rotation directions and actual physical wheel inclination.

**Accepted architecture update:** The rear-derived front suspension architecture has equal main differential side gears, opposite lean-control arms, and shocks acting on independent suspension arms. In this architecture the body-to-wheel lean relationship is structurally fixed at 1:1; the wheels do not have a separate camber/lean DOF and no configurable `front_wheel_lean_ratio` parameter is implemented. Changing the ratio would require a different mechanical linkage or an additional actuator. See `specs/architecture/front-suspension-kinematics.md`. The `LeanAngle` presets represent chassis/body lean through opposite left/right arm deflection, not wheel camber.

### 5.3. Steering

Steering input must propagate through:

```text
Steering Wheel
      |
      v
Steering Input Shaft
      |
      v
Planet Gear Axis
      |
      v
Steering Inverter
      |
      v
Steering Outputs
      |
      v
Steering Linkages
      |
      v
Steering Knuckles
      |
      v
Front Wheels
```

Both wheels must respond to steering input.

Do not assume that the steering angles of the left and right wheels are identical.

Preserve the possibility of implementing Ackermann steering geometry in a subsequent task.

### 5.4. Nested Shaft Arrangement

This is one of the most important requirements.

The steering shaft must pass through the hollow tilt-control shaft.

Both shafts must be represented as separate mechanical components.

Verify that:
- The steering shaft can rotate independently.
- The tilt-control shaft can rotate independently.
- Simultaneous rotation is possible.
- There are no artificial rigid connections between the two shafts.
- Their geometric arrangement is physically plausible.

### 5.5. Suspension Travel

Provide independent suspension movement for the left and right wheels.

The suspension geometry should follow the existing TILTO concept wherever sufficient information is available.

Do not invent an alternative conventional automotive suspension architecture.

Where suspension pivot locations are not yet established, use clearly identified provisional parameters and document the assumptions.

## 6. Differential Kinematics

Represent both inverters as actual kinematic mechanisms.

Do not implement them merely as arbitrary angular constraints between input and output components.

The fixed-carrier differential kinematics must be respected.

For equal sun gears, verify the expected counter-rotation relationship.

For each inverter:
- Identify input rotational axis.
- Identify planet gear rotational axes.
- Identify output rotational axes.
- Establish gear ratio relationships.
- Verify rotational directions.
- Document the assumed tooth counts or pitch diameter ratios.

Actual tooth geometry is not required.

Simplified gear geometry is acceptable, provided the kinematic relationships are correct.

The steering inverter must be nested geometrically inside the tilt-control inverter.

## 7. Parametric Requirements

All important geometric parameters must be editable.

At minimum:

```text
lean_angle
front_wheel_lean_ratio        (not applicable — fixed 1:1 by accepted architecture; see specs/architecture/front-suspension-kinematics.md)
steering_angle
left_suspension_travel
right_suspension_travel

tilt_sun_gear_ratio
steering_sun_gear_ratio

front_track_width
front_wheelbase_position      (implemented as Parameters.FrontWheelbasePosition)
```

Use provisional values where necessary.

Do not present estimated values as established engineering dimensions.

Avoid unnecessary hardcoded numerical constants.

## 8. Required Validation

Perform the following checks.

### 8.1. Lean-Only Test

Set steering angle to zero.

Test:
- Neutral position.
- Positive lean.
- Negative lean.
- Maximum provisional lean angles.

Verify that both wheels lean in the intended direction.

### 8.2. Steering-Only Test

Set lean angle to zero.

Test:
- Straight-ahead position.
- Positive steering.
- Negative steering.
- Maximum provisional steering angles.

Verify that both steering knuckles move correctly.

### 8.3. Combined Motion Test

Test simultaneous lean and steering inputs.

Verify:
- No unwanted coupling between steering and tilt.
- No unintended changes in shaft positions.
- No mechanical interference.
- No broken assembly constraints.

### 8.4. Independent Suspension Test

Test:
- Both wheels moving together.
- Left wheel moving independently.
- Right wheel moving independently.
- Opposite wheel displacement.

Check for mechanical interference throughout the tested configurations.

### 8.5. Nested Shaft Validation

Demonstrate simultaneous rotation of both nested shafts.

This must be demonstrated geometrically, not merely described in the engineering report.

## 9. Explicitly Out of Scope

Do not implement the following in this task:

- Detailed gear tooth geometry.
- Bearing and seal design.
- Strength and fatigue calculations.
- Structural optimization.
- Detailed shock absorber design.
- Manufacturing drawings.
- Final Ackermann geometry.
- Final bump-steer optimization.
- Electrical motor selection.
- Control electronics.
- Dynamic vehicle simulation.

These subjects will be addressed in subsequent tasks.

## 10. Repository Deliverables

Follow AGENTS.md.

Expected deliverables:

```text
src/
    suspension/
        front/
            FrontSuspension.FCStd
            README.md

specs/
    tasks/
        002-front-suspension-kinematics.md

media/
    002-front-suspension/
        neutral-position.png
        lean-positive.png
        lean-negative.png
        steering-left.png
        steering-right.png
        combined-motion.png
        nested-shafts-detail.png

reports/
    engineering/
        002-front-suspension.md
```

Adapt filenames and locations to the existing repository structure if necessary.

## 11. Acceptance Criteria

The task is considered complete when:

1. A native FreeCAD front suspension assembly exists.
2. The main tilt-control inverter is represented.
3. The nested steering inverter is represented.
4. Both nested shafts are independently rotatable.
5. Both front wheels are represented.
6. Both steering knuckles are represented.
7. Steering linkages are represented.
8. Suspension movement is represented.
9. Lean and steering can be demonstrated independently.
10. Combined lean and steering operation is demonstrated.
11. The model recomputes without errors.
12. No unintended geometric interference exists in the tested configurations.
13. Required screenshots are captured.
14. An engineering report documents implementation and validation.

## 12. Engineering Decisions and Unresolved Questions

Do not silently resolve architectural uncertainties.

Document at least the following:

- Exact gear ratios of both inverters.
- Whether the front wheel lean angle should equal chassis lean angle.
- Whether the lean-control mechanism is passive or actively motorized.
- Exact front suspension pivot geometry.
- Steering output arrangement.
- Steering geometry and Ackermann requirements.
- Mechanical limits of the steering and lean mechanisms.

Use provisional parameters where necessary to produce a working concept model.

Clearly distinguish assumptions from verified properties.

## 13. Final Objective

The result should be the first mechanically coherent CAD representation of the TILTO front suspension.

The primary success criterion is demonstrating that the proposed nested differential-based steering and lean-control architecture can coexist with the front suspension and provide the intended independent control motions.

Do not sacrifice mechanical correctness for visual appearance.

Do not replace the proposed architecture with a conventional automotive suspension solution.
