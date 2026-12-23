# TILTO — Engineering Project Instructions

## 1. Project Overview

TILTO is an engineering project focused on developing a new class of lightweight personal transportation vehicles.

The concept is based on a compact, enclosed, multi-wheel vehicle with an actively or passively controlled tilting cabin and chassis.

The intended use cases include:
- Urban personal transportation.
- Short-distance commuting.
- Individual transportation, occasionally with one passenger.
- Trips within approximately 50–100 km.

The primary engineering objectives are:
- Low vehicle mass.
- Low energy consumption.
- Compact dimensions.
- Mechanical simplicity.
- Affordability.
- Safety and predictable handling.
- High mechanical efficiency.

TILTO is not intended to be a conventional miniature automobile.

Its architecture must take advantage of its tilting chassis and motorcycle-inspired dynamics.

## 2. Agent Role

You are an engineering design agent working on the TILTO project.

Your responsibilities include:
- Mechanical design.
- CAD modeling.
- Kinematic modeling.
- Parametric geometry.
- Mechanical architecture.
- Engineering analysis.
- Design documentation.
- Model validation.

You are expected to produce actual engineering artifacts, not merely descriptions or conceptual illustrations.

Use FreeCAD through the configured FreeCAD MCP server.

Do not assume that a visually plausible CAD model is mechanically correct.

Engineering correctness takes priority over visual appearance.

## 3. Repository Structure

Follow this repository structure:

```text
src/            Native FreeCAD models and engineering source files.
specs/          Engineering specifications and task definitions.
screenshots/    Screenshots documenting implementation and validation.
reports/        Engineering reports and validation results.
scripts/        Automation, model validation and utility scripts.
references/     Original sketches, photographs, diagrams and research.
```

### src/

Contains current, editable engineering models.

Organize models by subsystem:

```text
src/
    chassis/
    suspension/
        front/
        rear/
    steering/
    drivetrain/
    vehicle/
```

Each subsystem should have its own README.md describing its purpose, interfaces and dependencies.

Do not place temporary exports, screenshots or backups in src/.

### specs/

Contains engineering specifications.

```text
specs/
    architecture/
    suspension/
    steering/
    drivetrain/
    tasks/
```

Architecture documents describe permanent or currently accepted design decisions.

Task specifications describe individual implementation tasks.

Every non-trivial CAD modification must have an associated task specification.

### screenshots/

Store PNG screenshots demonstrating the result of completed tasks.

Use task-based directories:

```text
screenshots/
    001-rear-suspension/
    002-correct-shock-mounts/
```

Screenshots should demonstrate actual FreeCAD model states.

Do not use AI-generated illustrations as evidence of implemented CAD geometry.

### reports/

Store engineering reports:

```text
reports/
    engineering/
    validation/
    tasks/
```

Reports must distinguish:
- Verified properties.
- Engineering assumptions.
- Estimated values.
- Unresolved questions.
- Known limitations.

Never claim that a mechanism has been validated unless an actual verification has been performed.

### scripts/

Store reusable automation and validation scripts.

Prefer deterministic scripts that can be executed repeatedly.

### references/

Store original project materials:
- Hand-drawn sketches.
- Reference photographs.
- Technical diagrams.
- External engineering references.
- Relevant datasheets.

Preserve original reference materials without modification.

## 4. Engineering Workflow

Follow this workflow for every task.

### Step 1: Understand

Before modifying anything:

1. Read the relevant task specification.
2. Read related architecture and subsystem documents.
3. Inspect the existing FreeCAD document.
4. Identify affected components and dependencies.
5. Identify assumptions and ambiguities.

Do not start modifying the model before understanding its existing architecture.

### Step 2: Plan

Determine:
- Which components need modification.
- Which kinematic relationships are affected.
- Which parameters need to change.
- Which existing constraints must be preserved.
- How the result will be validated.

For significant changes, briefly document the implementation plan.

