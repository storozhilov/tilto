# Task 007 — Rear Suspension Kinematic Refactoring

## Summary

The previous rear suspension CAD model was retired and replaced with a new model created from the current front suspension kinematic model (`src/suspension/front/FrontSuspension.FCStd`). The new rear module uses the same orientation as the front module.

The steering-specific front drivetrain was replaced by a motor-driven belt-drive rear drivetrain:

- No steering wheel/column, steering rods, steering knuckles, arm forks or steering rotation inverter remain.
- The suspension arms carry fixed wheel axles; wheels have no steering degree of freedom and spin about the lateral axle axis.
- The differentials assembly is horizontal (`DifferentialAssemblyRotationAngle = 0°`).
- An internal motor-driven open bevel differential receives motor / input gear rotation on a horizontal `+Y` input shaft and drives two coaxial lateral drive shafts.
- A hollow truncated-cone ring bevel pinion (ring gear) is secured to the left side of the carrier ring/bore; its coaxial hole matches the carrier bore, its top outer diameter equals the carrier ring outer diameter, and its slanted outer surface touches the slanted surface of the input bevel pinion along an exact straight generator line. The timing lug has been moved from the input pinion to the input shaft.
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
- Created `Drive_Diff_CarrierBody` containing `CarrierRingGear` (outer radius 24 mm, bore 21.5 mm, width 6 mm, `x = −3..+3 mm`) and two carrier arms supporting the pinions on ±Y.
- Added the ring bevel pinion to the left side of the carrier ring/bore (`RingBevelPinion` + `RingBevelPinionBore` features in `Drive_Diff_CarrierBody`):
  - hollow truncated cone, axis `X_CAD`, width `DriveRingBevelPinionWidth = 8 mm`, spanning `x = −11..−3 mm`; top base at `x = −3 mm` is secured to the left side of the carrier ring/bore;
  - flipped cone widens away from the carrier ring: top/mounting outer radius `DriveRingBevelPinionTopRadius = 24 mm` (Ø48 mm, equal to carrier ring/bore outer diameter) at `x = −3 mm`; bottom/free-end outer radius `DriveRingBevelPinionBottomRadius = 240/7 ≈ 34.286 mm` (Ø68.571 mm) at `x = −11 mm`; outer slope `dr/dx = 9/7`;
  - coaxial cylindrical hole radius `DriveCarrierRingInnerRadius = 21.5 mm` (diameter 43 mm), exactly equal to the internal diameter of `CarrierRingBore`; cone wall thickness is 2.5 mm at the top/mounting face and 12.786 mm at the free/bottom end;
  - straight-line tangency: input pinion slope is set to `dr/dy = 7/9` by changing `DriveInputPinionInnerRadius` from 4 mm to `34/9 ≈ 3.778 mm` (outer radius 10 mm, y span 25..33 mm unchanged). With ring slope `9/7` and top base at `x = −3 mm`, the slanted surfaces share the straight generator segment from differential-local `(−10, 33, 0)` to `(−34/9 ≈ −3.778, 25, 0)` mm (length ≈10.135 mm); ring radius is 33→25 mm and pinion radius 10→3.778 mm, matching `|x|` exactly. Common solid volume is 0 and OCC minimum distance ≈2×10⁻¹¹ mm (zero-overlap tangency);
  - ring and carrier body remain one valid solid (volume ≈12,314 mm³, bbox `x = −11..+4 mm`, radial `y/z ≈ ±34.286 mm`).
