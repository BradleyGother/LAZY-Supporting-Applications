# LAZY Supporting Applications

This repository is the controlled catalogue and distribution location for software that supports LAZY on Windows.

## Important: compatibility is checked before versions are adopted

A newer installer is not automatically compatible. Before any supporting application or version is approved for LAZY, its compatibility must be checked against:

- LAZY's pinned Python dependencies and supported Python runtime;
- the Ollama API and the exact LAZY model names/configuration;
- Windows 10/11 requirements and architecture;
- LAZY's installation, launch, update and rollback scripts.

Each candidate is recorded as **PASS**, **HOLD** or **BLOCKED**. A HOLD or BLOCKED item must not be installed or distributed as an approved LAZY dependency. The last-known-good versions must remain available as rollback points. Do not replace a supporting-software version without reporting the compatibility result and receiving the owner's approval.

## Repository layout

- `catalog/` — machine-readable manifests linking a LAZY release to its approved support packages.
- `packages/` — package index and documentation. Large installers and model payloads are distributed as versioned GitHub Release assets rather than committed into normal Git history.
- `checksums/` — SHA-256 records and verification instructions for release assets.
- `scripts/` — future Windows download, verification and installation helpers.

## Distribution model

LAZY will have separate online and offline installation paths:

1. **Online installer:** a small bootstrapper that downloads only approved, checksum-verified dependencies.
2. **Offline bundle:** a separate downloadable bundle containing LAZY and the approved supporting payloads needed for an offline setup.
3. **Individual packages:** separately downloadable support installers/models for manual installation and recovery.

Large binary payloads should be attached to tagged GitHub Releases in this repository, with their names, versions, source, SHA-256 hashes, compatibility status and licensing recorded in the catalogue. This keeps the repository's Git history manageable while keeping the actual downloadable files hosted alongside the repository.

## Current status

The repository structure and compatibility policy are being established. **No supporting-software version has been approved or replaced yet, and no binary installer/model payload is published here yet.** The initial LAZY baseline is 5.4.1. Candidate versions must pass the compatibility gate before they are marked approved or packaged.

See [the LAZY 5.4.1 catalogue](catalog/lazy-5.4.1.json) and [package index](packages/README.md).
