# Rear Suspension Kinematics — Accepted Architecture Decisions

## 1. Orientation and base architecture

The rear suspension module is derived from the latest front suspension model and has the **same orientation** as the front model. It retains the front-derived frame, horizontal differential housing, diagonal suspension arms, independent lean-control arms, flipped shocks, wheels/tires and narrow 1120 mm track.

- `+X_CAD`: lateral, **vehicle-left** (`Left_*` objects); `-X_CAD` is vehicle-right.
- `+Y_CAD`: longitudinal axis pointing **aft**; **vehicle forward = `-Y_CAD`** (same convention as the front module).
- `+Z_CAD`: vertical up.
- Vehicle mapping: `X_V = -Y_CAD`, `Y_V = +X_CAD`, `Z_V = +Z_CAD`.
- `DifferentialAssemblyRotationAngle = 0°`: the differential assembly remains horizontal (no 25° steering-column tilt).
- Suspension arm hubs at `x = ±PivotXOffset = ±286.79 mm`; wheel/axle end stations at `x = ±ForkEyeXOffset = ±450 mm`, `y = +FrontWheelbasePosition = +350 mm` (aft of the pivot, so the lean-control shafts at `y ≈ 0` are forward of the wheel plane, as in the front module).
- Wheel centres at `x = ±WheelXOffset = ±560 mm`; track `1120 mm`.
- **Assembly consequence:** front and rear modules have the same orientation and are placed in a vehicle assembly with no relative rotation (translations only). Because both axles sit at `+FrontWheelbasePosition` aft of their pivots, the **pivot spacing equals the wheelbase**.
- **Open question:** the rear `Drive_Input_Gear` sits on `+Y_CAD`, i.e. on the **aft** side under this convention, so the motor would mount at the vehicle tail. Whether this is the intended drivetrain packaging has not been decided.

## 2. Suspension and fixed wheel axle

- Independent suspension arm motion (`Left/RightSuspensionArmAngle`).
- No steering knuckles, steering rods, arm forks or kingpin bores.
- Each suspension-arm beam extends to the arm-end axle station. A fixed `WheelAxleBoss` and `WheelAxle` are rigidly attached to the arm:
  - `WheelAxleBossRadius = 28 mm`, `WheelAxleBossLength = 40 mm`;
  - axle radius 20 mm, length 150 mm, spanning from `WheelAxleInboardOffset = 10 mm` inward to `WheelCarrierLateralOffset + WheelHubWidth/2 + 5 = 140 mm` outboard of the arm-end station.
- Wheel hub bore radius 21 mm rotates on the fixed 20 mm axle (1 mm radial clearance).
- Wheel/tire placement depends only on the suspension-arm angle and spin about lateral X; there is no steering DOF.

## 3. Internal full differential

The outer main differential is the lean-control mechanism (`LeftArmAngle = +LeanAngle`, `RightArmAngle = −LeanAngle`). Inside it is an open drive differential:

- `Drive_Diff_Carrier` rotates about `X_CAD` by `DriveCarrierAngle = DriveInputAngle` (1:1 visualisation; gear ratio not solved) at differential centre `(0,0,AxleHeight)`.
- `Drive_Diff_CarrierBody` contains the carrier ring, two carrier arms supporting the pinions on ±Y, and the ring bevel pinion (hollow truncated cone):
  - carrier ring: `CarrierRingGear` outer radius `DriveCarrierRingOuterRadius = 24 mm`, bore `DriveCarrierRingInnerRadius = 21.5 mm` (`CarrierRingBore`), width `DriveCarrierRingWidth = 6 mm`, centred at the differential origin (`x = −3..+3 mm`);
  - ring bevel pinion: `RingBevelPinion` + `RingBevelPinionBore`; axis `X_CAD`, width `DriveRingBevelPinionWidth = 8 mm`, spanning `x = −11..−3 mm`; top/mounting base at `x = −3 mm` coincides with the left side of the carrier ring/bore;
  - cone is flipped to widen away from the carrier ring: top/mounting base at `x = −3 mm` has outer radius `DriveRingBevelPinionTopRadius = 24 mm` (Ø48 mm, equal to the carrier ring/bore outer diameter), secured to the carrier ring left face; bottom/free end at `x = −11 mm` has outer radius `DriveRingBevelPinionBottomRadius = 240/7 ≈ 34.286 mm` (Ø68.571 mm); outer slope `dr/dx = 9/7` (widens leftward);
  - cone coaxial hole radius `DriveCarrierRingInnerRadius = 21.5 mm` (Ø43 mm), equal to the internal diameter of `CarrierRingBore`, so the bore is continuous through carrier ring and cone;
  - cone wall thickness is 2.5 mm at the top/mounting face and 12.786 mm at the free/bottom end;
  - **straight-line tangency:** the input pinion cone slope is set to `dr/dy = 7/9` by adjusting `DriveInputPinionInnerRadius` to `34/9 ≈ 3.778 mm` (outer radius 10 mm and y span 25..33 mm unchanged). With the ring cone slope `9/7`, perpendicular axes, and top base at `x = −3 mm`, the two sloped surfaces share the straight generator segment from differential-local `(x, y, z) = (−10, 33, 0)` to `(−34/9 ≈ −3.778, 25, 0)` mm (length ≈10.135 mm). Ring radius there is 33→25 mm and pinion radius is 10→3.778 mm, matching `|x|`; common solid volume is 0 and OCC minimum distance ≈2×10⁻¹¹ mm;
  - ring and carrier body fuse into one valid solid (volume ≈12,314 mm³, bbox `x = −11..+4 mm`, radial `y/z ≈ ±34.286 mm`).