- Moved the input timing lug off the bevel pinion onto the drive input shaft: internal object `Drive_Input_PinionLug` relabelled `Drive_Input_ShaftLug`, placed at `y = 35..40 mm`, `x = 3..7 mm`, `z = −2..+2 mm` on the radius-4 mm shaft (pinion spans `y = 25..33 mm`). `Drive_Input_GearBody` remains one valid solid; the pinion is free of the lug.
- Moved the two bevel pinion bodies (`Steering_Input_Shaft` / `Steering_Idler_Pinion`, relabelled `Drive_Diff_Pinion_Front` / `Drive_Diff_Pinion_Back`) from the tilt cluster into `Drive_Diff_Carrier`; their rotations about their Y axes are driven by `DrivePinionSpinAngle`.
- The two inner sun side gears remain on the coaxial drive output shaft bodies (`Right_Drive_Shaft` / `Left_Drive_Shaft`, internal names inherited) at ±X.
- Modified the outer main differential carrier: removed the old steering-inner-idler stub and split the outer carrier cross-pin into top/bottom stubs (`CarrierCrossPin` upper and `CarrierCrossPinBottom`); to clear the flipped ring cone, the stubs now start at local `z = ±38.286 mm` (`DriveRingBevelPinionBottomRadius + DriveRingBevelPinionRadialClearance = 240/7 + 4 mm`) and extend to ±74 mm, leaving a 76.571 mm central gap and 4 mm radial clearance to the 34.286 mm ring maximum radius.
- Modified the outer rotation-inverter bevel gear dimensions for radial clearance: `DiffGearInnerRadius` is increased from `27 mm` to `39 mm` (outer radius remains 45 mm, so `DiffGearFaceWidth = DiffGearOuterRadius − DiffGearInnerRadius` reduces from 18 to 6 mm); radial clearance to the ring is 4.714 mm. Outer crosspin, outer bevel gears and housing remain collision-free.
- Created horizontal motor-input App::Part `Drive_Input_Gear` (+Y axis) with `Drive_Input_GearBody` containing:
  - input pinion/cone at `y = 25..33 mm` (radii `34/9 ≈ 3.778..10 mm`), without a lug;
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
- Rewrote `src/suspension/rear/README.md` for the new architecture and the ring bevel pinion follow-up.
- Added `specs/architecture/rear-suspension-kinematics.md`.
- Created `media/007-rear-suspension/` with stills and the 2×2 mosaic animation; updated `differential-internals.png` (and copied `ring-bevel-pinion-detail.png`) for the ring bevel pinion follow-up.

## Engineering Decisions

- Retained the front-derived outer tilt-control differential because the rear suspension still needs equal/opposite lean-control arm motion (`theta_left + theta_right = 0`).
- Reused the existing inner bevel side gears and pinion cones/hubs as the open drive differential: the kinematic topology is side gears on ±X, pinions on ±Y carried by a new rotating carrier; exact tooth geometry/contact is not modeled, consistent with the existing simplified gear representation.
- Follow-up 007.01 (line-tangency update): represented the ring bevel pinion as a flipped hollow truncated cone (teeth intentionally ignored). Dimensions: hole Ø43 mm matching carrier bore; top/mounting OD48 mm equal to carrier ring OD48 mm at left face `x = −3 mm`; width 8 mm (`x = −11..−3 mm`); free/bottom OD68.571 mm (radius 240/7 ≈34.286 mm) with slope 9/7. To satisfy the required straight-line contact, adjusted input pinion slope to 7/9 via small-end radius 34/9 mm (outer radius10 and y25..33 unchanged). The surfaces now share the exact generator line from `(−10,33,0)` to `(−34/9,25,0)`. Increased outer differential inner radius from 27 to39 mm and crosspin gap from ±26 to ±38.286 mm to clear the 34.286 mm ring radius.
- Follow-up 007.01: moved the timing lug off the input pinion onto the input shaft to keep the pinion cone clean and avoid lug/ring interference; kept the input pinion cone geometry unchanged.
- Chose a horizontal motor input axis along `+Y` through the existing differential housing clearance hole; the differential assembly itself is not tilted.
- Chose equal-radius drive and driven pulleys (55 mm) so belt kinematics are simple and both pulleys have the same angular speed; the belt loop rotates rigidly with the suspension arm around the drive pulley centre because the pulley centre distance equals the arm pivot-to-wheel-centre radius `FrontWheelbasePosition = 350 mm`.
- Placed the belt/pulley plane inboard of the tire sidewall (x = ±490 mm) to keep the belt loop clear of the tire while staying inside the rim cavity radius.
- Kept fixed wheel axles non-rotating and wheel rim/spokes/tire rotating about the axle; no steering knuckle/fork remains.

## Validation

### Recompute

- `doc.recompute()` completes with no invalid/error objects.

### Geometric / kinematic checks

