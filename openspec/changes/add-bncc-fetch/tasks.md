## 1. Tests First (Red)
- [ ] 1.1 Create `tests/test_fetch.py` with a fake local HTTP server
- [ ] 1.2 Write the red tests V1 to V7 from `tests.md`
- [ ] 1.3 Write the green tests G1 to G6 from `tests.md`
- [ ] 1.4 Run them and confirm that they all fail

## 2. Structure
- [ ] 2.1 Create `sources.toml` with the BNCC (official MEC PDF) as the first source
- [ ] 2.2 Create `src/fetch.py` with a command-line entry point
- [ ] 2.3 Add `data/raw/` and `state.json` to `.gitignore`

## 3. Implementation (Green)
- [ ] 3.1 Download each source with a timeout and retries using an increasing wait
- [ ] 3.2 Write to a temporary file and rename only upon completion
- [ ] 3.3 Calculate SHA-256 during the download
- [ ] 3.4 Treat an empty body as a failure
- [ ] 3.5 Write `state.json` with provenance, version, date, hash, and `falhas_consecutivas`
- [ ] 3.6 On failure, only increment the counter (do not record the error)
- [ ] 3.7 Compare the hash with `state.json` and report `changed` or `unchanged`
- [ ] 3.8 Run the tests until they all pass

## 4. Refactoring (Blue)
- [ ] 4.1 Separate download, hash, and state into functions
- [ ] 4.2 Review names and remove duplication
- [ ] 4.3 Run the tests again: they all still pass