- Two bevel pinion bodies `Drive_Diff_Pinion_Front` / `Drive_Diff_Pinion_Back` (internal names `Steering_Input_Shaft` / `Steering_Idler_Pinion`) are children of `Drive_Diff_Carrier` at ±Y and spin about their Y axes by `DrivePinionSpinAngle`.
- Inner side gears are the front inner sun cones/hubs on the coaxial output shafts (`Right_Drive_Shaft`, `Left_Drive_Shaft`) on ±X.
- Motor input `Drive_Input_Gear` is horizontal on +Y, rotating about Y by `DriveInputAngle`. `Drive_Input_GearBody` contains:
  - input pinion `Drive_Input_Pinion` at `y = 25..33 mm`, radii `34/9 ≈ 3.778..10 mm` (no lug);
  - input shaft `Drive_Input_ShaftCylinder`, radius 4 mm along +Y, through the differential-housing clearance hole;
  - timing lug internal object `Drive_Input_PinionLug` (label `Drive_Input_ShaftLug`) relocated onto the shaft at `y = 35..40 mm`, `x = 3..7 mm`, `z = −2..+2 mm`.
- Differential constraints:
  - `DriveCarrierAngle = DriveInputAngle`;
  - `DriveLeftOutputAngle = DriveCarrierAngle + DriveDifferentialSplitAngle`;
  - `DriveRightOutputAngle = DriveCarrierAngle − DriveDifferentialSplitAngle`;
  - `DrivePinionSpinAngle = DriveDifferentialSplitAngle × DriveDifferentialPinionRatio`.
- Outer main differential clearance is increased for the 34.286 mm ring bottom radius: `DiffGearInnerRadius` = 39 mm, `DiffGearOuterRadius` = 45 mm, so `DiffGearFaceWidth = DiffGearOuterRadius − DiffGearInnerRadius = 6 mm`; radial clearance to the ring is 4.714 mm.
- Outer main differential carrier crosspin is split into top/bottom stubs (`CarrierCrossPin`, `CarrierCrossPinBottom`) spanning local `±38.286..±74 mm`; the 76.571 mm central gap gives 4 mm radial clearance to the ring cone's 34.286 mm maximum radius. Start radius is `DriveRingBevelPinionBottomRadius + DriveRingBevelPinionRadialClearance = 240/7 + 4 mm`.

## 4. Drive shafts, pulleys and belts

- Drive shafts are the coaxial inner output shafts, radius 4 mm, inside hollow main side gears/pivot shafts/lean hubs, extending to `DriveShaftOutboardOffset = 496 mm`.
- Drive pulleys at shaft outboard ends: radius 55 mm, width 12 mm, at centre plane `DrivePulleyPlaneX = WheelXOffset − WheelWidth/2 − 10 mm = 490 mm` (inboard of tire inner face at ±500 mm).
- Driven pulleys on each wheel hub: radius 55 mm, width 12 mm, same plane, connected through a radius-48 mm, length-52 mm mount to the hub inboard face; bore radius 21 mm clears the fixed wheel axle.
- Belts (`Right_Drive_Belt`, `Left_Drive_Belt`): closed stadium loops around equal-radius pulleys separated by `FrontWheelbasePosition = 350 mm`, radial thickness 3 mm (radii 55..58 mm), axial width `DriveBeltWidth = 8 mm`; built as fused half-ring bands plus straight runs. Each belt body is placed at the drive pulley axis and rotates about X with the corresponding suspension-arm angle, following the wheel-end pulley.
- Wheels and driven pulleys rotate by the respective output angle (`Right/LeftWheelSpinAngle`). Drive shafts/pulleys use the same `-sin(angle/2)` placement-axis sign convention as wheel rims, so drive shafts and drive pulleys rotate in the same direction as the wheels/belts.
- The belt-to-tire side clearance is 6 mm neutral; axle/bore clearance is 1 mm.

## 5. Validation and limitations

- Recompute has no invalid/error objects.
- Presets A–G and drive-angle checks (90°/180°/360° input; 0°/±20°/30° split): no new volume-overlap contacts beyond the baseline structural/reference contacts; no collisions involving crosspin stubs, outer bevel gears, inner differential pinions/side gears, belts, pulleys, wheels, axles or suspension arms. The ring/pinion contact is a zero-volume straight line, not a solid overlap.
- Ring bevel pinion packaging: hole diameter 43 mm equals carrier bore diameter; top/mounting OD 48 mm equals carrier ring OD 48 mm; free/bottom OD 68.571 mm (radius 34.286 mm); left-side mounting at `x = −3 mm`; ring max radius 34.286 mm clears crosspin stubs starting at ±38.286 mm by 4 mm; outer bevel inner radius 39 mm clears the ring by 4.714 mm.
- Straight-line tangency check: slope product (9/7)(7/9)=1, common generator endpoints `(−10, 33, 0)` and `(−34/9, 25, 0)` mm satisfy both cone surface equations; OCC min distance ≈2×10⁻¹¹ mm and common solid volume 0.
- The input pinion is lug-free; the shaft lug is at `y = 35..40 mm` and `Drive_Input_GearBody` remains one valid solid.
- Gear teeth are intentionally not modeled for the ring bevel pinion (plain hollow truncated cone); the straight-line tangent contact is geometric only, not a tooth-contact/backlash/ratio solution. Belts have no compliance/teeth/tension model, and no dynamic/strength validation was performed.
