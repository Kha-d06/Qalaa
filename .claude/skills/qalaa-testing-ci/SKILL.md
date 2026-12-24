---
name: qalaa-testing-ci
description: How to test Qalaa and read its CI - commands per component, workflow jobs, dependency rules, detection tests and honest reporting. Load when running checks, fixing a red CI job, adding a dependency or preparing a merge.
---

# Qalaa testing and CI

## Commands
| Area | Command |
|---|---|
| API | `cd services/api && ruff check . && ruff format --check . && mypy app && pytest` |
| Web | `cd apps/web && npm run lint && npm run typecheck && npm test && npm run build` |
| Desktop service | `cd apps/desktop && npm run typecheck && npm test && npm run build` |
| Native UI | `cd apps/desktop-native && cargo fmt --all --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace` |
| Extension | `cd apps/extension && npm run typecheck && npm test && npm run build` |
| Thunderbird | `cd apps/thunderbird && npm test` |
| Android | `cd apps/android && gradle :scanner-core:test` |
| Repository | `python3 scripts/check-no-private-keys.py && python3 scripts/check-workflows.py` |

## CI
`ci.yml` covers each component, sandbox jails (`sandbox-nsjail`,
`sandbox-gvisor`), detection tests (`attack-linux`, `attack-desktop-os`, from
`tests/attack`), desktop packaging on three systems, and a full `stack` run.
`reproducible.yml` compares two builds of the same commit.

## A red dependency scan
`pip-audit` and `npm audit` can fail with no code change when a new advisory is
published. Check for a fixed release at least two weeks old. If none exists, say
so; do not loosen or skip the scan.

## Must
- Never skip or weaken a test to get green.
- Report only checks that ran, and name the ones that did not.
- A full native workspace build is large; check free disk space first.
