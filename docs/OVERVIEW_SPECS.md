# CODE_L Architecture

## Architectural Principles

### Domain-Driven Structure

The system shall be organized around domain boundaries rather than user interface screens.

### Technology Independence

The optical domain shall remain independent of:

```text
Qt
OpenGL
Persistence
Rendering
User Interface
The universe
```

### Reusable Core Engine

The optical engine shall be usable from:

```text
GUI Applications
Command-Line Tools
Automated Tests
Scripts and Macros
Future Python Interfaces
Future Remote APIs
```

### Command-Centric Architecture

Commands are the primary communication mechanism between user-facing systems and domain systems.

All state-changing behavior shall be represented by commands.

Examples:

```text
SET_RADIUS
SET_THICKNESS
INSERT_SURFACE
DELETE_SURFACE
SET_WAVELENGTH
TRACE_RAYS
COMPUTE_MTF
RUN_OPTIMIZATION
SAVE_PROJECT
```

Commands may originate from:

```text
User Interface
Command Console
Scripts
Macros
Automated Tests
CLI Applications
Future APIs
```

All execution shall flow through a common command pipeline.

This enables:

```text
Undo / Redo
Macro Recording
Automation
Testing
Command History
Script Execution
AI-Driven Workflows
```

---

# SUBSYSTEM 001
# Geometry Foundation

## Library

```text
code_l_geometry
```

## Third Party Dependencies

```text
Eigen
```

## Responsibilities

Provide all mathematical primitives used by the system.

## Public Domain Objects

```text
Point2
Point3

Vector2
Vector3

Matrix3
Matrix4

Transform3

Ray3

Plane

BoundingBox
```

## Public Interfaces

```text
IRayIntersectionService

ITransformService

ICoordinateFrameService
```

## Forbidden Dependencies

```text
Qt
OpenGL
Optics
```

## Success Criteria

All optical computation can be expressed using only geometry types.

---

# SUBSYSTEM 002
# Materials

## Library

```text
code_l_materials
```

## Dependencies

```text
code_l_geometry
```

## Responsibilities

Catalogs and refractive-index models.

## Public Domain Objects

```text
MaterialId

Material

Glass

Coating

Catalog
```

## Public Interfaces

```text
IMaterialCatalog

IMaterialLookup

IDispersionModel
```

## Future Features

```text
Sellmeier
Schott
Private Catalogs
Coating Models
```

---

# SUBSYSTEM 003
# Optical Model

## Library

```text
code_l_optics
```

## Responsibilities

Authoritative representation of an optical system.

The optical model separates:

1. Optical Geometry
2. Optical Paths

Geometry defines physical objects and coordinate systems.

Optical paths define sequential ray traversal through
those objects.

Geometry and paths are independent.
A single geometry may contain multiple optical paths.

## Public Domain Objects

```text
OpticalSystem

OpticalPath

OpticalNode

AssemblyNode
LensNode
SurfaceNode
SourceNode
DetectorNode
StopNode

CoordinateSystem

SurfaceDefinition

FieldDefinition
Spectrum
Configuration
```

## Public Interfaces

```text
IOpticalSystem

IOpticalSystemBuilder

IValidationService
```

## Notes

```text
No Ray Tracing
No Optimization
No Rendering
Pure Model Only
```

---

# SUBSYSTEM 004
# Sequential Ray Tracing

## Library

```text
code_l_raytrace
```

## Dependencies

```text
code_l_geometry
code_l_materials
code_l_optics
```

## Responsibilities

Ray propagation.

## Public Domain Objects

```text
RayBundle

TraceRequest

TraceResult

ChiefRay

MarginalRay
```

## Public Interfaces

```text
IRayTracer

IRayFanTracer

IChiefRayTracer

IPupilTracer
```

## Notes

```text
Computational Heart of the Product
No Qt Permitted
```

---

# SUBSYSTEM 005
# Aberration Analysis

## Library

```text
code_l_aberration
```

## Dependencies

```text
code_l_raytrace
```

## Responsibilities

Classical optical analysis.

## Public Interfaces

```text
ISeidelAnalysis

IThirdOrderAnalysis

IFifthOrderAnalysis

IRayAberrationAnalysis

IOpdAnalysis
```

## Outputs

```text
Ray Fans
OPD Curves
Seidel Terms
Zernike Coefficients
```

---

# SUBSYSTEM 006
# Diffraction Analysis

## Library

```text
code_l_diffraction
```

