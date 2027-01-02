# Task 007 — Rear Suspension Kinematic Refactoring

## Summary

The rear suspension CAD model is created from the front suspension kinematic model (`src/suspension/front/FrontSuspension.FCStd`). The rear module uses the same orientation as the front module: **vehicle forward = `-Y_CAD`**, vehicle-left = `+X_CAD` (`Left_*` objects), `+Z_CAD` up; vehicle mapping `X_V = -Y_CAD`, `Y_V = +X_CAD`, `Z_V = +Z_CAD`. The lean-control shafts/pivot axis (`y_CAD ≈ 0`) are forward of the wheel plane (`y_CAD = +350 mm`, aft of the pivot). Because both front and rear axles sit at `+FrontWheelbasePosition` aft of their pivots, front and rear modules assemble with no relative rotation (translations only) and pivot spacing equals wheelbase. Open question: the `Drive_Input_Gear` sits on `+Y_CAD` (aft side), so the motor would mount at the vehicle tail; this packaging has not been decided.

The rear drivetrain is motor-driven with belt drive:

- No steering wheel/column, steering rods, steering knuckles, arm forks or steering rotation inverter remain.
- The suspension arms carry fixed wheel axles; wheels have no steering degree of freedom and spin about the lateral axle axis.
- The differentials assembly is horizontal (`DifferentialAssemblyRotationAngle = 0°`).
- An internal motor-driven open bevel differential receives motor / input gear rotation on a horizontal `+Y` input shaft and drives two coaxial lateral drive shafts.
- A hollow truncated-cone ring bevel pinion (ring gear) is secured to the left side of the carrier ring/bore; its coaxial hole matches the carrier bore, its top outer diameter equals the carrier ring outer diameter, and its slanted outer surface touches the slanted surface of the input bevel pinion along an exact straight generator line. The timing lug is on the input shaft.
- Drive pulleys at the outer ends of the drive shafts drive belts connected to driven pulleys secured to the rear wheel hubs.

The model recomputes without errors, presets A–G show no drivetrain/suspension interference, and a 2×2 mosaic animation is available under `media/007-rear-suspension/`.

## Implemented Changes

### Model and orientation

- Model file: `src/suspension/rear/TILTO_Rear_Suspension.FCStd`, derived from the front suspension model.
- Backup CAD file: `backups/TILTO_Rear_Suspension_BEFORE_TASK007.FCStd` (outside `src/`).
- Front-derived orientation and packaging: diagonal suspension arms, `PivotXOffset = 286.79 mm`, `SuspensionArmPivotSpacing = 573.58 mm`, fork/axle stations at `x = ±450 mm`, `TrackWidth = 1120 mm`, `WheelXOffset = 560 mm`, frame bearing posts at `±136.79 mm`, lean-control arm hubs/long shafts and upside-down shock absorbers.
- `DifferentialAssemblyRotationAngle = 0°`; the differential housing/carrier/pinions are horizontal.

### No steering components

- No `Left_Steering_Rod`, `Right_Steering_Rod`, `Left_Steering_Knuckle`, `Right_Steering_Knuckle` or `Steering_Mechanism` group.
- The suspension arms have no fork features (`ArmForkCheekUpper/Lower`, `ArmForkBridge`, `ArmForkKingpinBore`).
- No steering input shaft/wheel/hub features (`Steering_InputShaft`, `Steering_InputWheel`, `Steering_InputWheelHub`); the driven/idler pinion bodies serve as the differential pinions.
- No steering end levers/eyes on the inner output shaft bodies; those shafts are extended as drive shafts.

### Fixed rear wheel axles (no fork, no knuckle)

