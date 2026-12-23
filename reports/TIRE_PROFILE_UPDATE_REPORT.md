# TILTO Rear Suspension — Motorcycle-Profile Tire Update

Updated model: `TILTO_Rear_Suspension.FCStd`  
Previous model backup: `TILTO_Rear_Suspension_BEFORE_MOTO_TIRES.FCStd`  
Earlier architecture backup retained: `TILTO_Rear_Suspension_ORIGINAL_BACKUP.FCStd`

## 1. Change summary

The previous tires were simple automotive-style cylindrical rings (constant rectangular cross-section: 450 mm OD, 120 mm width, 150 mm inner radius). Both rear tires were replaced with parametric motorcycle-style tires having a rounded, revolved cross-section.

Preserved unchanged:

- Rear suspension arms, lean-control arms, bearing supports, pivot shafts, shock absorbers and all kinematic expressions.
- Differential mechanism and differential constraint `theta_left + theta_right = 0`.
- Wheel carrier geometry and placement expressions.
- Existing rim geometry, hub geometry, rim width and rim outer radius.
- Overall wheel diameter (`WheelDiameter = 450 mm`) and maximum tire width (`WheelWidth = 120 mm`).

## 2. Tire cross-section geometry

Each tire is a native `Part::Revolution` of a closed, fully constrained `Sketcher::SketchObject` profile. The profile is symmetric about the wheel centre plane (axial X model coordinate) and is revolved 360° about the wheel axle X axis.

The section consists of:

1. A **crown arc** of radius `TireCrownRadius` across the central tread region.
2. Two symmetric **shoulder/sidewall arcs** of radius `TireShoulderRadius`, tangent to the crown arc at the shoulders, passing through maximum tire width and continuing down with a smooth rounded sidewall to the bead.
3. A straight inner bead line at `TireBeadRadius`, which meets the existing rim bead/barrel region.

There is no flat automotive tread surface: the crown is circularly curved and blends continuously into the rounded shoulders and sidewalls.

### Default profile values

| Parameter | Value | Role |
|---|---:|---|
| `WheelDiameter` | 450 mm | Preserved nominal tire outer diameter |
| `WheelRadius` | 225 mm | Derived outer radius |
| `WheelWidth` | 120 mm | Preserved maximum tire width |
| `TireCrownRadius` | 150 mm | Adjustable crown curvature parameter |
| `TireShoulderRadius` | 40 mm | Adjustable shoulder/sidewall arc curvature |
| `TireBeadRadius` | 150 mm | Follows existing `WheelTireInnerRadius` |
| `TireBeadHalfWidth` | ≈42.36 mm | Derived bead half-width at bead radius |
| `TireShoulderSweepAngle` | ≈135.54° | Derived shoulder/sidewall arc sweep |
| `TireRimDiameter` | 304 mm | Derived from preserved rim outer radius 152 mm |

### Parametric editability

The tire profile sketches are fully constrained (`DoF = 0`, no redundant or conflicting constraints). Changing `Parameters.TireCrownRadius`, `Parameters.TireShoulderRadius` or `Parameters.WheelWidth` updates both tire sketches and both revolved tires on recompute. Parameter changes were tested for several crown/shoulder radius combinations and the tire remained valid with one solid.

For the default 450 mm × 120 mm tire and 150 mm bead radius, `TireShoulderRadius` must remain below 60 mm and large enough to reach the bead radius from the shoulder arc center; the valid range is approximately 36–60 mm over practical crown radii (150–350 mm). `TireCrownRadius` must exceed `TireShoulderRadius`. These limits are also noted in the `Parameters.Notes` property.

### Rim diameter note

The task listed a provisional 17-inch rim diameter. The existing rim geometry defines an outer radius of 152 mm (304 mm diameter), and the task also requires preserving existing hub/rim geometry and the 450 mm overall tire diameter. A 431.8 mm 17-inch rim would leave only 9.1 mm total radial tire section and conflict with the preserved rim/hub. Therefore the existing rim geometry was preserved and `TireRimDiameter = 2 * WheelRimOuterRadius = 304 mm` is reported explicitly as a derived parameter.

## 3. Wheel assembly and document organization

Each wheel is now represented with the requested nested structure while preserving the existing rim/carrier objects:

