# Task 007 — Rear Suspension Kinematic Refactoring

## Summary

The previous rear suspension CAD model was retired and replaced with a new model created from the current front suspension kinematic model (`src/suspension/front/FrontSuspension.FCStd`). The new rear module uses the same orientation as the front module.

The steering-specific front drivetrain was replaced by a motor-driven belt-drive rear drivetrain:

- No steering wheel/column, steering rods, steering knuckles, arm forks or steering rotation inverter remain.
- The suspension arms carry fixed wheel axles; wheels have no steering degree of freedom and spin about the lateral axle axis.
- The differentials assembly is horizontal (`DifferentialAssemblyRotationAngle = 0°`).
- An internal motor-driven open bevel differential receives motor / input gear rotation on a horizontal `+Y` input shaft and drives two coaxial lateral drive shafts.
- Drive pulleys at the outer ends of the drive shafts drive belts connected to driven pulleys secured to the rear wheel hubs.

The refactored model recomputes without errors, presets A–G show no new drivetrain/suspension interference, and a 2×2 mosaic animation was created under `media/007-rear-suspension/`.

## Implemented Changes

### Model replacement and orientation

- Copied the current front suspension model as the new rear model: `src/suspension/rear/TILTO_Rear_Suspension.FCStd`.
- Preserved the previous rear CAD file as `backups/TILTO_Rear_Suspension_BEFORE_TASK007.FCStd` (outside `src/`).
- Kept the front-derived orientation and the front refactored packaging: diagonal suspension arms, `PivotXOffset = 286.79 mm`, `SuspensionArmPivotSpacing = 573.58 mm`, fork/axle stations at `x = ±450 mm`, `TrackWidth = 1120 mm`, `WheelXOffset = 560 mm`, frame bearing posts at `±136.79 mm`, lean-control arm hubs/long shafts and flipped shock absorbers.
- Set `DifferentialAssemblyRotationAngle = 0°`, keeping the differential housing/carrier/pinions horizontal.

### Steering components removed

- Deleted `Left_Steering_Rod`, `Right_Steering_Rod`, `Left_Steering_Knuckle`, `Right_Steering_Knuckle`, `Steering_Mechanism` group.
- Removed the suspension arm fork features (`ArmForkCheekUpper/Lower`, `ArmForkBridge`, `ArmForkKingpinBore`) from both suspension arms.
- Removed the front steering input shaft/wheel/hub features (`Steering_InputShaft`, `Steering_InputWheel`, `Steering_InputWheelHub`) while repurposing the driven/idler pinion bodies as the differential pinions.
- Removed steering end levers/eyes from the inner output shaft bodies and extended those shafts as drive shafts.

### Fixed rear wheel axles (no fork, no knuckle)

- Suspension arm beams now extend to the wheel-end axle station; arm-end fork rings are gone.
- Added to each suspension arm a fixed `WheelAxleBoss` (radius 28 mm, length 40 mm) and fixed `WheelAxle` (radius 20 mm, length 150 mm, from 10 mm inboard to 140 mm outboard of the arm-end station).
- The wheel hub bore radius 21 mm rotates around the fixed 20 mm axle (1 mm radial clearance).
- Wheel rims/tires are positioned by suspension-arm angle only and rotate about the lateral `X_CAD` axis:
  - positive-side wheel: centre `(560, FWP*cos α, AxleHeight - FWP*sin α)`, spin `RightWheelSpinAngle`;
  - negative-side wheel: centre `(-560, FWP*cos α, AxleHeight - FWP*sin α)`, spin `LeftWheelSpinAngle`.
- No steering rotation expression remains on the wheels.

### Internal full drive differential

