# Change: Define the shared curricular model and source consolidation

## Why
Different sources may describe the same curricular items with different formats, coverage, and dates. Before implementation, we need to define identity, normalization, provenance, validation, and rules for consolidating them without losing the originals.

## What Changes
- Define a common, versioned schema; preserve originals and each source's individual assertions.
- Identify items by curriculum, jurisdiction, edition, stage, and code, avoiding merges based only on code.
- Compare assertions and create a derived, traceable, reproducible canonical view.
- Apply contextual priority based on authority, scope, and in-force status; download or modification dates alone do not determine precedence.
- Record conflicts and route ambiguous cases for human review.
- Specify responsibilities for LLMs and test scenarios before implementation.

## Non-goals
Do not implement fetch, parser, or SQLite in this change. The concrete source order will be defined by curriculum and scope after checking the official sources; do not replace a normative source with a derivative without an explicit decision.

## Impact
New curricular capability; future integration with fetch, normalization, validation, comparison, and SQLite. See `design.md`, `tasks.md`, `tests.md`, and `specs/curriculum-data-model/spec.md`.
