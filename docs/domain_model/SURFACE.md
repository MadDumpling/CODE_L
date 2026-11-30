# Surface

## Purpose

Represents an optical location where rays interact with the system.

## Attributes

index

radius

thickness

material

surfaceType

semiDiameter

conicConstant

isStop

## Relationships

Belongs to OpticalSystem.

References Material.

May own Apertures.

## Commands

SetRadius

SetThickness

SetMaterial

SetSemiDiameter

ConvertToStop

DeleteSurface

## Invariants

Index unique within OpticalSystem.

Radius may be infinite.

Thickness may not be negative.