- Created `Drive_Diff_Carrier` App::Part at `(0,0,AxleHeight)`, rotating about `X_CAD` by `DriveCarrierAngle`.
- Created `Drive_Diff_CarrierBody` containing `CarrierRingGear` (outer radius 24 mm, bore 21.5 mm, width 6 mm) and two carrier arms supporting the pinions on ±Y.
- Moved the two bevel pinion bodies (`Steering_Input_Shaft` / `Steering_Idler_Pinion`, relabelled `Drive_Diff_Pinion_Front` / `Drive_Diff_Pinion_Back`) from the tilt cluster into `Drive_Diff_Carrier`; their rotations about their Y axes are driven by `DrivePinionSpinAngle`.
- The two inner sun side gears remain on the coaxial drive output shaft bodies (`Right_Drive_Shaft` / `Left_Drive_Shaft`, internal names inherited) at ±X.
- Modified the outer main differential carrier: removed the old steering-inner-idler stub and split the outer carrier cross-pin into top/bottom stubs (`CarrierCrossPin` upper and `CarrierCrossPinBottom`) so the centre is clear for the rotating drive-differential carrier while the outer top/bottom pinions remain supported.
- Created horizontal motor-input App::Part `Drive_Input_Gear` (+Y axis) with `Drive_Input_GearBody` containing:
  - input pinion/cone at `y = 25..33 mm` (radii 4..10 mm), with timing lug;
  - horizontal input shaft radius 4 mm along +Y (`Drive_InputShaftLength = 100 mm`) through the existing differential housing clearance hole.
- Added drive kinematics:
  - `DriveCarrierAngle = DriveInputAngle`;
  - `DriveLeftOutputAngle = DriveCarrierAngle + DriveDifferentialSplitAngle`;
  - `DriveRightOutputAngle = DriveCarrierAngle − DriveDifferentialSplitAngle`;
  - `DrivePinionSpinAngle = DriveDifferentialSplitAngle * DriveDifferentialPinionRatio`;
  - `Left/RightWheelSpinAngle = DriveLeft/RightOutputAngle`;
  - reused shaft-angle properties for the coaxial drive shafts.

### Drive shafts, pulleys and belts

- Extended the coaxial drive shafts from the inner side gears to `DriveShaftOutboardOffset = 496 mm` (radius 4 mm), keeping them inside the existing hollow main side gears/pivot shafts/lean hubs.
- Added `DrivePulley` (radius 55 mm, width 12 mm) at the outer end of each drive shaft, with timing lugs.
- Set pulley/belt plane `DrivePulleyPlaneX = WheelXOffset - WheelWidth/2 - 10 mm = 490 mm` (inboard of the tire inner face at x = ±500 mm).
- Added `DrivenPulley` (radius 55 mm, width 12 mm), `DrivenPulleyMount` (radius 48 mm, length 52 mm) and `DrivenPulleyBore` (radius 21 mm) to each wheel rim body; driven pulleys are secured to the wheel hub and rotate with the wheel.
- Added two parametric belt bodies (`Right_Drive_Belt` at +X, `Left_Drive_Belt` at -X; internal names `Drive_Belt_PosX`/`NegX`):
  - closed stadium loop around equal pulleys separated by `FrontWheelbasePosition = 350 mm`;
  - radial belt thickness 3 mm (inner/outer radii 55/58 mm), axial width 8 mm;
  - built from two half-ring bands plus overlapping top/bottom straight runs as one fused solid;
  - body rotates about `X_CAD` with the corresponding suspension-arm angle, so the belt loop tracks the driven wheel pulley as the arm moves.

### Configuration and documentation

- `Configurations` presets A–G retain lean/suspension-arm behavior; drive angles are independent parameters.
- Rewrote `src/suspension/rear/README.md` for the new architecture.
- Added `specs/architecture/rear-suspension-kinematics.md`.
- Created `media/007-rear-suspension/` with stills and the 2×2 mosaic animation.

## Engineering Decisions

- Retained the front-derived outer tilt-control differential because the rear suspension still needs equal/opposite lean-control arm motion (`theta_left + theta_right = 0`).
- Reused the existing inner bevel side gears and pinion cones/hubs as the open drive differential: the kinematic topology is side gears on ±X, pinions on ±Y carried by a new rotating carrier; exact tooth geometry/contact is not modeled, consistent with the existing simplified gear representation.
- Chose a horizontal motor input axis along `+Y` through the existing differential housing clearance hole; the differential assembly itself is not tilted.
- Chose equal-radius drive and driven pulleys (55 mm) so belt kinematics are simple and both pulleys have the same angular speed; the belt loop rotates rigidly with the suspension arm around the drive pulley centre because the pulley centre distance equals the arm pivot-to-wheel-centre radius `FrontWheelbasePosition = 350 mm`.
- Placed the belt/pulley plane inboard of the tire sidewall (x = ±490 mm) to keep the belt loop clear of the tire while staying inside the rim cavity radius.
- Kept fixed wheel axles non-rotating and wheel rim/spokes/tire rotating about the axle; no steering knuckle/fork remains.

