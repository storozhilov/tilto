Resolve https://github.com/storozhilov/tilto/issues/7

# Task 007 — Rear Suspension Kinematic Refactoring

## Objective

Replace the existing rear suspension kinematic CAD model with a new model based on the current front suspension kinematic CAD model. The rear suspension must use the **same orientation** as the front suspension, not the opposite orientation used by the previous rear model. Update the project documentation accordingly.

The rear module must replace the previous steering hardware with a motor-driven, belt-driven wheel drivetrain and a full internal open differential, while retaining the front-derived suspension and lean-control architecture.

## Required modifications

### Base model and orientation

- Base the new rear model on the current front suspension kinematic model.
- Use the same orientation and coordinate convention as the front suspension.
- Keep the suspension differential assembly **horizontal** (`0°` tilt, not the front model's `25°` steering-column tilt), because the rear module has no steering column.
- Retain the front-derived frame, lean-control differential/arms, shocks, wheels/tires, diagonal suspension arms, and packaging unless a rear-specific change below requires modification.
- Remove rear steering components: steering output shafts, steering knuckles, steering rods, arm forks/kingpin features, steering input, and the internal steering rotation inverter.

### Rear wheel drive and fixed axles

- Replace the steering output shafts with coaxial **drive shafts** carrying drive pulleys at their outboard ends.
- Rigidly secure a fixed **wheel axle** to each suspension arm in place of the steering knuckle; remove the arm fork features.
- Secure a **driven pulley** to each wheel hub.
- Fit drive belts onto each drive pulley/driven pulley pair so that the drive shafts rotate the wheels through the belts.
- Keep the wheels/tires free to spin about the fixed wheel axles with no steering degree of freedom.
- Use motorcycle-profile rims and tires as retained from the front/base architecture.

### Internal open differential

- Replace the internal steering “rotation inverter” with a motor-driven **open bevel differential** inside the existing outer tilt-control differential.
- Transmit motor/input torque to the differential input gear; the differential outputs drive the coaxial lateral drive shafts.
- Provide:
  - a rotating differential carrier with carrier arms;
  - two differential bevel pinions carried by the carrier;
  - two bevel side gears connected to the coaxial drive shafts;
  - a horizontal motor input gear/bevel pinion on the `+Y` side.
- Maintain the differential kinematic relationships and demonstrate differential speed split; final drive ratio/tooth geometry is not solved in this task.
- Keep the outer tilt-control differential functional for equal-and-opposite lean-control arm motion (`theta_left + theta_right = 0`).

### Ring bevel pinion (ring gear)

- Add a **ring bevel pinion** (ring gear) to the internal open differential.
- Ignore tooth-profile details for this task: represent the ring bevel pinion as a **hollow truncated cone** whose axis is the same as the drive-shaft axis (`X_CAD`).
- The hole diameter in the truncated cone must equal the internal diameter of the `Drive_Diff_CarrierBody.CarrierRingBore` element.
- The top base of the cone must be secured to the **left side** of the `Drive_Diff_CarrierBody.CarrierRingBore` element (standard automotive differential arrangement).
- The top diameter of the truncated cone must be equal to or greater than the outer diameter of the `Drive_Diff_CarrierBody.CarrierRingBore` element.
- The slanted surface of the ring bevel pinion's truncated cone must touch the slanted surface of the drive input bevel's truncated cone **along a straight line** (exact common generator contact; zero solid overlap where feasible). This is an important geometric requirement.
- The lateral/slanted surface of the ring cone must be in contact with the drive input bevel pinion (`Drive_Input_GearBody.Drive_Input_Pinion`).
- The drive input bevel pinion must not carry a lug. Move the timing lug from the pinion onto the drive input shaft.
- Modifying the outer rotation inverter's bevel pinion dimensions/clearance is permitted as needed to provide space for the ring bevel pinion, provided the mechanism remains collision-free.

### Documentation and animation

- Update subsystem documentation, architecture documentation, and engineering reports to describe the refactored rear drivetrain and ring bevel pinion.
- Create a **2×2 mosaic animation** displaying rear suspension behavior in different cases, similar to the front suspension kinematic animation. Demonstrate rotating wheels, belt drive, drive shafts, differential gears/ring bevel pinion, and suspension motion throughout the animation.
- Capture screenshots from the actual FreeCAD model documenting the implemented geometry and validation states.

## Constraints

- Preserve existing design decisions unless this task explicitly changes them.
- Use parametric, editable FreeCAD geometry with meaningful labels and documented parameters.
- The model must recompute without errors and remain geometrically valid.
- Gear tooth details, exact final-drive ratio, belt compliance/slip, and dynamic/structural validation are outside this task's scope.
- Any simplified gear/belt geometry or residual interference must be explicitly documented.

## Acceptance criteria

- New rear CAD model exists, derived from the front model, with front-matching orientation and no steering hardware.
- Rear drivetrain is represented as: motor input → ring bevel pinion/internal open differential → coaxial drive shafts → drive pulleys/belts → driven wheel-hub pulleys → wheels.
- Rear differential assembly is horizontal; fixed wheel axles, arm ends, driven pulleys, and belts are present and correctly connected.
- Ring bevel pinion is a hollow truncated cone on the drive-shaft axis with:
  - hole diameter matching `CarrierRingBore` internal diameter;
  - top base secured to the left side of `CarrierRingBore`;
  - top diameter at least the outer diameter of `CarrierRingBore`;
  - slanted surface touching the input bevel pinion along a straight line;
  - input pinion free of the timing lug, with the lug relocated to the input shaft;
  - sufficient clearance from the outer rotation-inverter components.
- Presets and drive-angle kinematic checks show no invalid geometry or unintended interference; intentional contact is documented.
- Documentation, engineering report, screenshots, and 2×2 mosaic animation are updated/created in their designated repository locations.

## Validation requirements

- Recompute the FreeCAD document and check for broken references/error states.
- Check suspension presets/configurations and differential/input rotation cases for collision/interference.
- Verify ring bevel pinion bore/hole match, mounting side, cone orientation/dimensions, and straight-line tangency with the input bevel pinion.
- Verify the relocated lug is on the input shaft and no longer on the input pinion.
- Confirm belt, pulley, wheel, axle, and differential clearances.
- Document the level of evidence (geometric/kinematic checks only; no physical or dynamic validation).

## Expected deliverables

- Refactored rear suspension native FreeCAD model under `src/suspension/rear/`.
- Updated subsystem README and architecture documentation.
- Engineering report under `reports/`.
- Validation screenshots and 2×2 mosaic animation under `media/`.
