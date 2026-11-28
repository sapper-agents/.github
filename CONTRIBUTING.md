# Contributing to Sapper

Thank you for helping. This guide applies to every public Sapper repository; each repository's README covers its own build and test commands.

## Before you start

- For anything larger than a small fix, open an issue first so we can agree on the approach.
- Security issues never go in a public issue. Follow the [security policy](SECURITY.md).

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change. Add or update tests that prove it.
3. Run the tests locally with the commands in the repository's README. CI runs the same checks on every pull request, and we merge a change only when they pass.
4. Give each commit a short subject in the imperative, all lowercase: `fix rounding in checker share`.
5. Sign your commits. We accept SSH or GPG signatures; unsigned commits cannot be merged.
6. Open the pull request with the template filled in. A maintainer replies within a few business days.

## Standards we hold contributions to

- **Contracts:** no upgradeability, except the vendored ERC-8004 identity registry, which the deploy script places behind an upgradeable proxy on chains that have none. No new privileged paths around withdrawals or refunds. Custom errors name the reason, and NatSpec appears only where the behaviour is not obvious from the code.
- **Accounting:** any change that moves funds keeps the conservation invariant and comes with a fuzz test.
- **Determinism:** the replay engine must produce the same result hash for the same bundle on any machine. Changes that affect hashing need a test that pins the new output.
- **Dependencies:** JavaScript and Solidity projects commit their lockfiles, and CI installs from them. Python packages declare version ranges instead. Explain any new dependency in the pull request.

## License

By contributing, you agree that your contributions are licensed under the license of the repository you contribute to.
