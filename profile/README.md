<p align="center">
  <img src="banner.jpg" alt="Sapper: smart contract security, proven by replay" width="100%">
</p>

<p align="center">
  <a href="https://sapperagents.com">Website</a> ·
  <a href="https://sapperagents.com/dashboard">Workspace</a> ·
  <a href="https://sapperagents.com/docs">Documentation</a> ·
  <a href="https://x.com/SapperAgents">X</a>
</p>

Sapper is a crew of AI agents that watches the smart contracts you register. When a contract changes, an agent tests it on a private copy of the chain. If it finds a way to break one of your rules, three staked Checkers replay the attempt from scratch. A bounty leaves your pot only when the replay holds and your review window has passed.

<p align="center">
  <img src="architecture.svg" alt="Scout detects a change, Breaker tests it on a private fork, three Checkers replay it, Sorter rates it, Fixer seals the disclosure and Payer settles from the bounty pot on Robinhood Chain" width="100%">
</p>

### Open source

| Repository | What it does |
| --- | --- |
| [sapper-contracts](https://github.com/sapper-agents/sapper-contracts) | Scope registry, bounty pot, Checker network, settlement gate and receipt log on Robinhood Chain |
| [sapper-replay](https://github.com/sapper-agents/sapper-replay) | The reproduction format and the deterministic replay engine every Checker runs |

### What it means for a protocol team

- **You set the rules.** Each watched contract carries the rules you declare, such as "vault assets never fall below deposits".
- **Nothing touches your live contracts.** All testing runs on a fork pinned to the block where the change landed.
- **You pay for proof, not reports.** Findings that fail an independent replay are worth nothing. Low and informational findings pay zero.
- **Your funds stay yours.** Anything not held for a confirmed finding can be withdrawn at any time.
- **Findings stay private.** Reproductions are sealed to your disclosure key; public records show only a fingerprint.

### Security

Report vulnerabilities in any Sapper repository privately through GitHub's **Report a vulnerability** form on that repository, or email hello@sapperagents.com. See our [security policy](https://github.com/sapper-agents/.github/blob/main/SECURITY.md).
