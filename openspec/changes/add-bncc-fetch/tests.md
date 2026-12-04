# Fetch Tests (Written Before the Code)

Cycle: **red** (the test is written and fails) → **green** (the minimum code makes it pass) → **blue** (refactor without breaking any tests).

All tests use a fake local HTTP server and a temporary directory. No test accesses the MEC for real.

## Red: Failure Paths (Write First)
| ID | Scenario | Expected |
|---|---|---|
| V1 | Source returns 500 on every attempt | `falhas_consecutivas` increases by 1; the rest of `state.json` remains the same; non-zero exit code |
| V2 | Source times out | Same as V1 |
| V3 | One source fails and another succeeds | The successful one is saved; the failed one only gets the counter |
| V4 | Download interrupted midway | No partial file in `data/raw/`; previous `state.json` remains valid |
| V5 | `state.json` missing or corrupted | Treated as the first run, without crashing |
| V6 | 200 response with an empty body | Treated as a failure |
| V7 | Failure does not record an error message anywhere | `state.json` has no error field |

## Green: Success Paths
| ID | Scenario | Expected |
|---|---|---|
| G1 | First successful download | File is byte-for-byte identical; complete entry in `state.json` |
| G2 | Second run, same content | Reported as `unchanged` |
| G3 | Second run, different content | Reported as `changed`; entry replaced |
| G4 | Success after failures | `falhas_consecutivas` returns to 0 |
| G5 | Provenance recorded | `origem_tipo`, `origem_nome`, `url`, and `versao` are correct for both PDF and repository |
| G6 | Two consecutive runs with no change | `state.json` is the same, except for `baixado_em` |

## Blue: Refactoring
After everything is green, improve the code (separate download, hash, and state into functions; use clear names) without changing any tests. If a test needs to change, first propose the change in `openspec/changes/`.
