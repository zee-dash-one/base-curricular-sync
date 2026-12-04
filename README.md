# base-curricular-sync

A pipeline that fetches official curricula (BNCC/MEC), cleans and validates them, and keeps an SQLite database up to date.

## Stages
1. **Fetch** data from the official sources
2. **Clean** the data by removing what is not relevant
3. **Validate** and compare it with what is already in the database
4. **Update** SQLite only with what is new or has changed

## Sources
- [BNCC - MEC](https://www.gov.br/mec/pt-br/cne/base-nacional-comum-curricular-bncc)

## Development
Specification-driven project using [OpenSpec](https://github.com/Fission-AI/OpenSpec). See `openspec/`.
