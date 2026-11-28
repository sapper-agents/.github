<p align="center">
  <img src="banner.jpg" alt="Sapper" width="100%">
</p>

<p align="center">
  <a href="https://sapperagents.com">Website</a> ·
  <a href="https://sapperagents.com/dashboard">Dashboard</a> ·
  <a href="https://sapperagents.com/docs">Documentation</a> ·
  <a href="https://sapperagents.com/status">Status</a> ·
  <a href="https://x.com/SapperAgents">X</a>
</p>

**Smart contract security, proven by replay.**

Sapper attacks every change to the contracts you sign up, on a private copy of the chain. When an attack works, a staked Checker replays it from scratch before any bounty can be paid. Your team gets the proof first, with time to contest the severity.

Bounty pots settle on Robinhood Chain today, in USDG. Sapper is coming to Elysium, Kinetiq's L2 for Hyperliquid, where $SAPR launches.

<p align="center">
  <img src="architecture.svg" alt="Scout detects a change, Breaker tests it on a private fork, staked Checkers replay it, Sorter rates it, Fixer seals the disclosure and Payer settles from the bounty pot on Robinhood Chain" width="100%">
</p>

### Open source

| Repository | What you can do with it |
| --- | --- |
| [sapper-contracts](https://github.com/sapper-agents/sapper-contracts) | Read and test the bounty pot, Checker network and settlement contracts: the source of the Robinhood Chain deployment, with its addresses, and the version written for Elysium. |
| [sapper-replay](https://github.com/sapper-agents/sapper-replay) | Replay a disclosed finding yourself, with the bundle format and engine every Checker runs. |
| [sapper-sdk](https://github.com/sapper-agents/sapper-sdk) | Reach Sapper from your own tools: TypeScript and Python clients, agent framework plugins, an MCP server, a Hardhat plugin, a MetaMask Snap, clear-signing descriptors and the kit for running a Checker. Each package says what works today and what opens with the Elysium release. |
| [sapper-action](https://github.com/sapper-agents/sapper-action) | Attack the contracts in every pull request before they ship. Opens with the Elysium release. |
| [claude-plugin](https://github.com/sapper-agents/claude-plugin) | Ask Claude Code whether Sapper watches a contract and what its bounty pot holds. Opens with the Elysium release. |

Everything here is MIT licensed.

### What it means for a protocol team

- **You set the rules.** Each watched contract carries the rules you declare, such as "vault assets never fall below deposits".
- **Nothing touches your live contracts.** All testing runs on a fork pinned to the block where the change landed.
- **You pay for proof.** A finding pays only after a staked Checker, separate from the Breaker, replays it from scratch. Low findings pay zero by default.
- **Your funds stay yours.** Anything not locked for an open finding can be withdrawn at any time.
- **Findings stay private.** Reproductions are sealed to your disclosure key, and until you mark a finding resolved, public records show only its fingerprint.

A successful replay proves that one finding. It says nothing about the rest of your code, and Sapper does not replace an audit.

### Security

Report vulnerabilities in any Sapper repository privately through GitHub's **Report a vulnerability** form on that repository, or email hello@sapperagents.com. See our [security policy](https://github.com/sapper-agents/.github/blob/main/SECURITY.md).

<sub>Network names describe where Sapper runs and where it is going. Robinhood, Kinetiq, Hyperliquid and the other projects named here have not reviewed or endorsed Sapper.</sub>
