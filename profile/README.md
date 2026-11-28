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

Sapper attacks upgrades and role changes to the contracts you register, on a private copy of the chain, while your bounty pot is funded. When an attack works, three to five staked Checkers replay it from scratch, and a majority must confirm it before any bounty can be paid. Your team gets the proof first, with time to contest the severity. Sapper currently runs every Checker and decides disputes.

You can register contracts on Robinhood Chain today, with bounty pots in USDG. Sapper comes to Elysium, Kinetiq's L2 for Hyperliquid, with the Elysium release, and $SAPR is live there now at [`0xCf8d755428aD4000e3A173e0aa087c0df06e94B9`](https://elysium.kinetiq.xyz/token/0xCf8d755428aD4000e3A173e0aa087c0df06e94B9).

<p align="center">
  <img src="architecture.svg" alt="Scout detects a change, Breaker tests it on a private fork, staked Checkers replay it, Sorter rates it, Fixer drafts a patch and Payer settles from the bounty pot on Robinhood Chain" width="100%">
</p>

### Open source

| Repository | What you can do with it |
| --- | --- |
| [sapper-contracts](https://github.com/sapper-agents/sapper-contracts) | Read and test the contracts that hold bounty pots and settle findings: the source of the Robinhood Chain deployment, with its addresses, and the version written for Elysium. |
| [sapper-replay](https://github.com/sapper-agents/sapper-replay) | Replay a disclosed finding yourself, with the bundle format and engine every Checker runs. |
| [sapper-sdk](https://github.com/sapper-agents/sapper-sdk) | Reach Sapper from your own tools: TypeScript and Python clients, agent framework plugins, an MCP server, a Hardhat plugin, a MetaMask Snap, clear-signing descriptors and the kit for running a Checker. The packages open with the Elysium release. |
| [sapper-action](https://github.com/sapper-agents/sapper-action) | Attack the contracts in every pull request before they ship. Opens with the Elysium release. |
| [claude-plugin](https://github.com/sapper-agents/claude-plugin) | Ask Claude Code whether Sapper watches a contract and what its bounty pot holds, or buy a one-off scan. Opens with the Elysium release. |

Every repository above is open source under the MIT license. Sapper runs its agents and API itself and does not publish their code.

### What it means for a protocol team

- **You set the rules.** Each watched contract carries the rules you declare, such as "vault assets never fall below deposits".
- **Nothing touches your live contracts.** All testing runs on a fork pinned to the block where the change landed.
- **You pay for proof.** Bounties pay only for confirmed findings. Low findings pay zero by default.
- **Your funds stay yours.** Anything not locked for an open finding can be withdrawn at any time.
- **Findings stay private.** Reproductions are sealed to your disclosure key, and until you mark a finding resolved, public records show only its fingerprint.

A successful replay proves that one finding. It says nothing about the rest of your code, and Sapper does not replace an audit.

### Get started

On the [dashboard](https://sapperagents.com/dashboard), connect the wallet that controls your contract and register it. You fund your bounty pot in USDG and set what each severity pays; the default for a Critical is 10,000 USDG. A [one-off scan](https://sapperagents.com/docs#architecture) of a contract you control costs 25 USDG.

### Security

Report vulnerabilities in any Sapper repository privately through GitHub's **Report a vulnerability** form on that repository, or email hello@sapperagents.com with the subject line `SECURITY`. See our [security policy](https://github.com/sapper-agents/.github/blob/main/SECURITY.md).

<sub>Network names describe where Sapper runs and where it is going. Robinhood, Kinetiq, Hyperliquid and the other projects named here have not reviewed or endorsed Sapper.</sub>