- Suspension arm beams extend to the wheel-end axle station; there are no arm-end fork rings.
- Each suspension arm carries a fixed `WheelAxleBoss` (radius 28 mm, length 40 mm) and fixed `WheelAxle` (radius 20 mm, length 150 mm, from 10 mm inboard to 140 mm outboard of the arm-end station).
- The wheel hub bore radius 21 mm rotates around the fixed 20 mm axle (1 mm radial clearance).
- Wheel rims/tires are positioned by suspension-arm angle only and rotate about the lateral `X_CAD` axis:
  - positive-side wheel: centre `(560, FWP*cos α, AxleHeight - FWP*sin α)`, spin `RightWheelSpinAngle`;
  - negative-side wheel: centre `(-560, FWP*cos α, AxleHeight - FWP*sin α)`, spin `LeftWheelSpinAngle`.
- The wheels have no steering rotation expression.

### Internal full drive differential

- `Drive_Diff_Carrier` App::Part at `(0,0,AxleHeight)`, rotating about `X_CAD` by `DriveCarrierAngle`.
- `Drive_Diff_CarrierBody` contains `CarrierRingGear` (outer radius 24 mm, bore 21.5 mm, width 6 mm, `x = −3..+3 mm`) and two carrier arms supporting the pinions on ±Y.
- The ring bevel pinion sits on the left side of the carrier ring/bore (`RingBevelPinion` + `RingBevelPinionBore` features in `Drive_Diff_CarrierBody`):
  - hollow truncated cone, axis `X_CAD`, width `DriveRingBevelPinionWidth = 8 mm`, spanning `x = −11..−3 mm`; top base at `x = −3 mm` is secured to the left side of the carrier ring/bore;
  - flipped cone widens away from the carrier ring: top/mounting outer radius `DriveRingBevelPinionTopRadius = 24 mm` (Ø48 mm, equal to carrier ring/bore outer diameter) at `x = −3 mm`; bottom/free-end outer radius `DriveRingBevelPinionBottomRadius = 240/7 ≈ 34.286 mm` (Ø68.571 mm) at `x = −11 mm`; outer slope `dr/dx = 9/7`;
  - coaxial cylindrical hole radius `DriveCarrierRingInnerRadius = 21.5 mm` (diameter 43 mm), exactly equal to the internal diameter of `CarrierRingBore`; cone wall thickness is 2.5 mm at the top/mounting face and 12.786 mm at the free/bottom end;
  - straight-line tangency: input pinion slope is `dr/dy = 7/9` with `DriveInputPinionInnerRadius = 34/9 ≈ 3.778 mm` (outer radius 10 mm, y span 25..33 mm). With ring slope `9/7` and top base at `x = −3 mm`, the slanted surfaces share the straight generator segment from differential-local `(−10, 33, 0)` to `(−34/9 ≈ −3.778, 25, 0)` mm (length ≈10.135 mm); ring radius is 33→25 mm and pinion radius 10→3.778 mm, matching `|x|` exactly. Common solid volume is 0 and OCC minimum distance ≈2×10⁻¹¹ mm (zero-overlap tangency);
  - ring and carrier body fuse into one valid solid (volume ≈12,314 mm³, bbox `x = −11..+4 mm`, radial `y/z ≈ ±34.286 mm`).
- The timing lug is on the drive input shaft (internal object `Drive_Input_PinionLug`, labelled `Drive_Input_ShaftLug`) at `y = 35..40 mm`, `x = 3..7 mm`, `z = −2..+2 mm` on the radius-4 mm shaft (pinion spans `y = 25..33 mm`). `Drive_Input_GearBody` is one valid solid; the pinion is lug-free.
- The two bevel pinion bodies (`Steering_Input_Shaft` / `Steering_Idler_Pinion`, labelled `Drive_Diff_Pinion_Front` / `Drive_Diff_Pinion_Back`) are children of `Drive_Diff_Carrier`; their rotations about their Y axes are driven by `DrivePinionSpinAngle`.
- The two inner sun side gears are on the coaxial drive output shaft bodies (`Right_Drive_Shaft` / `Left_Drive_Shaft`, internal names inherited) at ±X.
- The outer main differential carrier has no steering-inner-idler stub; the outer carrier cross-pin is split into top/bottom stubs (`CarrierCrossPin`, `CarrierCrossPinBottom`) starting at local `z = ±38.286 mm` (`DriveRingBevelPinionBottomRadius + DriveRingBevelPinionRadialClearance = 240/7 + 4 mm`) and extending to ±74 mm, leaving a 76.571 mm central gap and 4 mm radial clearance to the 34.286 mm ring maximum radius.
- Outer rotation-inverter bevel gear dimensions: `DiffGearInnerRadius = 39 mm`, `DiffGearOuterRadius = 45 mm`, `DiffGearFaceWidth = DiffGearOuterRadius − DiffGearInnerRadius = 6 mm`; radial clearance to the ring is 4.714 mm. Outer crosspin, outer bevel gears and housing are collision-free.
- The horizontal motor-input App::Part `Drive_Input_Gear` (+Y axis) contains `Drive_Input_GearBody` with:
  - input pinion/cone at `y = 25..33 mm` (radii `34/9 ≈ 3.778..10 mm`), lug-free;
  - horizontal input shaft radius 4 mm along +Y (`Drive_InputShaftLength = 100 mm`) through the differential housing clearance hole.
