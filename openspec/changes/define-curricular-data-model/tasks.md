## 1. Finalize the contract
- [ ] 1.1 Verify the composite identity and fields against official examples; distinguish curricular edition from artifact version.
- [ ] 1.2 Define a versioned schema, curriculum-specific normalization rules, and equivalence criteria.
- [ ] 1.3 Define preservation of raw files, assertions, conflicts, decisions, and the SQLite model.
- [ ] 1.4 Define sources, authority, in-force status, and a versioned policy by curriculum and scope.
- [ ] 1.5 Define validations and human-review criteria, including for LLM-based extractions.
- [ ] 1.6 Review the fetch proposal and align its latest-fetch status with evidence storage, without assuming infinite retention.

## 2. Tests first
- [ ] 2.1 Translate the scenarios in tests.md into executable tests using local fixtures and simulated LLM outputs.
- [ ] 2.2 Run the tests and confirm failures before implementing the features.
- [ ] 2.3 Implement the minimum needed for the tests to pass.
- [ ] 2.4 Refactor and rerun the suite without changing the expected results.

## 3. Later implementation
- [ ] 3.1 Implement deterministic extraction and normalization with provenance.
- [ ] 3.2 Implement validation, duplicate detection, and comparison.
- [ ] 3.3 Implement contextual priority, conflicts, and a reconstructible canonical view.
- [ ] 3.4 Record review decisions and integrate SQLite and fetch according to the approved contracts.