```text
Left_Assembly
  Left_Wheel                    (group, label Left_Wheel)
    Left_Wheel_Rim              (existing rim Body, label Left_Rim, geometry unchanged)
    Left_Tire                   (Part::Revolution, label Left_Tire)
    Left_Tire_Profile           (Sketcher::SketchObject, invisible construction profile)
  ...
Right_Assembly
  Right_Wheel
    Right_Wheel_Rim             (existing rim Body, label Right_Rim, geometry unchanged)
    Right_Tire                  (Part::Revolution, label Right_Tire)
    Right_Tire_Profile
  ...
```

- Tires remain concentric with their rims: both tire and rim bodies share identical dynamic placement expressions and centres (`delta = 0.0 mm` in neutral and all configurations).
- Tires follow the suspension arm angle via the same placement expressions as the rims (`LeftSuspensionArmAngle` / `RightSuspensionArmAngle`).
- Rim geometry and wheel carrier geometry were not edited; the existing rim width, spokes, hub bore, wheel carrier and axle stub remain as before.
- Obstacle/clearance envelope: the new rounded tire stays within the previous cylindrical tire envelope (outer radius 225 mm, width 120 mm, inner bead radius 150 mm), so clearances to arms, shocks, carriers and frame are maintained.

## 4. Kinematic and geometric validation

The existing differential and suspension kinematics were revalidated after the tire update:

| Configuration | Lean-control angle | Left suspension arm | Right suspension arm | Left shock (mm) | Right shock (mm) |
|---|---:|---:|---:|---:|---:|
| Neutral (A) | 0° | 0° | 0° | 305.94 | 305.94 |
| Positive lean 15° (B) | +15° | +12° | −12° | 302.28 | 309.46 |
| Maximum positive lean 30° (C) | +30° | +24° | −24° | 298.48 | 312.84 |
| Negative lean 15° (D) | −15° | −12° | +12° | 309.46 | 302.28 |
| Maximum negative lean 30° (E) | −30° | −24° | +24° | 312.84 | 298.48 |
| Road irregularity left (F) | 0° | −12° | 0° | 290.50 | 305.94 |
| Road irregularity right (G) | 0° | 0° | +12° | 305.94 | 319.15 |

Checks performed:

- Tire cross-section sketches fully constrained (`DoF = 0`), closed single-wire profiles.
- Both tires valid single solids after each parameter edit.
- Tire and rim centres coincident in all configurations.
- Differential constraint satisfied (`theta_left + theta_right = 0`).
- Shock lengths remain within 250–350 mm limits.
- Pairwise solid interference checks at configurations A–G returned **zero unintended intersections** with the new tires included.
- Tire outer silhouette checked at zero lean, 15° lean and 30° lean configurations.

### Contact patch

No physical tire contact-patch solver or ground-contact mechanics model was implemented. The rounded profile is designed for progressive migration of contact from the crown toward the shoulders as the wheel leans, but no contact patch size/pressure was calculated or claimed. Approximate contact-patch markers were therefore not added to the model. This remains a dynamic/contact-mechanics task for a subsequent simulation stage.

## 5. Screenshots

Located in `screenshots_motorcycle_tires/`:

1. `01_tire_profile_closeup.png` — close-up of the mounted rounded tire profile, rim and suspension arm.
2. `02_both_rear_wheels_neutral.png` — both rear wheels and rear suspension in neutral.
3. `03_rear_suspension_15deg_lean.png` — 15° lean configuration.
4. `04_rear_suspension_30deg_lean.png` — 30° lean configuration.
5. `05_tire_cross_section_front_view.png` — isolated tire front view showing width/rounded crown silhouette.
6. `06_tire_cross_section_side_view.png` — tire and rim side view.
7. `07_tire_profile_isolated_3q.png` — isolated tire 3/4 view of the rounded toroidal profile.
8. `08_tire_cross_section_profile_sketch.png` — 2D parametric cross-section profile (crown arc, shoulder/sidewall arcs and bead line).

### Mirrored configuration/scene screenshots (with new tires)

Also generated in `screenshots_motorcycle_tires/` to mirror the scene set in `screenshots/`:

- `01_neutral.png` — neutral assembly
- `02_positive_lean_control_15.png` — positive lean-control 15°
- `03_negative_lean_control_15.png` — negative lean-control 15°
- `04_max_positive_lean_30.png` — maximum positive lean 30°
- `05_max_negative_lean_30.png` — maximum negative lean 30°
- `06_road_irregularity_left_bump.png` — left road-irregularity/bump configuration
- `07_road_irregularity_right_droop.png` — right road-irregularity/droop configuration
- `08_overall_rear_view.png` — rear-elevation overview
- `09_shock_between_arms_closeup.png` — shock absorber between suspension arm and lean-control arm
- `10_differential_closeup.png` — isolated differential mechanism
