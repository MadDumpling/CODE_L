# MeritFunction

## Purpose

Defines the optimization objective for an optical system.

## Owns

OperandCollection

## Commands

AddOperand

RemoveOperand

SetWeight

SetTarget

Evaluate

## Invariants

Must contain at least one operand.

Operand weights must be finite.

Evaluation returns a scalar score.