## Validation

### Recompute

- `doc.recompute()` completes with no invalid/error objects.

### Geometric / kinematic checks

- Neutral state: wheel centres `(±560, 350, 225) mm`; drive pulley plane `x = ±490 mm`; belt envelope `x = ±486..±494 mm`; belt-to-tire minimum side clearance ~6 mm; fixed axle-to-wheel/pulley bore radial clearance 1 mm.
- Presets A–G collision check: only the 8 expected baseline contacts remain:
  - frame/bearing posts (2);
  - frame/differential housing (1);
  - differential housing/carrier (1);
  - pivot shaft/lean-control arm hubs (2);
  - rim/tire profile overlap (2).
  No new collisions involving drive shafts, drive/driven pulleys, belts, input gear, carrier ring/arms, inner differential pinions/side gears, wheel axles or suspension arms.
- Drive rotation smoke checks at `DriveInputAngle = 90°/180°/360°` and `DriveDifferentialSplitAngle = 0°/±20°/30°`: no invalid geometry, no additional drivetrain collisions, and wheel/pulley/belt envelope checks remain clear.
- Belt body construction verified as a single valid solid per side (volume ≈ 21,156 mm³).

### Automation / animation

- `media/007-rear-suspension/rear-suspension-animation.mp4`: 25.0 s, 20 fps, 1920×1440 (2×2 mosaic of 960×720 tiles), H.264 CRF 16.
- Four views:
  1. Overall current isometric view (differential housing hidden in animation for gear visibility).
  2. Belt-drive/wheel/suspension close-up.
  3. Isolated driven-differential internals: input gear/shaft, carrier ring/arms, bevel pinions, side gears and drive shafts.
  4. Opposite 3/4 overall view.
- Continuous drive motion throughout: `DriveInputAngle = 4 × 360° × t / 25 s` and `DriveDifferentialSplitAngle = ±10° sin(2πt/5)`; suspension phases cover neutral, tilt left/right and left/right wheel bump/droop transitions.
- Phase captions and view labels are burned into the mosaic.
- Stills: `neutral-overview.png`, `belt-drive-closeup.png`, `differential-internals.png`, `opposite-view.png`.

## Results

- New rear CAD model exists at `src/suspension/rear/TILTO_Rear_Suspension.FCStd` with the same orientation as the front model and no steering hardware.
- Rear drivetrain is functionally represented as motor input gear → full open bevel differential → coaxial drive shafts → drive pulleys/belts → driven wheel-hub pulleys → wheels.
- Differential assembly is horizontal; meshing gear geometry is simplified but all required components exist and are expression-driven.
- Presets and drive-angle smoke checks pass without new unintended interference.
- 2×2 multi-view animation and stills are saved under `media/007-rear-suspension/`.

## Known Limitations

- Gear teeth are not modeled; differential ring/input gear and bevel pinions are simplified solids/cones, and tooth contact/backlash/ratio are not solved. `DriveCarrierAngle = DriveInputAngle` is a 1:1 visualization choice.
- Belt is a smooth loop without teeth, compliance, slip or tension calculation; it follows arm kinematics rigidly and does not model belt wrap/flutter.
- Legacy internal FreeCAD Names and some parameter/constraint names retain front-derived `Steering_*` tokens because internal object names were inherited from the copied front model; user-facing labels and docs identify the drive components.
- No motor housing, fasteners, bearings/seals, brake system, dynamic simulation, strength/fatigue calculation or physical test was performed.

## Unresolved Questions

- Final differential gear ratio and tooth geometry (including ring/input gear design).
- Final belt type, pulley grooves/teeth, tensioning and belt-width selection.
- Motor/gearbox mounting and whether the horizontal input shaft routing is retained.
- Wheel-axle bearing/hub packaging and final brake-disc placement inside the wheel.
- Whether rear suspension should retain the front-derived diagonal arm angle and minimized track width or use rear-specific geometry.

## References

- Task specification: `specs/tasks/007-rear_suspension_kinematic_refactoring.md`
- Rear README: `src/suspension/rear/README.md`
- Rear architecture: `specs/architecture/rear-suspension-kinematics.md`
- Front base model: `src/suspension/front/FrontSuspension.FCStd`
- Media: `media/007-rear-suspension/`
