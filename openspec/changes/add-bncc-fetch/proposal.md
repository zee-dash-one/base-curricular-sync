# Change: Fetch Official BNCC Data (`fetch`)

## Why
The pipeline needs a reliable first step that downloads the official MEC documents and stores them exactly as received, so the subsequent stages (`clean`, `validate`, `diff`, `upsert`) can run repeatably.

## What Changes
- A new Python `fetch` script that runs on the user's server
- Downloads the official sources listed in `sources.toml`
- Saves raw files in `data/raw/<AAAA-MM-DD>/` (file-based staging, not in SQLite)
- Maintains a `state.json` containing only the **last known good version** of each source and its provenance (official PDF or repository, version, date, hash)
- Errors are not recorded; only a `falhas_consecutivas` counter per source is kept
- Does not alter or interpret the downloaded content

## Design Decisions
**File-based staging, not SQLite.** The raw data remains immutable and auditable, the SHA-256 shows whether a source has changed, the subsequent stages can run without downloading again, and SQLite remains only the final destination.

**Minimal trace.** What matters is knowing which version last succeeded and where it came from. Error logs do not help with that decision, so only the failure counter is stored.

**Tests first.** The red tests (error paths) and green tests (success paths) are defined in `tests.md` before the code; blue is the final refactoring.

## Impact
- New capability: `fetch`
- Affected files: `src/fetch.py`, `sources.toml`, `data/raw/`, and `state.json` (in `.gitignore`)
