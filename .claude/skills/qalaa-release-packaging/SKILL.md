---
name: qalaa-release-packaging
description: Rules for Qalaa releases and installers - version tags, the release workflow, checksums, code signing, update signatures, SBOMs and reproducible builds. Load before changing .github/workflows/release.yml, packaging scripts, the updater, or cutting a release.
---

# Qalaa release and packaging

## Shape
- A pushed `v*` tag runs `.github/workflows/release.yml`. The tag must equal the
  version in `apps/desktop/package.json`.
- Jobs: `guard`, `sbom`, `desktop` (Linux, Windows, macOS), `android`,
  `extensions`, `release`.
- `release` writes `SHA256SUMS.txt`, creates a draft, compares every uploaded
  file's name, size and digest, then publishes. It fails if a release for the
  tag already exists.
- Docs: `docs/distribution.md`, `code-signing.md`, `release-signing-key.md`,
  `update-signing.md`, `reproducible-builds.md`, `manual-verification.md`.

## Must
- Publish or tag only when the repository owner asks.
- No private key in the repository or CI logs (`scripts/check-no-private-keys.py`).
  The update signature is made offline.
- Workflow actions are pinned to commit SHAs (`scripts/check-workflows.py`).
- Builds are unsigned previews. Keep that notice in the README, download page and
  `.github/release-notes.md` until certificates and the signing ceremony are done
  and verified. A checksum match does not prove who published a file.
- Hardware checks stay "pending" until a person has done them.
