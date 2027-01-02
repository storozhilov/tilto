# Front Suspension Kinematics — Accepted Architecture Decisions

## Scope

This document records architecture decisions accepted for the TILTO front suspension concept derived from the rear suspension model (`src/suspension/rear/TILTO_Rear_Suspension.FCStd`).

## Decisions

### 0. Module orientation and vehicle-forward convention

The front module's CAD frame uses **vehicle forward = `-Y_CAD`** (`+Y_CAD` points aft). This is the only convention consistent with the model geometry: the steering column inclines aft/up toward the driver to `y_CAD ≈ +890 mm` (behind the wheels) and the frame/cabin-side structure sits ahead of the pivot at `-Y_CAD`.

- Lean-control shafts (pivot axis, `y_CAD ≈ 0`) are **forward of the wheel plane**. The front wheels sit at `+FrontWheelbasePosition` (default +350 mm) **aft** of the pivot.
- The frame upper beam and cabin-side structure sit **forward** of the pivot at `-Y_CAD`.
- Vehicle-left is `x_CAD = +ForkEyeXOffset`, vehicle-right is `x_CAD = -ForkEyeXOffset` (`Left_*` objects are at `+X_CAD`); left-right convention: `Y_V = +X_CAD`.
- Vehicle mapping: `X_V = -Y_CAD`, `Y_V = +X_CAD`, `Z_V = +Z_CAD`.
- Positive `LeanAngle` is left lean (left wheel down / right wheel up); positive `SteeringAngle` is steer left.
- The steering input shaft and its wheel extend along the steering column; the differential housing/carrier/pinions/steering input and idler pinions are rotated about the lean-arm lateral `X_CAD` axle by `DifferentialAssemblyRotationAngle = SteeringColumnAngle = 25°`, so the steering column is inclined 25° above horizontal **aft/up toward the driver** from the differential centre.

Front and rear modules have the **same orientation** (see `rear-suspension-kinematics.md` §1): they are assembled with no relative rotation (translations only).

### 0a. Steering column height and wheel size

`SteeringColumnAngle = 25°`, `SteeringWheelHeightAboveFrameLowest = 600 mm`, `FrameLowestPointZ = 40 mm`, `SteeringWheelDiameter = 360 mm`. `SteeringInputShaftEndOffset` is derived as `(FrameLowestPointZ + SteeringWheelHeightAboveFrameLowest - AxleHeight) / sin(SteeringColumnAngle) = 981.97 mm`, placing the wheel centre at `y ≈ +889.97 mm`, `z = 640 mm` (600 mm above the frame lowest point). The steering-wheel torus outer diameter is 360 mm. The rotated assembly clears the frame at the validated presets.

### 1. Front suspension is a rear-derived architecture

The front module preserves the rear frame, main differential housing/carrier/side gears/pinions, lean-control arms, suspension arms, bearing supports, shock absorbers, wheels and tires. Front-specific additions are:

- Nested inner steering differential inside the main differential.
- Coaxial steering output shafts inside hollow main tilt output shafts.
- Steering-shaft end levers and steering rods.
- Steering knuckles at the wheel ends.

### 2. Body-to-wheel lean relationship is fixed at 1:1 in this architecture

The main tilt-control differential is an equal-side-gear counter-rotation mechanism (`theta_left + theta_right = 0`). Its outputs drive left and right lean-control arms in opposite directions. The lean-control arms act on the independently pivoting suspension arms through shock absorbers.

Consequences:

- The driven wheels do not have a separate camber/lean degree of freedom relative to the suspension arms; wheel planes remain upright in the CAD frame as the arms move.
- The `LeanAngle` presets represent chassis/body lean relative to the wheels through opposite left/right arm deflection, not independent wheel camber.
- A configurable `front_wheel_lean_ratio` different from 1.0 is **not implemented** and is not an independent parameter of this architecture. Changing the frame-to-wheel lean ratio would require changing the mechanical linkage/lever arrangement or adding a separate camber actuator.
- `front_wheel_lean_ratio` is therefore treated as fixed by the current architecture (1.0) rather than as an editable DOF.