- Neutral state: wheel centres `(±560, 350, 225) mm`; drive pulley plane `x = ±490 mm`; belt envelope `x = ±486..±494 mm`; belt-to-tire minimum side clearance ~6 mm; fixed axle-to-wheel/pulley bore radial clearance 1 mm.
- Follow-up 007.01 ring-bevel-pinion validation (line-tangency update):
  - ring cone and bore fuse with `Drive_Diff_CarrierBody` as one valid solid; `doc.recompute()` has no invalid/error objects;
  - hole diameter 43 mm equals `CarrierRingBore` internal diameter (both radius 21.5 mm); top/mounting outer diameter 48 mm equals carrier ring outer diameter 48 mm; free/bottom outer diameter 68.571 mm (radius 34.286 mm); cone is flipped and widens away from carrier;
  - cone top base is mounted on the left side (`x = −11..−3 mm`) against the carrier ring left face at `x = −3 mm`;
  - slanted surface tangency: cone slope product `(9/7)(7/9)=1`; common generator segment endpoints `(−10, 33, 0)` and `(−34/9, 25, 0)` mm satisfy both cone surfaces (ring radius 33→25 mm, pinion radius 10→3.778 mm, matching |x|); `Shape.common` volume = 0 and OCC minimum distance ≈2×10⁻¹¹ mm; contact line length ≈10.135 mm, zero solid overlap;
  - outer clearance check: ring max radius 34.286 mm vs crosspin stub start ±38.286 mm gives 4 mm clearance; `DiffGearInnerRadius = 39 mm` clears the outer bevel gears (width reduced to 6 mm; clearance 4.714 mm); no ring/crosspin, ring/outer-gear, ring/housing or outer-gear/housing collisions;
  - input pinion has no lug; relocated `Drive_Input_ShaftLug` box is at `y = 35..40 mm` on the radius-4 mm shaft, and `Drive_Input_GearBody` remains one valid solid;
  - presets A–G and drive-angle checks (90°/180°/360° input; 0°/±20°/30° split): no invalid geometry and no new volume-overlap body contacts beyond the baseline structural/reference contacts (ring/pinion contact is zero-volume line tangency); no drivetrain, crosspin, outer-bevel, belt, wheel, axle or suspension collisions.
- Presets A–G collision check: only the 8 expected baseline contacts remain:
  - frame/bearing posts (2);
  - frame/differential housing (1);
  - differential housing/carrier (1);
  - pivot shaft/lean-control arm hubs (2);
  - rim/tire profile overlap (2).
  With the follow-up ring bevel pinion, the ring/input contact is zero-volume straight-line tangency and no additional volume-overlap body contacts are present.
- Drive rotation smoke checks at `DriveInputAngle = 90°/180°/360°` and `DriveDifferentialSplitAngle = 0°/±20°/30°`: no invalid geometry, no additional drivetrain collisions, and wheel/pulley/belt envelope checks remain clear.
- Drive-shaft/pulley rotation-direction fix: the placement axis expressions of `Left/Right_Drive_Shaft` (`Left/Right_Inner_Steering_Shaft`) used `+sin(angle/2)` while the wheel rims use `-sin(angle/2)`, making drive shafts and drive pulleys rotate backwards relative to the wheels; both drive-shaft axes were changed to `-sin(angle/2)`. At 90° input with zero split, both wheels and both drive shafts now map local `+Y` to the same global direction (`-Z`), and presets A–G/drive-angle collision checks still show no new contacts.
- Shock-length / tilt behavior check: neutral shock length is 281.780 mm. With pure tilt (`lean = ±15°/±30°`, `LeftSuspensionArmAngle = LeanAngle`, `RightSuspensionArmAngle = −LeanAngle`), both shock lengths remain exactly 281.780 mm. With a road offset of −12° (bump) the affected shock shortens to 252.859 mm and with +12° (droop) it extends to 308.423 mm, while the opposite shock stays 281.780 mm; the shock length depends only on the relative road-arm offset, not on lean angle. All values stay within the model limits [250, 350] mm. Configurations presets B–E were corrected from ±12°/±24° suspension angles to the lean-following ±15°/±30° values; presets F/G were exchanged to match the front-view road labels used in the animation: F (left road bump) applies −12° to `RightSuspensionArmAngle` (right shock 252.859 mm, left stays 281.780 mm) and G (right road droop) applies +12° to `LeftSuspensionArmAngle` (left shock 308.423 mm, right stays 281.780 mm). Pure tilt left (+15°) gives opposite wheel-centre heights `z = 134.4 / 315.6 mm` while both shocks stay 281.780 mm; pure tilt right mirrors at `315.6 / 134.4 mm`. Road offsets move only the affected wheel and its shock; e.g., under tilt left a −12° bump raises the affected wheel from 134.4 to 206.7 mm and a +12° droop lowers the opposite wheel from 315.6 to 243.3 mm. No new body contacts were found across the tested animation phase states or presets.
- Belt body construction verified as a single valid solid per side (volume ≈ 21,156 mm³).

### Automation / animation

