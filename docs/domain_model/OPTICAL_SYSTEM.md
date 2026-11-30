# OpticalSystem

## Purpose

Represents a complete sequential optical system.

## Attributes

name

units

radiusMode

## Owns

SurfaceCollection

FieldCollection

Spectrum

ApertureSpecification

ConfigurationCollection

## References

MaterialCatalog

## Commands

InsertSurface

DeleteSurface

SetStopSurface

SetSpectrum

SetAperture

AddField

RemoveField

## Invariants

Must contain object surface.

Must contain image surface.

Surface ordering defines propagation order.

Stop surface must not be object or image.

At least one wavelength must exist.