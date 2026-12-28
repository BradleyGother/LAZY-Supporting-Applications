# Supporting package index

This folder documents the support packages. Large binary files are intentionally not committed to ordinary Git history. Once individually compatibility-approved, binaries will be attached to a tagged GitHub Release in this repository and indexed here and in `../catalog/`.

## Planned package groups

| Package | Purpose | Current status |
|---|---|---|
| Python for Windows x64 | Python runtime for LAZY | HOLD — exact version not yet approved |
| Ollama for Windows | Local model runtime | HOLD — exact version not yet approved |
| Vosk English model | Offline speech recognition | HOLD — archive/licence/hash not yet verified |
| qwen2.5:3b | LAZY text model | HOLD — offline export/import and redistribution not yet verified |
| qwen2.5vl:3b | LAZY vision model | HOLD — offline export/import and redistribution not yet verified |

No installer or model should be labelled as LAZY-approved until the compatibility gate is complete and the owner has approved the proposed version.

## Release asset naming

Use explicit, versioned names, for example:

- `LAZY-Support-Python-<version>-Windows-x64.exe`
- `LAZY-Support-Ollama-<version>-Windows-x64.exe`
- `LAZY-Support-Vosk-English-<model-version>.zip`
- `LAZY-Support-qwen2.5-3b-<model-digest>.zip`
- `LAZY-Support-qwen2.5vl-3b-<model-digest>.zip`

These are naming conventions only, not published files or selected versions. Every binary asset must have a matching SHA-256 entry and source/licence record.
