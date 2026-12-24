# Contributing to Qalaa

Bug reports, security review, testing on real hardware, Arabic wording,
accessibility and code are all welcome.

## Before you start

- For a large change, open an issue first so we can agree on the approach.
- Report vulnerabilities privately: see [SECURITY.md](SECURITY.md).

## Rules that apply to every change

- Never tell a person something is "safe", and never promise 100% or guaranteed protection.
- User-facing text is in English and Arabic, with right-to-left layout.
- No private keys, tokens or real personal data in the repository.
- No GPL-licensed dependencies.
- Do not weaken or skip tests or signature checks to get a green build.

## Checks to run

```sh
cd services/api && ruff check . && mypy app && pytest
cd apps/web && npm run lint && npm run typecheck && npm test
cd apps/desktop-native && cargo fmt --all --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace
```

See [TESTING.md](TESTING.md) for more.

## License

By contributing, you agree that your contribution is licensed under the
[Apache License 2.0](LICENSE), as section 5 of the license describes.
