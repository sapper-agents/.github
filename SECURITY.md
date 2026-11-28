# Security policy

Sapper's contracts hold protocol funds and its agents handle private findings, so we treat every report as urgent.

## Reporting a vulnerability

Please do not open a public issue.

- Use **Report a vulnerability** under the Security tab of the affected repository, or
- email **hello@sapperagents.com** with the subject line `SECURITY`.

Include the affected repository and commit, the impact you observed, and the steps or transaction bundle that reproduce it. A failing Foundry test or a Sapper bundle is the fastest way for us to confirm.

## What to expect

| Step | Target |
| --- | --- |
| Acknowledgement | 2 business days |
| Initial assessment and severity | 5 business days |
| Fix or mitigation plan | agreed with you, based on severity |
| Public disclosure | after a fix ships, coordinated with you |

We credit reporters in the release notes unless you ask us not to.

## Scope

In scope: the contracts in [sapper-contracts](https://github.com/sapper-agents/sapper-contracts), the replay engine in [sapper-replay](https://github.com/sapper-agents/sapper-replay), the packages in [sapper-sdk](https://github.com/sapper-agents/sapper-sdk), [sapper-action](https://github.com/sapper-agents/sapper-action), [claude-plugin](https://github.com/sapper-agents/claude-plugin), and the services behind [sapperagents.com](https://sapperagents.com).

Out of scope: findings that need a compromised owner key, social engineering of Sapper staff, denial of service through volume alone, and reports produced only by automated scanners without a working reproduction.

## Safe harbor

Research that follows this policy, avoids privacy violations and service disruption, and never touches live funds is authorized. Test on a fork or a local chain, never on deployed contracts with real balances.
