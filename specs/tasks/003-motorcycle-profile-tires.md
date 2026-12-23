# Task: Replace Rear Wheel Tires with Motorcycle-Profile Tires

Modify the existing TILTO rear suspension FreeCAD model.

The current wheel tires have a conventional automotive profile. Replace them with tires featuring a motorcycle-style rounded cross-section.

IMPORTANT: Preserve the existing suspension architecture, component relationships, kinematic constraints, dimensions of the wheel hubs, and differential mechanism.

Do not rebuild the assembly.

## 1. Tire geometry

Create motorcycle-style tires with:

- Rounded toroidal cross-section.
- Curved tread surface across the entire tire width.
- No flat automotive-style tread surface.
- Smooth transition from the central tread area to the shoulders.
- Rounded sidewalls.
- Symmetrical cross-section relative to the wheel center plane.

The tire should resemble a motorcycle road tire rather than a conventional car tire.

Use a parametric revolved cross-section or an equivalent toroidal construction.

Avoid using a simple torus if it produces unrealistic sidewall and tread geometry.

## 2. Initial dimensions

Preserve the existing wheel diameter and width parameters where possible.

Use the following provisional parameters if the existing model does not define them:

- Nominal tire outer diameter: 450 mm.
- Maximum tire width: 120 mm.
- Wheel rim diameter: 17 inches.
- Crown radius: adjustable.
- Shoulder curvature: adjustable.

The central tread region should be rounded, with the tire cross-section smoothly approaching the sidewalls.

## 3. Tire profile

The tire profile must be suitable for a vehicle that leans into turns.

In particular:

- The tire must maintain a meaningful contact patch at different lean angles.
- The contact location must migrate naturally from the center toward the shoulder as the wheel leans.
- The tire must not have sharp shoulder edges.
- The profile must remain symmetrical around the wheel center plane.

Create a configurable tire profile parameter controlling crown curvature.

## 4. Wheel assembly

Apply the new tire geometry to both rear wheels.

Ensure:
- Tires remain concentric with their respective rims.
- Tires rotate together with the wheel assemblies.
- Tire geometry does not interfere with suspension arms.
- Existing wheel carrier and hub geometry remains unchanged.

Use separate parametric objects for rims and tires.

## 5. Kinematic validation

Check the geometry at:

- Zero lean.
- 15-degree lean.
- 30-degree lean.

Verify visually that:
- The tire does not expose a flat automotive-style tread surface.
- The tire profile is appropriate for leaning.
- The wheel remains correctly positioned relative to the suspension.
- No geometric interference occurs.

If possible, display the approximate tire-ground contact region for each lean angle.

Do not claim to have calculated a physically accurate contact patch unless an actual contact mechanics model has been implemented.

## 6. Document organization

Preserve the existing assembly hierarchy.

Represent each wheel as:

Wheel
    Rim
    Tire

Keep all tire dimensions editable through the existing parameter group or a dedicated TireParameters group.

## 7. Deliverables

Save the updated FreeCAD document.

Provide screenshots showing:

1. Close-up of the new tire profile.
2. Both rear wheels in neutral position.
3. Rear suspension at 15-degree lean.
4. Rear suspension at 30-degree lean.
5. Side and front views of the tire cross-section.

Preserve a backup of the previous model.

Prioritize geometrical correctness and parametric editability over visual appearance.