- Drive kinematics:
  - `DriveCarrierAngle = DriveInputAngle`;
  - `DriveLeftOutputAngle = DriveCarrierAngle + DriveDifferentialSplitAngle`;
  - `DriveRightOutputAngle = DriveCarrierAngle − DriveDifferentialSplitAngle`;
  - `DrivePinionSpinAngle = DriveDifferentialSplitAngle * DriveDifferentialPinionRatio`;
  - `Left/RightWheelSpinAngle = DriveLeft/RightOutputAngle`;
  - the coaxial drive shafts use the shaft-angle properties.

### Drive shafts, pulleys and belts

- The coaxial drive shafts run from the inner side gears to `DriveShaftOutboardOffset = 496 mm` (radius 4 mm), inside the hollow main side gears/pivot shafts/lean hubs.
- Each drive shaft carries a `DrivePulley` (radius 55 mm, width 12 mm) at its outer end, with timing lugs.
- Pulley/belt plane: `DrivePulleyPlaneX = WheelXOffset - WheelWidth/2 - 10 mm = 490 mm` (inboard of the tire inner face at x = ±500 mm).
- Each wheel rim body has a `DrivenPulley` (radius 55 mm, width 12 mm) attached through a `DrivenPulleyMount` (radius 48 mm, length 52 mm) to the wheel hub inboard face; a `DrivenPulleyBore` (radius 21 mm) clears the fixed wheel axle; the driven pulleys are secured to the wheel hub and rotate with the wheel.
- Two parametric belt bodies (`Right_Drive_Belt` at +X, `Left_Drive_Belt` at -X; internal names `Drive_Belt_PosX`/`NegX`):
  - closed stadium loop around equal pulleys separated by `FrontWheelbasePosition = 350 mm`;
  - radial belt thickness 3 mm (inner/outer radii 55/58 mm), axial width 8 mm;
  - built from two half-ring bands plus overlapping top/bottom straight runs as one fused solid;
  - body rotates about `X_CAD` with the corresponding suspension-arm angle, so the belt loop tracks the driven wheel pulley as the arm moves.

### Configuration and documentation

- `Configurations` presets A–G drive lean/suspension-arm behavior; drive angles are independent parameters.
- Architecture and interface documentation: `src/suspension/rear/README.md` and `specs/architecture/rear-suspension-kinematics.md`.
- Media: `media/007-rear-suspension/` with stills and the 2×2 mosaic animation (`differential-internals.png`, `ring-bevel-pinion-detail.png`).

## Engineering Decisions

