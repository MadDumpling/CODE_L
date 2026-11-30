# CODE_L Public API Contract Specification

## Purpose

The Public API Contract Specification defines all public interfaces exposed by the CODE_L subsystem libraries.

This document serves as the authoritative source for the creation of public C++ interface headers (`.hpp`) and defines the service contracts that allow subsystems to communicate while preserving architectural boundaries.

The specification focuses on:

- Capabilities exposed by each subsystem
- Inputs and outputs
- Ownership of responsibilities
- Error conditions
- Behavioral guarantees
- Dependency boundaries

The specification intentionally avoids implementation details.

It does not define:

- Algorithms
- Data structures
- Memory layouts
- Internal classes
- Private helper functions
- Third-party library usage

Those concerns belong to implementation.

---

# Relationship to Other Architecture Documents

## Architecture Specification

The Architecture Specification defines:

- Subsystems
- Dependency directions
- Ownership boundaries
- Technology constraints

It answers:

> Where does functionality belong?

---

## Domain Model Specification

The Domain Model Specification defines:

- Domain objects
- Relationships
- Constraints
- Commands
- Invariants

It answers:

> What concepts exist?

---

## Public API Contract Specification

This document defines:

- Public services
- Public operations
- Inputs
- Outputs
- Error handling
- Service guarantees

It answers:

> How do subsystems interact?

---

## C++ Interface Headers

The public interface headers are generated directly from this specification.

Examples:

```text
IRayTracer.hpp

IMaterialCatalog.hpp

IOptimizer.hpp

ICommandDispatcher.hpp
```

The header files are implementation artifacts derived from these contracts.

This document remains the authoritative source.

---

# Design Goals

The public API contracts shall:

- Remain stable over long periods.
- Be implementation independent.
- Support multiple implementations.
- Support automated testing.
- Support future scripting environments.
- Support future Python bindings.
- Support future remote APIs.
- Enable AI-assisted implementation.

Every public interface should be understandable without knowledge of:

```text
Qt
OpenGL
Persistence
Rendering
User Interface
```

---

# Interface Philosophy

Interfaces represent capabilities.

Interfaces do not represent implementation classes.

Good examples:

```text
IRayTracer

IOptimizer

IMaterialLookup
```

Avoid implementation-oriented interfaces such as:

```text
ICodeVRayTracer

IDatabaseMaterialLoader

IOpenGLRenderer
```

unless the technology itself is the responsibility of the subsystem.

---

# Command-Centric Integration

All state-changing behavior within CODE_L shall ultimately be represented through commands.

Public APIs may expose operations directly for performance-critical engine usage.

Application-facing integrations should prefer commands.

Examples:

```text
SetRadiusCommand

SetThicknessCommand

InsertSurfaceCommand

RunOptimizationCommand

SaveProjectCommand
```

This enables:

```text
Undo / Redo

Automation

Macro Recording

Command History

AI Workflows

Remote Execution
```

---

# Interface Structure

Every public interface specification shall contain the following sections.

---

## Interface Name

The canonical name of the service.

Example:

```text
IRayTracer
```

---

## Purpose

Describes the responsibility of the service.

Example:

```text
Computes ray propagation through optical systems.
```

---

## Ownership

Identifies the subsystem responsible for the interface.

Example:

```text
Subsystem:
code_l_raytrace
```

---

## Dependencies

Identifies domain concepts required by the interface.

Example:

```text
OpticalSystem

TraceRequest

TraceResult
```

---

## Operations

The operations exposed by the service.

Example:

```text
TraceRay

TraceBundle

TraceChiefRay
```

Operations should be defined in terms of behavior rather than implementation.

---

## Inputs

Defines required inputs.

Examples:

```text
OpticalSystem

Field

Wavelength

RayBundle
```

---

## Outputs

Defines results produced by operations.

Examples:

```text
TraceResult

MTFResult

OptimizationResult
```

---

## Error Conditions

Defines expected failure modes.

Examples:

```text
Material Not Found

Invalid Optical System

Ray Missed Surface

Unsupported Surface Type
```

---

## Guarantees

Defines behavioral guarantees.

Examples:

```text
Read-only operation

Thread-safe

Deterministic

Does not mutate OpticalSystem
```

---

# API Stability Rules

## Public Contracts Are Stable

Changes to public interfaces are considered architectural changes.

New implementations may be added without changing contracts.

Existing contracts should only change when absolutely necessary.

---

## Interfaces Own Behavior

Subsystem consumers interact only through interfaces.

Consumers must not access internal implementation details.

Example:

```text
Allowed

IRayTracer
```

```text
Forbidden

SequentialRayTracerImpl
```

---

## Dependency Direction

Interfaces may only depend upon:

- Domain objects
- Lower-level subsystem contracts

Higher-level dependencies are forbidden.

Example:

```text
IRayTracer
```

may depend on:

```text
OpticalSystem
TraceRequest
```

but must never depend on:

```text
Qt
ViewportWidget
MainWindow
```

---

# Threading Philosophy

Unless otherwise specified:

```text
Read-only services should be designed to support concurrent use.

Write operations must define synchronization requirements explicitly.
```

Thread-safety guarantees shall be declared individually by each interface.

---

# Error Handling Philosophy

Public APIs must communicate failure explicitly.

Failure conditions shall be documented as part of each contract.

Examples:

```text
Invalid Geometry

Missing Material

Optimization Failure

Persistence Error
```

Implementations may choose:

```text
Exceptions

Result Objects

Error Codes
```

but the failure modes themselves belong to the contract.

---

# Testing Requirements

Every public interface shall be testable independently of:

```text
Qt

OpenGL

Persistence

User Interface
```

Mock implementations should be possible for all service contracts.

---

# Documentation Layout

The Public API Contract Specification is organized by subsystem.

```text
Part I
Core Engine

Geometry
Materials
Optical Model
Ray Tracing

Part II
Analysis

Aberration Analysis
Diffraction Analysis
Optimization
Tolerancing

Part III
Infrastructure

Persistence
Commands
Scripting

Part IV
Application

Application Services

Part V
Presentation

Visualization
Rendering
User Interface
```

---

# Success Criteria

The Public API Contract Specification is considered complete when:

- Every subsystem public service is documented.
- Every operation has defined inputs and outputs.
- Every operation has documented error conditions.
- Dependency boundaries are enforceable.
- Public C++ interface headers can be generated directly from the contracts.
- Multiple implementations can be created without changing the contract.
- Automated tests can be written from the contract alone.
- AI systems can implement interfaces without inventing missing behavior.

The specification is intended to become the single source of truth for all public subsystem interfaces throughout the lifetime of CODE_L.