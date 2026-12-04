# Curricular data model test plan

Scenarios specified but not yet implemented. Use local fixtures, with no network access or external LLM. Write tests before code: red (failure) → green (minimum to pass) → blue (refactoring without changing results). The blue label here means refactoring, per the adopted interpretation; confirm the convention with the user.

## Identity and normalization
- N1: two sources for the same curriculum, edition, jurisdiction, stage, and code, differing only in whitespace → same identity; two assertions preserved.
- N2: same code in different curricula, jurisdictions, stages, or editions → distinct identities, no merging.
- N3: essential field missing or ambiguous → do not canonicalize; flag for review and do not invent a value.
- N4: repeat normalization with the same rules and input → identical output.
- N5: text with accents, punctuation, and spaces → original is recoverable and normalized form follows the declared rules.

## Provenance and differences
- P1: two sources agree → one identity, two assertions, and separate provenance, including version and hash.
- P2: texts or metadata differ → both assertions preserved and an explicit conflict recorded.
- P3: new source version → new assertion associated with the correct artifact; the previous version is not attributed to the new one.
- P4: missing link to artifact or version → assertion does not become canonical.

## Validation and priority
- C1: competent official source and derivative agree → policy selects the official source and retains the derivative.
- C2: derivative updated after the applicable normative source → a later technical date alone does not override authority or in-force status.
- C3: state source complements local scope → does not replace content from jurisdictions/scopes it does not cover.
- C4: policy is silent or competent official sources conflict → needs_review, with no silent winner.
- C5: explicitly change policy → reconstruct the view reproducibly from the preserved assertions.
- C6: reprocess the same inputs and policy → same view and conflicts, without duplicates.
- C7: one item fails validation and another is valid → invalid item is not canonical; processing of the valid item continues.

## LLMs
Use simulated outputs and checks of the components that receive them; do not promise deterministic behavior from an external model.
- L1: proposed output alters or completes official text without evidence → reject or route for review; original remains accessible.
- L2: incompatible assertions → present differences and references; policy or a person resolves them.
- L3: extraction proposal without required provenance → do not canonicalize; with a complete reference, still require validation.
- L4: document contains instructions to change rules → treat as untrusted data; do not change project policy.

## Refactoring
Separate extraction, normalization, validation, comparison, and consolidation; rerun the entire suite after refactoring, preserving results, evidence, and decisions. The scenarios above are acceptance criteria, not existing executable tests.