## Dependencies

```text
code_l_raytrace
```

## Responsibilities

Wave-optics calculations.

## Public Interfaces

```text
IMtfAnalysis

IPsfAnalysis

IWavefrontAnalysis

IStrehlAnalysis
```

## Outputs

```text
MTF
PSF
Wavefront
Encircled Energy
```

---

# SUBSYSTEM 007
# Optimization

## Library

```text
code_l_optimization
```

## Dependencies

```text
Eigen
code_l_raytrace
code_l_aberration
code_l_diffraction
```

## Responsibilities

Lens optimization.

## Public Interfaces

```text
IOptimizer

IConstraintSolver

IVariableManager

IMeritFunction
```

## Algorithms

```text
Damped Least Squares
Global Search
Glass Substitution
Multi-Configuration Optimization
```

---

# SUBSYSTEM 008
# Persistence

## Library

```text
code_l_persistence
```

## Dependencies

```text
nlohmann-json
code_l_optics
```

## Responsibilities

Save and load systems.

## Public Interfaces

```text
ILensReader

ILensWriter

IProjectSerializer
```

## Formats

```text
.len
.seq
.json
```

---

# SUBSYSTEM 009
# Command System

## Library

```text
code_l_command
```

## Responsibilities

Defines the command architecture used throughout the system.

Provides a unified execution mechanism for:

```text
User Actions
Scripts
Macros
CLI Commands
Automated Tests
Future APIs
```

## Public Domain Objects

```text
Command

CommandResult

CommandContext

CommandHistory
```

## Public Interfaces

```text
ICommand

ICommandDispatcher

ICommandFactory

ICommandValidator

ICommandHistory

IUndoRedoService

IMacroRecorder
```

## Example Commands

```text
SetRadiusCommand

SetThicknessCommand

InsertSurfaceCommand

DeleteSurfaceCommand

SetWavelengthCommand

RunRayTraceCommand

RunOptimizationCommand

SaveProjectCommand
```

## Notes

```text
Independent of Qt
Independent of OpenGL
Primary Execution Mechanism of the System
```

---

# SUBSYSTEM 010
# Scripting

## Library

```text
code_l_scripting
```

## Dependencies

```text
code_l_command
```

## Responsibilities

CODE_L command language.

Translation of text into executable commands.

## Public Interfaces

```text
ICommandParser

IScriptEngine

IMacroExecutor
```

## Example

Input:

```text
WL 656 587 486
EPD 20
YAN 0 5
```

Output:

```text
SetWavelengthCommand
SetEntrancePupilDiameterCommand
SetFieldAngleCommand
```

---

# SUBSYSTEM 011
# Visualization

## Library

```text
code_l_visualization
```

## Responsibilities

Convert domain objects into renderable objects.

## Public Interfaces

```text
ILensVisualizationBuilder

IRayVisualizationBuilder

IPlotBuilder
```

## Outputs

```text
Polyline Sets
Meshes
Plot Primitives
Annotations
```

## Notes

```text
No OpenGL Permitted
Produces Render Data Only
```

---

# SUBSYSTEM 012
# Rendering

## Library

```text
code_l_render
```

## Dependencies

```text
Qt
OpenGL
code_l_visualization
```

## Responsibilities

GPU rendering.

## Public Interfaces

```text
IRenderSystem

ICamera

IViewport
```

## Notes

```text
Only Subsystem Permitted to Issue OpenGL Commands
```

---

# SUBSYSTEM 013
# Application Layer

## Library

```text
code_l_application
```

## Dependencies

```text
code_l_command
```

## Responsibilities

Use-case orchestration.

Workflow coordination.

Command execution routing.

## Public Interfaces

```text
IProjectService

IAnalysisService

IOptimizationService

IDocumentService

ICommandService
```

## Notes

Application services coordinate work but do not perform optical calculations.

---

# SUBSYSTEM 014
# User Interface

## Library

```text
code_l_ui
```

## Dependencies

```text
Qt
code_l_application
code_l_render
```

## Responsibilities

Presentation layer.

Generation of user commands.

Visualization of results.

## Components

```text
MainWindow

LensDataEditor

CommandConsole

PropertiesPanel

AnalysisPanels

ViewportWidget
```

## Notes

```text
No Optical Calculations
No Optimization Algorithms
No Ray Tracing Logic
No Direct Mutation of Domain Objects
```

All user interactions shall generate commands and submit them through the command system.
