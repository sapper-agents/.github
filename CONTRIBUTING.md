# Contributing to Sapper

Thank you for helping. This guide applies to every public Sapper repository; each repository's README covers its own build and test commands.

## Before you start

- For anything larger than a small fix, open an issue first so we can agree on the approach.
- Security issues never go in a public issue. Follow the [security policy](SECURITY.md).

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change. Add or update tests that prove it.
3. Run the full test suite locally, with the commands in the repository's README and CI. Contract changes must pass `forge test`, including fuzz and invariant suites; TypeScript changes must pass their tests and `tsc --noEmit`; Python changes must pass `pytest`.
4. Write commit messages in the imperative mood, lowercase, under 72 characters: `fix rounding in checker share`.
5. Sign your commits. We accept SSH or GPG signatures; unsigned commits cannot be merged.
6. Open the pull request with the template filled in. A maintainer reviews within a few business days.

## Standards we hold contributions to

- **Contracts:** no upgradeability, no new privileged paths around withdrawals or refunds, custom errors that name the reason, and NatSpec only where the behaviour is not obvious from the code.
- **Accounting:** any change that moves funds keeps the conservation invariant and comes with a fuzz test.
- **Determinism:** the replay engine must produce the same result hash for the same bundle on any machine. Changes that affect hashing need a test that pins the new output.
- **Dependencies:** pinned versions only. Explain any new dependency in the pull request.

## License

By contributing, you agree that your contributions are licensed under the license of the repository you contribute to.
