# 0001: Exact geometry, and a rule set of our own

## Status

Accepted

## Context

A compliance finding is only useful if it is right at the boundary: a door either lies on a
wall or it does not, two rooms either overlap or they share a wall. Floating-point geometry
gets these cases wrong in ways that depend on the order of operations, and a plan that passes
on one machine can fail on another.

A rule whose limit has no stated reason cannot be reviewed, and a limit that is not data
cannot be tested at its boundary or changed without touching the engine.

## Decision

- Plan coordinates are exact rationals (`fractions.Fraction`, millimetres). Every predicate
  (orientation, intersection, containment, overlap) is computed exactly. Floating point is
  used only for reported distances and times, never for a yes-or-no decision.
- The rule set is our own, written as data in the repository, with the reason for every
  number. It covers travel distance, exit count and width, dead ends, exit separation and
  compartments.
- Muster never claims a real building is safe or approved.

## Consequences

- Boundary cases are decided the same way everywhere, and can be tested exactly.
- Exact arithmetic is slower; large plans in session 7 must show it stays within budget.
- New rules, or different limits, are added as data without changing the engine.
