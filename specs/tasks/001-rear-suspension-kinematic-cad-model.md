# Rear Suspension — Kinematic CAD Model

You are an engineering CAD agent working with FreeCAD through the configured FreeCAD MCP server.

Your task is to design and build the first parametric kinematic model of the rear suspension module for the TILTO personal mobility vehicle.

Do not just produce a visual illustration. Create an editable native FreeCAD document with a logically structured assembly, parametric geometry, and clearly defined kinematic relationships.

## 1. Project context

TILTO is a compact, lightweight, enclosed, four-wheeled personal mobility vehicle.

Its defining feature is a tilting cabin and chassis that lean into turns, similar to a motorcycle.

The vehicle has:
- Four wheels.
- Independent front and rear suspension modules.
- A rigid cabin/chassis structure.
- Active or passive mechaRear Suspension — Kinematic CAD Modelnical lean control.
- Independent front and rear lean mechanisms, allowing the two axles to accommodate different road surface inclinations.

For this task, model ONLY the rear suspension module.

The rear axle does not have steering functionality.

## 2. Rear suspension architecture

The rear suspension uses a pair of articulated suspension/lean-control arms.

Each arm:
- Is connected to the vehicle frame through a rotational pivot.
- Has its own rotational axis.
- Supports a wheel assembly through the suspension linkage.
- Has an upper shock absorber mounting point.
- Can rotate around its pivot axis.

The two arm pivot axes are mechanically coupled through a special differential-based mechanism.

### Differential-based counter-rotation mechanism

The mechanism is based on a modified conventional bevel differential.

Its architecture:

- The differential housing is rigidly attached to the vehicle frame.
- The differential carrier is fixed relative to the frame.
- The carrier has no functional driven output.
- The two side gears are connected to the left and right suspension arm pivot shafts.
- The side gears are mechanically coupled through differential pinions.
- The differential provides equal and opposite angular displacement of the two output shafts.

The required kinematic relationship is:

    theta_left + theta_right = 0

Or:

    theta_right = -theta_left

This is a kinematic inversion mechanism, not a conventional automotive differential transmitting power to wheels.

A control actuator may apply torque to one of the side gears. External forces can also move the mechanism passively.

For the initial model, represent the differential as a simplified mechanical assembly or an equivalent kinematic constraint. Actual gear teeth are not required.

IMPORTANT: Do not confuse the differential side gears with differential pinions (satellites). The side gears are the output elements connected to the suspension arm shafts.

## 3. Suspension geometry

Create the following components:

1. Main frame reference structure.
2. Left suspension/lean-control arm.
3. Right suspension/lean-control arm.
4. Left wheel carrier.
5. Right wheel carrier.
6. Left wheel.
7. Right wheel.
8. Left shock absorber.
9. Right shock absorber.
10. Left and right arm pivot shafts.
11. Simplified differential assembly.
12. Shock absorber mounting brackets.

The shock absorbers have:
- Lower mounting points connected to the frame.
- Upper mounting points connected to the corresponding suspension/lean-control arms.

The upper shock mounting points move together with the respective arms.

Shock absorbers must be represented as telescopic elements with adjustable length.

Their geometry should be driven by the positions of their mounting points.

Do not assume that the shock absorbers are rigid links.

## 4. Parametric geometry

Create a dedicated parameter group in the FreeCAD document.

Use named parameters rather than hardcoded dimensions.

Initial approximate parameters:

- Track width: 1200 mm.
- Rear wheel diameter: 450 mm.
- Wheel width: 120 mm.
- Suspension arm length: 350 mm.
- Suspension arm pivot spacing: 900 mm.
- Maximum lean angle: +/- 30 degrees.
- Shock absorber extended length: 350 mm.
- Shock absorber minimum length: 250 mm.

These values are provisional placeholders, not design requirements.

Make all important dimensions editable.

Where the actual geometry is ambiguous, make reasonable provisional assumptions and explicitly document them.

Do not silently introduce complex mechanisms that are not supported by the project description.

## 5. Kinematic structure

The most important part of this task is the correct kinematic definition.

Implement the following relationships:

