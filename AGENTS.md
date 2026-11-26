# AGENTS.md

## Development and release boundary
This repository is the compiled Hole City distribution; parent `../` is the separate local development Git repository with source, builds, and tests. Treat both as one product with independent Git checks. Make gameplay changes in `../` and verify the build before preparing a release; never treat this distribution as editable source.

Preserve `checksums.sha256`, runtime assets, user saves, and third-party notices. Copy only verified authorized delivery files, verify identity, and inspect exact diffs. Any sync, push, deployment, or release requires explicit authorization; never publish source or private materials accidentally.
