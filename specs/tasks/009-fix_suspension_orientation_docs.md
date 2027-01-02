# Task 009 — Fix Suspension Module Orientation Documentation

Issue: #9 — "Docs: suspension module orientation convention is self-contradictory"

## 1. Objective

Correct the suspension orientation, vehicle-forward and Left/Right convention statements in the architecture specifications, subsystem READMEs and engineering reports so that they describe the actual CAD model state and are internally consistent.

No CAD geometry changes are part of this task.

## 2. Background

The front and rear suspension module CAD documents have identical orientation, but the documentation contradicted the models and itself:

- `specs/architecture/front-suspension-kinematics.md` stated that front wheels are "ahead of the pivot at +Y_CAD" and the frame structure "behind at -Y_CAD", while the same section described the steering column as inclined "backward/up toward the driver" to `y_CAD ≈ +890 mm`.
- Both architecture documents and the rear README stated Left = `-X_CAD`, Right = `+X_CAD`.
- Neither architecture document stated the vehicle-forward direction for the module CAD frames explicitly.
- A historical "turned around back-to-front, rotated 180°" statement from Task 005 referred to the pre-Task-007 rear model and read as if it described the current front-to-rear relationship. The current rear module was re-derived from the front module in Task 007 and has the same orientation.

This directly misled vehicle-level assembly planning (a proposed assembly plan wrongly assumed a 180° relative rotation between the modules).

## 3. Verified existing state

Verified against both native FreeCAD documents (`src/suspension/front/FrontSuspension.FCStd`, `src/suspension/rear/TILTO_Rear_Suspension.FCStd`) by bounding-box inspection:

| Feature | Front module | Rear module |
|---|---|---|
| Differential / pivot axis | y ≈ 0 | y ≈ 0 |
| Wheel centres | y = +350 | y = +350 |
| Frame main structure | y [−135, +40] | y [−135, +40] |
| Suspension arms | extend +Y toward wheels | extend +Y toward wheels |
| Lean-control arms | vertical plates near pivot | vertical plates near pivot |
| Steering column / wheel (front only) | to y ≈ +890 | drive input gear on +Y |
| `Left_*` objects | +X_CAD | +X_CAD |

Adopted convention (the only one consistent with the geometry):

- **Vehicle forward = `-Y_CAD`** in both modules (`+Y_CAD` points aft).
- Lean-control shafts (pivot axis, `y_CAD ≈ 0`) are **forward of the wheel plane**; wheels sit at `+FrontWheelbasePosition` (default +350 mm) aft of the pivot.
- Frame/cabin-side structure is forward of the pivot at `-Y_CAD`.
- Vehicle-left is `+X_CAD` (`Left_*` objects); vehicle-right is `-X_CAD`.
- Vehicle mapping: `X_V = -Y_CAD`, `Y_V = +X_CAD`, `Z_V = +Z_CAD`.
- Front and rear modules have the same orientation and assemble with **no relative rotation** (translations only); because both axles sit aft of their pivots, **pivot spacing equals wheelbase**.
- Front steering wheel centre at `(0, +889.97, 640) mm` neutral (600 mm above frame lowest point, column inclined 25° above horizontal aft/up toward the driver).

Open question recorded: with same-orientation placement the rear `Drive_Input_Gear` sits on `+Y_CAD` (aft side), so the motor would mount at the vehicle tail; packaging not yet decided.

## 4. Required modifications

Documentation-only changes:

1. State vehicle forward = `-Y_CAD` and vehicle-left = `+X_CAD` explicitly in both architecture documents and both subsystem READMEs.
2. Correct ahead/behind and Left/Right statements in:
   - `specs/architecture/front-suspension-kinematics.md` (§0)
   - `specs/architecture/rear-suspension-kinematics.md` (§1)
   - `src/suspension/front/README.md`
   - `src/suspension/rear/README.md`
3. Remove the historical/superseded 180° "back-to-front" narrative and other historical references from the architecture specs, READMEs and engineering reports so those documents describe the current actual state only.
4. Add the assembly consequence (no relative rotation; pivot spacing = wheelbase) to the rear architecture document and README, and record the rear drive-input-aft open question.
5. Correct the orientation statements in:
   - `reports/engineering/FRONT_SUSPENSION_ENGINEERING_REPORT.md`
   - `reports/engineering/REAR_SUSPENSION_ENGINEERING_REPORT.md`
6. Task specifications (`specs/tasks/*`) are historical records and are left unchanged.

## 5. Constraints

- No CAD modifications; the existing FreeCAD documents are correct as built.
- Preserve all current engineering parameters, dimensions and validation results in the edited documents.
- Do not alter task specifications that describe completed historical tasks.
- Documentation must state verified properties, assumptions and unresolved questions without claiming unperformed validation.

## 6. Acceptance criteria

- Both architecture documents, both subsystem READMEs and both engineering reports consistently state vehicle forward = `-Y_CAD`, vehicle-left = `+X_CAD`, vehicle mapping `X_V = -Y_CAD`, `Y_V = +X_CAD`, `Z_V = +Z_CAD`.
- No document states that front or rear wheels are ahead of the pivot, or that Left is `-X_CAD`.
- No document describes a 180° relative rotation between the front and rear modules.
- Architecture specs, READMEs and engineering reports contain no historical/task-change narrative (current actual state only).
- The assembly consequence (no relative rotation, pivot spacing = wheelbase) and the rear drive-input-aft open question are documented in the rear architecture specification and README.
- Task specifications remain unmodified.

## 7. Validation requirements

- Cross-check every edited orientation statement against the verified model geometry listed in §3 (bounding boxes of differential/pivot, wheels, frame structure, suspension arms, lean-control arms, steering column, `Left_*` objects).
- Check that no stale contradicted statements remain: search for "ahead of the pivot", "behind at -Y", "Left is -X_CAD", "back-to-front", "historical", "superseded", "previous/old/was removed/replaced" in the edited files.
- No FreeCAD recompute or geometric validation is required because no CAD file is modified.

## 8. Expected deliverables

- Edited documentation committed to the task branch (uncommitted for maintainer review, per instruction):
  - `specs/architecture/front-suspension-kinematics.md`
  - `specs/architecture/rear-suspension-kinematics.md`
  - `src/suspension/front/README.md`
  - `src/suspension/rear/README.md`
  - `reports/engineering/FRONT_SUSPENSION_ENGINEERING_REPORT.md`
  - `reports/engineering/REAR_SUSPENSION_ENGINEERING_REPORT.md`
- This task specification under version control.
- GitHub issue #9 cross-reference.

## 9. References

- Issue #9: https://github.com/storozhilov/tilto/issues/9
- `AGENTS.md`
- `specs/architecture/front-suspension-kinematics.md`
- `specs/architecture/rear-suspension-kinematics.md`
- `src/suspension/front/FrontSuspension.FCStd`
- `src/suspension/rear/TILTO_Rear_Suspension.FCStd`