### 3. Independent longitudinal wheel-position parameter

`Parameters.FrontWheelbasePosition` is an independent longitudinal dimension from the suspension pivot axis to the front wheel/fork-centre station (provisional default 350 mm). It is separate from `Parameters.SuspensionArmLength`.

### 3a. Diagonal suspension arms and narrowed pivot stations

The arm hubs are inboard of the fork eye centres, which are at `x_CAD = ±ForkEyeXOffset = ±450 mm` and `y_CAD = +FrontWheelbasePosition = +350 mm` (centre spacing 900 mm). `ArmDiagonalOffset = FrontWheelbasePosition * tan(MaxSteeringAngle) = 163.21 mm`, giving `PivotXOffset = ForkEyeXOffset - ArmDiagonalOffset = 286.79 mm` and `SuspensionArmPivotSpacing = 2 * PivotXOffset = 573.58 mm`. The suspension-arm centreline therefore makes `MaxSteeringAngle = 25°` with the vehicle longitudinal axis in the horizontal plane. Arm beams are diagonal boxes from the hub to the fork bridge; fork cheeks/bridge/bore are offset by `ArmDiagonalOffset`. Frame bearing posts are at `FrameBearingXOffset = PivotXOffset - FrameBearingInboardOffset = 136.79 mm` (spacing 273.58 mm). Shock lower clevises are at arm-local `ShockLateralOffset = 57 mm`, on the internal side of the diagonal arm beam; the support bracket connects the diagonal beam to the beam-side shock ear without crossing the shock barrel. Shock barrels are at the upper ends and piston rods at the lower ends (shocks installed upside-down); the lean-arm fork slot is 34 mm wide in a 44 mm plate with its bottom positioned to clear the barrel. Steering output shaft outboard ends and steering-rod lever eyes are at `SteeringShaftOutboardOffset = PivotXOffset + LeanArmHubOutboardReach + 10 mm = 375.79 mm`, putting the steering rods close to the longitudinal centreline (neutral rod length 350.3 mm). The wheel track is `TrackWidth = 1120 mm` (`WheelXOffset = 560 mm`, `WheelCarrierLateralOffset = 110 mm`) with 33 mm minimum tire-to-suspension-arm clearance at ±25° steering; the radius-38 knuckle flange sits at 63–75 mm axial offset inside the rim cavity (inner radius 122 mm) with 10 mm clearance to the wheel hub, and the knuckle axle stub spans from the 45 mm spindle station to 130 mm. The lean-control arm hub extends by `LeanArmHubOutboardReach = ShockLateralOffset + LeanArmPlateThickness/2 = 79 mm` (hub length 124 mm, inboard reach 45 mm), and the main pivot/lean shaft length is `DiffShaftLength = 308.79 mm`; the hub outer face and lean-arm plate outer face are coplanar at `x_CAD = ±365.79 mm` (merged planar outer face).

It drives:

- Suspension arm beam length and wheel-end boss longitudinal station.
- Steering knuckle longitudinal/vertical station along the arm rotation arc.
- Wheel rim/tire longitudinal/vertical placement.
- Steering rod endpoint coordinates and length.

Changing `FrontWheelbasePosition` updates these together without editing suspension arm angles.

### 4. Steering knuckle rotates about a vertical steering axis

Each steering knuckle pivots about the tilted fork kingpin axis at the arm wheel-end point (`x_CAD = ±ForkEyeXOffset`, `y_CAD = +FrontWheelbasePosition * cos(α)`, `z_CAD = AxleHeight - FrontWheelbasePosition * sin(α)`); its orientation is `Rx(-α) * Rz(180° + θ)`, so the kingpin axis always passes through both fork eye centres. An explicit vertical (fork-frame) kingpin is included in each knuckle; the wheel is attached to the knuckle axle stub and steers with the knuckle about this axis. The inner steering inverter outputs are counter-rotating steering shafts; end levers and steering rods convert this motion to same-direction knuckle rotation at both wheels.

