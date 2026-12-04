## ADDED Requirements

### Requirement: Download Official Sources
The system SHALL download each source listed in `sources.toml` and save the raw file, without modifying it, in `data/raw/<AAAA-MM-DD>/`.

#### Scenario: Successful download
- **WHEN** the fetch is run and the source responds with HTTP 200
- **THEN** the file is saved byte for byte as received
- **AND** `state.json` is updated for that source

#### Scenario: Failure of a source
- **WHEN** a source fails after the retries
- **THEN** no error details are recorded
- **AND** only that source's `falhas_consecutivas` counter is incremented
- **AND** the last known good version remains intact in `state.json`
- **AND** the other sources continue to be downloaded
- **AND** the process exits with a non-zero exit code

### Requirement: State of the Last Known Good Version
The system SHALL maintain a `state.json` containing, for each source, only the last successfully downloaded version and its provenance.

Fields per source:
- `origem_tipo`: `pdf_oficial` or `repositorio`
- `origem_nome`: human-readable name (e.g., "BNCC - MEC", "bncc-dev/bncc-dados")
- `url`: address the content came from
- `versao`: PDF publication/modification date, or repository commit
- `baixado_em`: download date/time
- `sha256` and `tamanho`
- `arquivo`: path in `data/raw/`
- `falhas_consecutivas`: counter, reset to zero after each success

#### Scenario: First success
- **WHEN** a source is downloaded successfully for the first time
- **THEN** `state.json` contains an entry for that source with all fields

#### Scenario: New success replaces the previous one
- **WHEN** a source is downloaded successfully and an entry already exists
- **THEN** the entry is replaced with the new one
- **AND** `falhas_consecutivas` returns to 0

#### Scenario: Failure does not erase state
- **WHEN** a source fails
- **THEN** the previous version, provenance, and hash fields remain unchanged

### Requirement: Change Detection
The system SHALL compare the downloaded SHA-256 with the one in `state.json`.

#### Scenario: Source unchanged
- **WHEN** the hash matches that of the last known good version
- **THEN** the source is reported as `unchanged`
- **AND** subsequent stages can be skipped

#### Scenario: Source changed
- **WHEN** the hash differs from that of the last known good version
- **THEN** the source is reported as `changed`

### Requirement: Atomic Writes
The system SHALL write each download and `state.json` to a temporary file and rename them only after completion and hash verification.

#### Scenario: Interruption during download
- **WHEN** the process is interrupted during a download
- **THEN** no partial file remains in `data/raw/`
- **AND** the previous `state.json` remains valid
