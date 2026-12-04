# Project Context

## Purpose
A pipeline that fetches official curricula (BNCC/MEC), cleans and validates them, and keeps an SQLite database of skills and learning outcomes up to date.

## Tech Stack
- Python 3
- SQLite

## Project Conventions

### Code Style
- Idempotent scripts: running them twice does not change the result
- Each record stores its provenance (source, URL, date)

### Architecture Patterns
`fetch` → `clean` → `validate` → `diff` → `upsert` in SQLite

### Testing Strategy
- Tests with fixed samples from the sources
- Validation of codes (e.g., EI03EO01) and counts

### Git Workflow
- Changes are proposed in `openspec/changes/` before code is written

## Domain Context
The BNCC covers Educação Infantil, Ensino Fundamental, and Ensino Médio. Habilidades use official alphanumeric codes.

## Important Constraints
- Official data is the source of truth; do not invent or alter texts

## External Dependencies
- gov.br/mec (BNCC PDF)
