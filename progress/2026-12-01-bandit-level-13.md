# Bandit Progress — 1 December 2026

## Completed
- Completed OverTheWire Bandit level 12 → 13.

## What was practiced
- Created an isolated temporary workspace with `mktemp -d`.
- Copied the challenge file into the workspace.
- Identified file formats with `file`.
- Reversed a hexadecimal dump with `xxd -r`.
- Repeatedly identified and extracted nested compression/archive layers:
  - gzip
  - bzip2
  - tar
- Rechecked the file type after each extraction until the data was readable.

## Notes
- The exercise reinforced that file extensions are not reliable indicators of file type; inspect the contents with `file`.
- Work was performed in a temporary directory rather than attempting to write into the protected home directory.
- Redacted screenshots are packaged separately for manual upload to `proofs/`.
- No Bandit password or flag is included in this log.

## Evidence
Archive to add manually: `proofs/bandit-level-13-redacted-proofs.zip`