1. Both suspension arms rotate around their respective pivot axes.
2. The differential mechanism enforces equal and opposite rotation.
3. The frame remains fixed as the assembly reference.
4. Wheel carriers remain attached to their corresponding suspension assemblies.
5. Shock absorber endpoints follow their mounting points.
6. Shock absorber lengths change according to suspension movement.

The mechanism should have one independent lean-control degree of freedom.

The left and right arm rotations must not be independently adjustable.

If the available FreeCAD assembly/kinematic tools do not support the required relationship directly, implement an equivalent parametric constraint or controlled placement mechanism.

Document the implementation approach.

## 6. Required configurations

The model must support at least these configurations:

A. Neutral position:
- Left arm angle = 0 degrees.
- Right arm angle = 0 degrees.

B. Left lean:
- Left arm angle = +15 degrees.
- Right arm angle = -15 degrees.

C. Maximum left lean:
- Left arm angle = +30 degrees.
- Right arm angle = -30 degrees.

D. Right lean:
- Left arm angle = -15 degrees.
- Right arm angle = +15 degrees.

E. Maximum right lean:
- Left arm angle = -30 degrees.
- Right arm angle = +30 degrees.

Create a way to switch between these configurations.

If possible, provide an adjustable lean-angle parameter that drives the entire assembly.

## 7. Engineering validation

After building the assembly, verify:

- Both pivot axes are correctly defined.
- The differential constraint is satisfied.
- The two arms rotate in opposite directions.
- No unexpected degrees of freedom exist.
- No obvious geometric interference occurs throughout the +/-30 degree range.
- Shock absorber lengths remain within their allowed range.
- Wheel carriers remain correctly connected to their respective suspension assemblies.

If a geometric or kinematic inconsistency is discovered, do not hide it. Report it and explain its cause.

## 8. FreeCAD document organization

Create a clean document tree with logical groups:

TILTO_Rear_Suspension
    Parameters
    Frame
    Differential
    Left_Assembly
        Lean_Arm
        Pivot_Shaft
        Wheel_Carrier
        Wheel
        Shock_Absorber
    Right_Assembly
        Lean_Arm
        Pivot_Shaft
        Wheel_Carrier
        Wheel
        Shock_Absorber
    Kinematic_Constraints
    Configurations
    Reference_Geometry

Use meaningful object names.

Use colors to distinguish:
- Frame.
- Left and right suspension arms.
- Differential.
- Shock absorbers.
- Wheels.

Set a useful default isometric view.

Save the document as:

TILTO_Rear_Suspension.FCStd

## 9. Working with FreeCAD MCP

Before creating geometry:

1. Inspect the available FreeCAD MCP tools and their capabilities.
2. Determine how to create documents, objects, assemblies, constraints, and save files.
3. Use the actual available MCP functionality.
4. Do not invent MCP tool names or API methods.
5. Prefer native FreeCAD parametric objects.
6. If scripting is necessary, use the supported FreeCAD Python execution mechanism.

Work incrementally.

After creating each major assembly component:
- Recompute the document.
- Check for errors.
- Verify its placement.
- Continue only after the previous stage is valid.

Do not generate a disconnected collection of decorative solids.

## 10. Deliverables

The final result must include:

1. Native editable FreeCAD document (.FCStd).
2. A complete parametric assembly structure.
3. A working one-degree-of-freedom lean mechanism.
4. Five predefined kinematic configurations.
5. A short engineering report describing:
   - Implemented architecture.
   - Kinematic relationships.
   - Assumptions.
   - Detected limitations.
   - Unresolved engineering questions.

6. Screenshots of:
   - Neutral position.
   - +/-15 degree configurations.
   - Maximum lean configuration.
   - Differential mechanism.
   - Overall rear suspension assembly.

## 11. Engineering discipline

This is an engineering prototype, not a product visualization exercise.

Prioritize:
1. Correct kinematics.
2. Parametric editability.
3. Mechanical consistency.
4. Clear assembly structure.
5. Visual appearance.

Do not claim that a mechanism is mechanically validated merely because its CAD geometry looks plausible.

If some aspects of the architecture are ambiguous, document the ambiguity and proceed with the simplest reasonable interpretation.

Do not stop after describing the proposed solution. Actually create the FreeCAD model using the available MCP tools.