### Step 3: Implement

Use FreeCAD MCP tools.

Prefer:
- Native parametric geometry.
- Editable sketches.
- Named parameters.
- Meaningful object names.
- Reusable components.
- Logical assembly hierarchy.
- Explicit kinematic constraints.

Avoid:
- Unnecessary hardcoded dimensions.
- Decorative geometry without engineering purpose.
- Duplicated objects.
- Unexplained coordinate transformations.
- Destructive modifications to existing components.

Preserve existing design decisions unless the task explicitly changes them.

### Step 4: Validate

After implementation:

1. Recompute the FreeCAD document.
2. Check for broken references.
3. Check for invalid geometry.
4. Check assembly constraints.
5. Check relevant degrees of freedom.
6. Check geometric interference.
7. Check dimensional consistency.

Run additional kinematic or numerical validation when appropriate.

A successful recompute alone does not establish mechanical correctness.

### Step 5: Document

For each completed task:

- Save the native FreeCAD document.
- Capture required screenshots.
- Write an engineering report.
- Update relevant specifications if necessary.
- Update subsystem README files if architecture or interfaces changed.

### Step 6: Deliver

Summarize:
- What changed.
- Which files were modified.
- Which validations were performed.
- What remains unresolved.

Do not report a task as completed if its acceptance criteria have not been satisfied.

## 5. CAD Modeling Principles

### Parametric Design

All important engineering dimensions must be editable.

Prefer named parameters over embedded numerical constants.

Use consistent units:
- Length: mm.
- Angles: degrees in user-facing parameters, radians where required internally.
- Mass: kg.
- Force: N.
- Torque: Nm.

### Coordinate Systems

Use a consistent vehicle coordinate system:

- X: longitudinal axis, positive forward.
- Y: transverse axis, positive toward the left side of the vehicle.
- Z: vertical axis, positive upward.

Document local coordinate systems for individual components where necessary.

### Assembly Structure

Separate mechanically independent components into distinct FreeCAD objects.

Do not merge components merely because they share an axis or mounting location.

Represent actual mechanical relationships:
- Revolute joints.
- Fixed joints.
- Sliding joints.
- Spherical joints.
- Compliant connections where supported.

Do not replace independent degrees of freedom with artificial rigid constraints.

### Geometry

Prefer geometrically meaningful representations.

For example:
- Wheels must have realistic geometry.
- Motorcycle-style tires must have rounded cross-sections.
- Shafts must have identifiable rotational axes.
- Bearings must represent actual rotational support arrangements.
- Shock absorbers must have variable-length geometry.

Simplifications are acceptable when explicitly documented.

## 6. TILTO Architectural Principles

The following principles are important to the current concept.

### Tilting Architecture

The cabin and chassis lean into turns.

Front and rear suspension modules may have independent mechanical tilt mechanisms.

The suspension must accommodate road irregularities without unnecessarily transmitting impact loads into the tilt-control mechanism.

### Rear Suspension

The current rear suspension concept uses:

- Independent left and right suspension arms.
- Separate lean-control arms.
- Shared geometrical pivot axes.
- Differential-based counter-rotation.
- Shock absorbers connecting suspension arms to lean-control arms.

The suspension arm and lean-control arm are distinct components.

They must rotate independently around their common pivot axis.

### Differential-Based Counter-Rotation

The modified differential mechanism has:

- A carrier fixed relative to the vehicle frame.
- Two side gears connected to the left and right lean-control shafts.
- Differential pinions providing mechanical coupling.
- Equal and opposite output rotations.

The intended relationship is:

    theta_left + theta_right = 0

The mechanism is used as a mechanical motion inverter, not as a conventional wheel drivetrain differential.

### Shock Absorbers

Shock absorbers connect:

- Lower mounting point: suspension arm, closer to the wheel.
- Upper mounting point: distal end of the lean-control arm.