### 4a. Lean-control arm plate orientation and fork

Lean-control arm side plates are vertical in the neutral position. This is achieved by `ShockUpperMountY = 0 mm` and `ShockUpperMountZ = 150 mm`, giving `LeanArmPlateAngle = 90°`. `LeanArmDistalExtension` is not a free parameter; the plate length is `LeanArmPlateLength = sqrt(ShockUpperMountY^2 + ShockUpperMountZ^2) + ShockEyeOuterRadius + 3 mm = 168 mm`, retaining fork material above the shock eye while staying vertical in neutral. Shock lengths are 281.8 mm neutral and 252.9-308.4 mm at the presets, within the provisional 250-350 mm range. Shock absorber stroke should be rechecked if bump travel limits become a constraint.

Each lean-control arm uses a single main plate (`LeanArmPlateThickness = 44 mm`, root clearance 10 mm, 168 mm length) ending in an integrated fork at the shock absorber mount end (`LeanArmForkSlotWidth = 34 mm`, two 5 mm fork cheeks); the slot bottom is at `ShockUpperMountZ - ShockEyeOuterRadius - 10 mm - ShockBarrelOuterRadius - 9 mm` to clear the shock barrel. The shock absorber upper eye is mounted in the fork slot on a pin (`ShockMountPinRadius = 6 mm`) passing through the fork ear holes. The shock barrel is at the upper end and the piston rod extends from the lower eye.

### 4b. Suspension-arm wheel-end kingpin fork

The suspension-arm end is a fork for a vertical kingpin: two horizontal annular cheeks (`ArmEndBossRadius = 36 mm`, eye bore diameter 31 mm / `ArmForkHoleRadius = 15.5 mm`, `ArmForkCheekThickness = 15 mm`, inner gap `ArmForkCheekGap = 60 mm`) are joined to the arm beam by a rear bridge (`ArmForkBridge`); the arm beam ends at `FrontWheelbasePosition - ArmEndBossRadius` to clear the eye/spindle. The knuckle vertical kingpin (`SteeringKnucklePinRadius = 15 mm`, 30 mm diameter, length 115 mm = 60 mm steering-arm drop + 30 mm half-gap + 15 mm cheek + 10 mm overhang) passes through both fork cheeks; its lower end reaches the steering-arm level at `z = -60 mm`. The knuckle spindle is 30 mm diameter (`SteeringKnuckleSpindleRadius = 15 mm`) and only extends 45 mm outboard from the kingpin axis to the axle stub/flange. A horizontal steering arm cylinder (`SteeringKnuckleArmRadius = 10 mm`, 20 mm diameter, length 60 mm) at `z = -SteeringKnuckleArmDrop = -60 mm` connects the lower kingpin to the steering eye. The knuckle is not world-vertical during arm motion: its placement rotation is `Rx(-α) * Rz(180° + θ)` (arm angle `α`, knuckle steer angle `θ`), so the kingpin/steering axis always coincides with the line through the two fork eye centres; wheel rims/tires and steering-rod eye endpoints follow the same transform. The 31 mm eye clears the 30 mm kingpin with 0.5 mm radial clearance, and presets A-G plus a ±24° arm / ±25° steering sweep have zero arm-knuckle intersection.

### 5. Steering and tilt controls are independent

- Main tilt path: `LeanAngle` → main differential → opposite lean-control arms.
- Steering path: `SteeringAngle` → inner steering inverter → steering output shafts → end levers → steering rods → steering knuckles.
- Changing steering does not change tilt outputs; changing lean/suspension does not change steering shaft angles.

## Related documents

- `specs/tasks/005-front_suspension_kinematic_architecture.md`
- `src/suspension/front/README.md`
- `reports/engineering/FRONT_SUSPENSION_ENGINEERING_REPORT.md`