- The front-derived outer tilt-control differential is used because the rear suspension needs equal/opposite lean-control arm motion (`theta_left + theta_right = 0`).
- The inner bevel side gears and pinion cones/hubs form the open drive differential: side gears on ±X, pinions on ±Y carried by a rotating carrier; exact tooth geometry/contact is not modeled, consistent with the simplified gear representation.
- The ring bevel pinion is a flipped hollow truncated cone (teeth intentionally ignored). Dimensions: hole Ø43 mm matching carrier bore; top/mounting OD48 mm equal to carrier ring OD48 mm at left face `x = −3 mm`; width 8 mm (`x = −11..−3 mm`); free/bottom OD68.571 mm (radius 240/7 ≈ 34.286 mm) with slope 9/7. Straight-line contact uses input pinion slope 7/9 via small-end radius 34/9 mm (outer radius 10 mm, y span 25..33 mm). The surfaces share the exact generator line from `(−10,33,0)` to `(−34/9,25,0)`. Outer differential inner radius is 39 mm and crosspin gap ±38.286 mm to clear the 34.286 mm ring radius.
- The timing lug is on the input shaft, keeping the input pinion cone clean and avoiding lug/ring interference.
- The motor input axis is horizontal along `+Y` through the differential housing clearance hole; the differential assembly is not tilted.
- Chose equal-radius drive and driven pulleys (55 mm) so belt kinematics are simple and both pulleys have the same angular speed; the belt loop rotates rigidly with the suspension arm around the drive pulley centre because the pulley centre distance equals the arm pivot-to-wheel-centre radius `FrontWheelbasePosition = 350 mm`.
- Placed the belt/pulley plane inboard of the tire sidewall (x = ±490 mm) to keep the belt loop clear of the tire while staying inside the rim cavity radius.
- Fixed wheel axles are non-rotating and the wheel rim/spokes/tire rotate about the axle; there is no steering knuckle or fork.

## Validation

### Recompute

- `doc.recompute()` completes with no invalid/error objects.

### Geometric / kinematic checks

- Neutral state: wheel centres `(±560, 350, 225) mm`; drive pulley plane `x = ±490 mm`; belt envelope `x = ±486..±494 mm`; belt-to-tire minimum side clearance ~6 mm; fixed axle-to-wheel/pulley bore radial clearance 1 mm.
- Ring-bevel-pinion validation (line-tangency):
  - ring cone and bore fuse with `Drive_Diff_CarrierBody` as one valid solid; `doc.recompute()` has no invalid/error objects;
  - hole diameter 43 mm equals `CarrierRingBore` internal diameter (both radius 21.5 mm); top/mounting outer diameter 48 mm equals carrier ring outer diameter 48 mm; free/bottom outer diameter 68.571 mm (radius 34.286 mm); cone is flipped and widens away from carrier;
  - cone top base is mounted on the left side (`x = −11..−3 mm`) against the carrier ring left face at `x = −3 mm`;
  - slanted surface tangency: cone slope product `(9/7)(7/9)=1`; common generator segment endpoints `(−10, 33, 0)` and `(−34/9, 25, 0)` mm satisfy both cone surfaces (ring radius 33→25 mm, pinion radius 10→3.778 mm, matching |x|); `Shape.common` volume = 0 and OCC minimum distance ≈2×10⁻¹¹ mm; contact line length ≈10.135 mm, zero solid overlap;
  - outer clearance check: ring max radius 34.286 mm vs crosspin stub start ±38.286 mm gives 4 mm clearance; `DiffGearInnerRadius = 39 mm` clears the outer bevel gears (width reduced to 6 mm; clearance 4.714 mm); no ring/crosspin, ring/outer-gear, ring/housing or outer-gear/housing collisions;
  - input pinion has no lug; `Drive_Input_ShaftLug` box is at `y = 35..40 mm` on the radius-4 mm shaft, and `Drive_Input_GearBody` is one valid solid;
  - presets A–G and drive-angle checks (90°/180°/360° input; 0°/±20°/30° split): no invalid geometry and no new volume-overlap body contacts beyond the baseline structural/reference contacts (ring/pinion contact is zero-volume line tangency); no drivetrain, crosspin, outer-bevel, belt, wheel, axle or suspension collisions.
- Presets A–G collision check: only the 8 expected baseline contacts remain:
  - frame/bearing posts (2);
  - frame/differential housing (1);
  - differential housing/carrier (1);
  - pivot shaft/lean-control arm hubs (2);
  - rim/tire profile overlap (2).
  The ring/input contact is zero-volume straight-line tangency and no additional volume-overlap body contacts are present.