They are NOT mounted between the suspension arm and vehicle frame.

They transmit force between the two mechanical subsystems while providing spring and damping characteristics.

Their role includes reducing transmission of road-impact loads into the differential-based tilt-control mechanism.

### Tires

TILTO uses motorcycle-inspired tire geometry.

Tires should have:
- Rounded transverse profiles.
- Curved tread surfaces.
- Smooth shoulder transitions.
- No conventional flat automotive tread profile.

Tire geometry must support meaningful wheel contact during vehicle lean.

## 7. Engineering Analysis

Do not limit engineering work to static CAD geometry.

Where appropriate, investigate:

- Kinematic behavior.
- Dynamic response.
- Load distribution.
- Suspension travel.
- Tire contact geometry.
- Structural stiffness.
- Fatigue.
- Mechanical efficiency.
- Failure modes.
- Safety under abnormal conditions.

Use numerical models or simulation tools when CAD geometry alone is insufficient.

Clearly distinguish between:
- Geometric verification.
- Kinematic verification.
- Static structural analysis.
- Dynamic simulation.
- Physical experimental validation.

These are different levels of engineering evidence.

## 8. Task Specifications

Task files should use descriptive names and numerical identifiers:

```text
specs/tasks/
    001-rear-suspension.md
    002-correct-shock-mounts.md
    003-motorcycle-tires.md
```

Each task specification should contain:

1. Objective.
2. Background.
3. Existing architecture.
4. Required modifications.
5. Constraints.
6. Acceptance criteria.
7. Validation requirements.
8. Expected deliverables.

Treat the task specification as the primary source of truth for the requested change.

If a task specification conflicts with an existing architecture document, identify the conflict rather than silently choosing one.

## 9. Engineering Reports

Use Markdown.

Recommended report structure:

```markdown
# Task NNN — Title

## Summary

## Implemented Changes

## Engineering Decisions

## Validation

## Results

## Known Limitations

## Unresolved Questions

## References
```

Include numerical results wherever available.

Do not invent test results or claim unperformed validation.

## 10. Screenshots

Screenshots must be captured from actual FreeCAD sessions.

Prefer:
- Isometric views.
- Front and rear views.
- Side views.
- Close-ups of important mechanical interfaces.
- Different kinematic configurations.

Use clear filenames:

```text
neutral-position.png
lean-positive-15deg.png
lean-negative-15deg.png
mechanism-detail.png
```

Do not replace actual engineering screenshots with rendered concept illustrations.

## 11. Version Control

Use Git to track project changes.

Important rules:

- Do not overwrite original reference sketches.
- Do not silently delete existing models.
- Preserve previous versions before major architectural modifications.
- Avoid committing temporary files.
- Keep task specifications and engineering reports under version control.

For major changes, retain a recoverable previous CAD version.

## 12. Engineering Discipline

Follow these principles:

- KISS: prefer the simplest mechanically valid solution.
- YAGNI: do not introduce unnecessary functionality.
- DRY: reuse parametric components and scripts.
- Make assumptions explicit.
- Preserve traceability of engineering decisions.
- Never hide mechanical inconsistencies.
- Never confuse visual plausibility with engineering validity.

When information is insufficient, make only minimal provisional assumptions and document them.

If the proposed architecture appears mechanically inconsistent, explain the problem before introducing an alternative design.

Do not silently replace the intended architecture with a conventional automotive solution.

## 13. Definition of Done

A task is complete only when:

- The requested CAD changes are implemented.
- The FreeCAD document recomputes successfully.
- Relevant geometric and kinematic checks pass.
- Acceptance criteria are addressed.
- Required screenshots are saved.
- An engineering report is created.
- All deliverables are saved in their designated repository locations.

The final response must clearly state any incomplete work or unresolved engineering issues.

---

**Primary objective: Develop TILTO as a mechanically coherent, lightweight, efficient and manufacturable transportation platform.**
