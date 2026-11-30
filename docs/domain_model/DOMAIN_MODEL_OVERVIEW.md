# CODE_L Domain Model Specification

## Purpose

The Domain Model Specification defines the conceptual model of the CODE_L optical design system.

It serves as the authoritative description of the business and engineering concepts that exist within the problem domain independently of implementation details, programming languages, user interfaces, persistence formats, rendering technologies, or third-party libraries.

The domain model answers the question:

> "What exists in the optical design domain and how do those concepts relate to one another?"

Examples include:

- Optical systems
- Surfaces
- Materials
- Fields
- Wavelengths
- Apertures
- Rays
- Configurations
- Optimization variables
- Commands

The domain model does not describe how these concepts are implemented in code. Instead, it defines their meaning, responsibilities, relationships, constraints, and behavior within the system.

---

# Goals

The Domain Model Specification exists to:

- Establish a shared vocabulary across the project.
- Define the conceptual boundaries of the optical design domain.
- Provide a stable reference independent of implementation.
- Serve as the foundation for architecture and software design.
- Support test-driven development.
- Support AI-assisted development.
- Enable future user interfaces, scripting systems, APIs, and automation tools to operate against a consistent conceptual model.

---

# Relationship to Other Documents

## Architecture Documents

Architecture documents define:

- System boundaries
- Subsystems
- Dependency directions
- Technology choices
- Integration patterns

Architecture answers:

> "Where does something belong?"

Example:

```text
Surface -> Optical Model subsystem

ChiefRay -> Ray Tracing subsystem

MTF -> Diffraction subsystem
```

---

## Domain Model Documents

Domain Model documents define:

- Meaning
- Ownership
- Relationships
- Constraints
- Commands
- Invariants

Domain modeling answers:

> "What is this thing?"

Example:

```text
What is a Surface?

What is a Field?

What is a Wavelength?

What is an Aperture?
```

---

## Interface Specifications

Interface specifications define:

- Public APIs
- Services
- Inputs
- Outputs

They answer:

> "How do components interact?"

---

## Implementation

Implementation defines:

- Classes
- Data structures
- Algorithms
- Persistence

It answers:

> "How is the system built?"

---

# Scope

The Domain Model Specification covers:

## Core Optical Concepts

```text
OpticalSystem
Surface
Aperture
Field
Spectrum
Wavelength
Material
Glass
Configuration
```

## Ray Tracing Concepts

```text
RayBundle
ChiefRay
MarginalRay
ReferenceRaySet
TraceRequest
TraceResult
```

## Analysis Concepts

```text
Aberration
Wavefront
MTF
PSF
```

## Optimization Concepts

```text
MeritFunction
Variable
Constraint
Operand
```

## Command Concepts

```text
Command
CommandHistory
Macro
Undo
Redo
```

---

# What Domain Documents Must Contain

Every domain object specification should contain the following sections.

## Purpose

Explains what the object represents.

Example:

```text
A Surface represents an optical location through which rays pass or interact.
```

---

## Ownership

Identifies the subsystem responsible for the object.

Example:

```text
Subsystem:
code_l_optics
```

---

## Attributes

Defines the properties of the object.

Example:

```text
radius
thickness
material
semiDiameter
```

---

## Relationships

Defines how the object relates to other objects.

Examples:

```text
Belongs To

Contains

References

Owns
```

---

## Commands

Defines valid state-changing operations.

Examples:

```text
SetRadius
SetThickness
InsertSurface
DeleteSurface
```

---

## Events

Defines important domain events that may occur.

Examples:

```text
SurfaceAdded

RadiusChanged

MaterialChanged
```

---

## Constraints

Defines business or engineering rules.

Examples:

```text
SemiDiameter > 0

Radius may be infinite

Stop surface must exist within system
```

---

## Invariants

Defines rules that must always remain true.

Examples:

```text
OpticalSystem always contains an object surface.

OpticalSystem always contains an image surface.
```

---

# Source of Truth

The Domain Model Specification is the authoritative source of domain meaning.

When conflicts arise between:

- Source code
- User interface behavior
- Scripts
- Tests
- Documentation

the Domain Model Specification shall be considered the reference against which correctness is evaluated.

---

# Modeling Principles

## Model the Domain, Not the Software

The domain model should represent optical engineering concepts rather than implementation artifacts.

Good:

```text
Surface

Field

Aperture
```

Avoid:

```text
TableRow

ViewportObject

SpreadsheetCell
```

---

## Technology Independence

Domain objects shall not be defined in terms of:

```text
Qt

OpenGL

JSON

XML

Database Tables
```

These are implementation concerns and belong outside the domain model.

---

## Explicit Constraints

Every significant engineering rule should be documented.

If a rule affects correctness, it belongs in the domain specification.

---

## Commands First

CODE_L adopts a command-centric architecture.

All meaningful system behavior should be expressible through commands.

Examples:

```text
SetRadiusCommand

InsertSurfaceCommand

RunOptimizationCommand

TraceRayCommand
```

Domain documents should identify the commands associated with each object.

---

## Definition Before Implementation

No implementation work should require inventing domain concepts.

Domain concepts should be documented before:

- API design
- Persistence design
- UI development
- Rendering development
- Optimization implementation

---

# Intended Audience

These documents are intended for:

- Software architects
- Domain experts
- Optical engineers
- Developers
- Test engineers
- Technical writers
- AI development systems

They provide a common language through which all contributors can understand, discuss, test, and evolve the system.

---

# Success Criteria

The Domain Model Specification is considered successful when:

- Every major optical concept has a documented definition.
- Domain terminology is consistent across the project.
- New features can be developed by extending the model rather than inventing new terminology.
- Tests can be derived directly from documented constraints and invariants.
- AI systems can generate implementations without inventing missing domain concepts.
- Multiple user interfaces can operate on the same underlying model.

The Domain Model Specification is intended to remain stable over the lifetime of the project, even as implementation details, technologies, and user interfaces evolve.