- Drive rotation smoke checks at `DriveInputAngle = 90°/180°/360°` and `DriveDifferentialSplitAngle = 0°/±20°/30°`: no invalid geometry, no additional drivetrain collisions, and wheel/pulley/belt envelope checks remain clear.
- Drive-shaft/pulley rotation direction: the placement axis expressions of `Left/Right_Drive_Shaft` (`Left/Right_Inner_Steering_Shaft`) use `-sin(angle/2)`, the same sign convention as the wheel rims. At 90° input with zero split, both wheels and both drive shafts map local `+Y` to the same global direction (`-Z`), so drive shafts and drive pulleys rotate in the same direction as the wheels; presets A–G/drive-angle collision checks show no contacts.
- Shock-length / tilt behavior check: neutral shock length is 281.780 mm. With pure tilt (`lean = ±15°/±30°`, `LeftSuspensionArmAngle = LeanAngle`, `RightSuspensionArmAngle = −LeanAngle`), both shock lengths remain exactly 281.780 mm. With a road offset of −12° (bump) the affected shock shortens to 252.859 mm and with +12° (droop) it extends to 308.423 mm, while the opposite shock stays 281.780 mm; the shock length depends only on the relative road-arm offset, not on lean angle. All values stay within the model limits [250, 350] mm. Configurations presets B–E use lean-following suspension arm angles of ±15°/±30°; presets F/G follow the front-view road labels used in the animation: F (left road bump) applies −12° to `RightSuspensionArmAngle` (right shock 252.859 mm, left stays 281.780 mm) and G (right road droop) applies +12° to `LeftSuspensionArmAngle` (left shock 308.423 mm, right stays 281.780 mm). Pure tilt left (+15°) gives opposite wheel-centre heights `z = 134.4 / 315.6 mm` while both shocks stay 281.780 mm; pure tilt right mirrors at `315.6 / 134.4 mm`. Road offsets move only the affected wheel and its shock; e.g., under tilt left a −12° bump raises the affected wheel from 134.4 to 206.7 mm and a +12° droop lowers the opposite wheel from 315.6 to 243.3 mm. No new body contacts were found across the tested animation phase states or presets.
- Belt body construction verified as a single valid solid per side (volume ≈ 21,156 mm³).

### Automation / animation

- `media/007-rear-suspension/rear-suspension-animation.mp4`: 25.0 s, 20 fps, 1920×1440 (2×2 mosaic of 960×720 tiles), H.264 CRF 16.
- Four views:
  1. Overall current isometric view (differential housing hidden in animation for gear visibility).
  2. Three-quarter front view.
  3. Driven diff + inverter + lean shafts: inner drive differential/ring bevel pinion/input gear/drive shafts plus semi-transparent outer rotation-inverter assembly (`Differential_Carrier`, `Diff_Pinion_Top/Bottom`, `Diff_SideGear_Left/Right`) and lean shafts (`Left/Right_Pivot_Shaft`).
  4. Opposite 3/4 overall view.