- `media/007-rear-suspension/rear-suspension-animation.mp4`: 25.0 s, 20 fps, 1920×1440 (2×2 mosaic of 960×720 tiles), H.264 CRF 16.
- Four views:
  1. Overall current isometric view (differential housing hidden in animation for gear visibility).
  2. Three-quarter front view (replaces the previous belt-drive/wheel close-up).
  3. Driven diff + inverter + lean shafts: inner drive differential/ring bevel pinion/input gear/drive shafts plus semi-transparent outer rotation-inverter assembly (`Differential_Carrier`, `Diff_Pinion_Top/Bottom`, `Diff_SideGear_Left/Right`) and lean shafts (`Left/Right_Pivot_Shaft`).
  4. Opposite 3/4 overall view.
- Continuous drive motion throughout the full 25 s: `DriveInputAngle` advances at 8 revolutions/25 s and is applied wrapped into `[0°, 360°)` each frame because the FreeCAD `PropertyAngle` input clamps values above 360° (the previous animation stopped when it reached 360° at ~6.25 s). Since 360° equals 0°, the wrap introduces no visual orientation jump. `DriveDifferentialSplitAngle = ±10° sin(2πt/5)`; wheels, input shaft/lug, internal differential carrier/pinions, drive shafts and pulleys rotate throughout the entire animation. Suspension phases cover neutral, tilt left/right and left/right wheel bump/droop transitions. During pure tilt phases the suspension arm angles follow the lean-control angles (`LeftSuspensionArmAngle = +LeanAngle + leftRoadOffset`, `RightSuspensionArmAngle = −LeanAngle + rightRoadOffset`), so shock length stays constant (281.780 mm) during tilt and changes only with road offsets (−12° bump → 252.859 mm; +12° droop → 308.423 mm on the affected shock; opposite stays 281.780 mm). Animation road-side captions and Configurations F/G side data were exchanged to match the front-view left/right labels. Each bump/droop phase is sequenced as a discrete excursion from the base tilt: ramp to the road offset, hold, return to zero relative offset before the phase ends, then remain at the base tilt briefly before the next road event or lean transition; consecutive events never overlap.
- View 3 camera was updated for the current hollow ring bevel pinion/input pinion contact; the outer rotation-inverter assembly and lean shafts are included semi-transparently (55% transparency) so the inner drive differential and orange drive shafts remain visible.
- Phase captions and view labels are burned into the mosaic.
- Stills: `neutral-overview.png`, `three-quarter-front-view.png`, updated `differential-internals.png` (with `ring-bevel-pinion-detail.png` copy; now including semi-transparent outer rotation-inverter assembly and lean shafts), `opposite-view.png`. The animation was regenerated from the current model after the ring-bevel-pinion follow-up, continuous-motion fix, drive-shaft direction fix, view-3 content update, view-2 three-quarter front view replacement, and lean/shock animation correction (suspension arms follow lean control during tilt so shocks change only with road irregularities).

## Results

- New rear CAD model exists at `src/suspension/rear/TILTO_Rear_Suspension.FCStd` with the same orientation as the front model and no steering hardware.
- Rear drivetrain is functionally represented as motor input gear → full open bevel differential → coaxial drive shafts → drive pulleys/belts → driven wheel-hub pulleys → wheels.
- Differential assembly is horizontal; meshing gear geometry is simplified but all required components exist and are expression-driven. The ring bevel pinion is a hollow truncated cone matching the carrier bore and touching the input pinion along an exact straight generator line; the input shaft lug is relocated off the pinion.
- Presets and drive-angle smoke checks pass without new unintended interference; the ring/input contact is zero-volume straight-line tangency.
- 2×2 multi-view animation and stills are saved under `media/007-rear-suspension/`; animation shows continuous rotation of wheels/drivetrain throughout 25 s, and differential-internals still updated for the ring follow-up.

## Known Limitations

- Gear teeth are not modeled. Follow-up 007.01 intentionally represents the ring gear as a plain flipped hollow truncated cone (top Ø48 mm at carrier, free bottom Ø68.571 mm, hole Ø43 mm); the slanted surface touches the input pinion along an exact straight generator (zero solid overlap, OCC min distance ≈2×10⁻¹¹ mm), achieved by matching cone slopes and adjusting pinion small-end radius from 4 to 34/9 mm. This is geometric tangency, not a solved tooth mesh. Outer bevel cone width is reduced to 6 mm for ring clearance. Tooth contact/backlash/ratio are not solved; `DriveCarrierAngle = DriveInputAngle` is a 1:1 visualization choice.
- Animation uses a wrapped `DriveInputAngle` (0–360°) to work around FreeCAD `PropertyAngle` clamping; individual part rotations are visually continuous because 360° and 0° are equivalent, but the numeric property does not accumulate beyond one revolution.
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