- Continuous drive motion throughout the full 25 s: `DriveInputAngle` advances at 8 revolutions/25 s and is applied wrapped into `[0°, 360°)` each frame because the FreeCAD `PropertyAngle` input clamps values above 360°. Since 360° equals 0°, the wrap introduces no visual orientation jump. `DriveDifferentialSplitAngle = ±10° sin(2πt/5)`; wheels, input shaft/lug, internal differential carrier/pinions, drive shafts and pulleys rotate throughout the entire animation. Suspension phases cover neutral, tilt left/right and left/right wheel bump/droop transitions. During pure tilt phases the suspension arm angles follow the lean-control angles (`LeftSuspensionArmAngle = +LeanAngle + leftRoadOffset`, `RightSuspensionArmAngle = −LeanAngle + rightRoadOffset`), so shock length stays constant (281.780 mm) during tilt and changes only with road offsets (−12° bump → 252.859 mm; +12° droop → 308.423 mm on the affected shock; opposite stays 281.780 mm). Animation road-side captions and Configurations F/G side data match the front-view left/right labels. Each bump/droop phase is sequenced as a discrete excursion from the base tilt: ramp to the road offset, hold, return to zero relative offset before the phase ends, then remain at the base tilt briefly before the next road event or lean transition; consecutive events never overlap.
- View 3 shows the hollow ring bevel pinion/input pinion contact; the outer rotation-inverter assembly and lean shafts are included semi-transparently (55% transparency) so the inner drive differential and orange drive shafts remain visible.
- Phase captions and view labels are burned into the mosaic.
- Stills: `neutral-overview.png`, `three-quarter-front-view.png`, `differential-internals.png` (with `ring-bevel-pinion-detail.png` copy; including semi-transparent outer rotation-inverter assembly and lean shafts), `opposite-view.png`. The animation matches the current model: suspension arms follow lean control during tilt so shocks change only with road irregularities.

## Results

- Rear CAD model: `src/suspension/rear/TILTO_Rear_Suspension.FCStd` with the same orientation as the front model and no steering hardware.
- Rear drivetrain is functionally represented as motor input gear → full open bevel differential → coaxial drive shafts → drive pulleys/belts → driven wheel-hub pulleys → wheels.
- Differential assembly is horizontal; meshing gear geometry is simplified but all required components exist and are expression-driven. The ring bevel pinion is a hollow truncated cone matching the carrier bore and touching the input pinion along an exact straight generator line; the timing lug is on the input shaft.
- Presets and drive-angle smoke checks pass without new unintended interference; the ring/input contact is zero-volume straight-line tangency.
- 2×2 multi-view animation and stills are saved under `media/007-rear-suspension/`; animation shows continuous rotation of wheels/drivetrain throughout 25 s, and the differential-internals still shows the ring bevel pinion.

## Known Limitations

- Gear teeth are not modeled. The ring gear is a plain flipped hollow truncated cone (top Ø48 mm at carrier, free bottom Ø68.571 mm, hole Ø43 mm); the slanted surface touches the input pinion along an exact straight generator (zero solid overlap, OCC min distance ≈2×10⁻¹¹ mm) with matching cone slopes and pinion small-end radius 34/9 mm. This is geometric tangency, not a solved tooth mesh. Outer bevel cone width is 6 mm for ring clearance. Tooth contact/backlash/ratio are not solved; `DriveCarrierAngle = DriveInputAngle` is a 1:1 visualization choice.
- Animation uses a wrapped `DriveInputAngle` (0–360°) to work around FreeCAD `PropertyAngle` clamping; individual part rotations are visually continuous because 360° and 0° are equivalent, but the numeric property does not accumulate beyond one revolution.
- Belt is a smooth loop without teeth, compliance, slip or tension calculation; it follows arm kinematics rigidly and does not model belt wrap/flutter.
- Internal FreeCAD Names and some parameter/constraint names retain front-derived `Steering_*` tokens; user-facing labels and docs identify the drive components.
- No motor housing, fasteners, bearings/seals, brake system, dynamic simulation, strength/fatigue calculation or physical test was performed.

## Unresolved Questions

- Final differential gear ratio and tooth geometry (including ring/input gear design).
- Final belt type, pulley grooves/teeth, tensioning and belt-width selection.
- Motor/gearbox mounting and whether the horizontal input shaft routing is kept.
- Wheel-axle bearing/hub packaging and final brake-disc placement inside the wheel.
- Whether rear suspension should retain the front-derived diagonal arm angle and minimized track width or use rear-specific geometry.

## References

- Task specification: `specs/tasks/007-rear_suspension_kinematic_refactoring.md`
- Rear README: `src/suspension/rear/README.md`
- Rear architecture: `specs/architecture/rear-suspension-kinematics.md`
- Front base model: `src/suspension/front/FrontSuspension.FCStd`
- Media: `media/007-rear-suspension/`
