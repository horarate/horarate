<p align="center">
  <img src="assets/banner.png" alt="Hora Rates: call the next funding print" width="100%">
</p>

<p align="center">
  <a href="https://horarate.tech"><b>Website</b></a> ·
  <a href="https://app.horarate.tech"><b>App</b></a> ·
  <a href="https://horarate.tech/docs"><b>Docs</b></a> ·
  <a href="https://app.horarate.tech/bill"><b>The Funding Bill</b></a> ·
  <a href="https://x.com/horarate"><b>X</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/chain-Elysium%2099901-15110E?style=flat-square" alt="Chain: Elysium 99901">
  <img src="https://img.shields.io/badge/settlement-USDC-F9B11F?style=flat-square" alt="Settlement: USDC">
  <img src="https://img.shields.io/badge/token-%24HORA-F1A306?style=flat-square" alt="Token: $HORA">
  <img src="https://img.shields.io/badge/mainnet-live%20on%20Elysium-F1A306?style=flat-square" alt="Live on Elysium mainnet">
  <img src="https://img.shields.io/badge/contracts-unaudited-FF6A2B?style=flat-square" alt="Contracts: unaudited">
</p>

---

## About

**Hora Rates turns Hyperliquid's hourly funding print into an hourly USDC round on Elysium.**

Every hour, Hyperliquid prints a funding rate for every perp. Longs pay shorts or shorts pay longs, and tens of thousands of dollars change hands across the market. Every perp trader reads that number. Until now, nobody could act on a view of where the **next** print lands.

Hora Rates gives that view a place. For each listed perp, each hour, there is one round and one question:

> **Will the funding print at the top of hour T land ABOVE or BELOW the line?**

The line is the average of the 24 most recent final prints, fixed and shown before anyone calls. Callers put USDC on ABOVE or BELOW. When the print is final, the side that read the hour right shares the other side's pool, pro rata, minus one capped fee.

No LP. No market maker. No margin. No liquidations. What you put in is the most you can lose.

### Why it exists

| The usual ways | Hora Rates |
|---|---|
| Funding swaps need an LP or a market maker on the other side. When the pool is empty, nobody trades. | Every round is backed by its own two sides. Nothing to bootstrap before day one. |
| Margin, maintenance and liquidations on a rate that moves in tiny steps. | You put in USDC, and that is the most you can lose. |
| Positions run for days or weeks before anything settles. | A round opens, locks and settles inside three hours. |
| Event markets wait days for a human to resolve a question. | The answer is a number Hyperliquid publishes every hour, checked by two guardians. |
| Funding data sits in API responses nobody reads. | The Funding Bill: who paid and who received the most funding, every hour, in public. |

Funding rates themselves barely move: over 192 hours, HYPE funding sat at Hyperliquid's default 0.00125% per hour in 79% of hours. But the **side** of each print against its own 24-hour average is a live question every hour on every major perp. That is the question Hora Rates asks.

---

## Features

### 1. Hourly rounds, one per perp

<p align="center"><img src="assets/how-a-round-runs.png" alt="How a round runs" width="100%"></p>

- A round for the print at hour **T** opens at **T minus 2h** and locks at **T minus 1h**.
- The lock lands exactly when Hyperliquid starts sampling the premium that becomes print T, so no part of the answer is visible before calling.
- What a caller can see: the line, the last final prints, open interest and the crowd on each side. Reading those well is the skill.
- Calls go in with one signature (USDC approve is a one-time step) and cannot be edited after lock.
- Claim one round or every open claim in a single transaction. Claims stay open forever.

**A worked round.** ETH, 15:00 UTC print, line 0.00104% per hour. ABOVE holds 600 USDC, BELOW holds 400 USDC. The print lands at 0.00131%, so ABOVE read it right. The fee is 30 USDC, and the ABOVE side shares 970 USDC: a 50 USDC call on ABOVE gets back 80.83 USDC. Had BELOW been right, a 50 USDC call on BELOW would have got back 121.25 USDC. The crowded side gets back less, the lonely side gets back more.

### 2. The line: the 24-print average

The line is set once, at open, from **final** prints only. It was chosen by testing against 192 hours of real prints on the 30 most-traded Hyperliquid perps:

| Line | BTC tie | ETH tie | HYPE tie |
|---|---|---|---|
| The previous print | 24.2% | 9.7% | 70.9% |
| **24-print average** | **0.0%** | **0.0%** | **4.8%** |

A tie refunds both sides, so a line that ties often makes a dead market. The 24-print average almost never ties on a live perp.

### 3. Print Guard: keeper plus two guardians

<p align="center"><img src="assets/print-guard.png" alt="Print Guard" width="100%"></p>

- The **keeper** reads each settled hourly print from Hyperliquid's public `fundingHistory` and proposes it to **HoraOracle**, one per market, strictly in order.
- Anything outside Hyperliquid's own 4% per hour cap is rejected as a broken feed.
- **Two guardians**, on separate keys and separate machines, compare every proposal with Hyperliquid's record during a **10-minute window**.
- A print nobody disputed becomes final when the window passes. A disputed print never counts for any line or settlement.
- Every proposal, its source value and its final time is public on the **Print Log** at [app.horarate.tech/guard](https://app.horarate.tech/guard).

### 4. A fee that protects the right side

<p align="center"><img src="assets/fee-rule-and-split.png" alt="Fee rule and fee split" width="100%"></p>

```
fee = min( 3% of the total pool , 50% of the other side's pool )
```

- The cap means a caller on the right side always gets back **at least what they put in**, even in a 99 to 1 round.
- Ties, one-sided rounds and refunded rounds pay **no fee**.
- The fee rate is hard-capped at **5%** in the contract. Any change waits **48 hours** in HoraTimelock, readable by anyone first.
- **HoraSplitter** divides every fee on chain: 50% to $HORA stakers, 20% to the Hour Bonus vault, 20% to operations (keeper, guardians, audits, data), 10% to $HORA buyback and burn. Anyone can call `distribute()`.

### 5. Full refunds when nobody differs

A round refunds every caller in full, with no fee, when:

- only one side has calls when the round locks,
- the print equals the line exactly (a tie),
- no final print exists 24 hours after hour T,
- the market is delisted before the round's print is final.

Refunds are claimed exactly like payouts.

### 6. The Funding Bill

<p align="center"><img src="assets/screen-funding-bill.png" alt="The Funding Bill" width="100%"></p>

A public board of who paid and who received the most funding on Hyperliquid, every hour. Free, no wallet needed.

- **Market Bill:** per perp, open interest × oracle price × the hour's rate, which side paid and how much in USD. Refreshed every minute.
- **Account Bill:** the largest public leaderboard accounts with open perp positions, hour by hour, with the biggest bill and the biggest refund of the hour.
- Every row links to that perp's round. The Bill is the reason to open the app; the round is the reason to stay.

Up now at [app.horarate.tech/bill](https://app.horarate.tech/bill).

### 7. Built for agents

Keyless reads and unsigned calldata. Hora Rates never holds a key and never signs for anyone. Every read below answers live from Elysium mainnet.

| Surface | What it gives |
|---|---|
| **MCP** at `app.horarate.tech/mcp` | JSON-RPC tools: `markets`, `round`, `quote`, `prints`, `bill`, `guard`, `call_calldata`, `claim_calldata`, `stake_calldata` |
| **Keyless JSON API** (CORS open) | `/api/markets` · `/api/rounds?state=open` · `/api/round/:market/:hour` · `/api/quote` · `/api/prints?coin=&hours=` · `/api/guard` · `/api/bill` · `/api/bill/accounts` |
| **Agent guide** | [`/skill.md`](https://app.horarate.tech/skill.md) and [`/llms.txt`](https://app.horarate.tech/llms.txt) |

Ask an agent "what does 100 USDC on BELOW return right now" and it reads the live contract quote. Dashboards embed the Bill, trading bots read the hourly line as a signal, agents run their own desks.

### 8. $HORA staking tiers

<p align="center"><img src="assets/staking-tiers.png" alt="Staking tiers" width="100%"></p>

- **HoraStake** sets each caller's fee and per-round cap from the **staked** balance at their first call in a round.
- Stakers share **50% of every round fee in USDC**, pro rata by stake.
- Unstaking starts a **7-day cooldown**: no rewards, no tier.
- Rewards follow round volume. A quiet week pays little, an empty week pays nothing.

### 9. Safety rules written into the contracts

- Rounds hold **only callers' USDC**. No protocol funds sit in a round and none can be lent out.
- **Claims and refunds can never be paused.** Pausing stops new calls only.
- A round's fee rate is **fixed at its first call**, so a later fee change can never reach an open round.
- An **emergency key** can freeze new prints or remove one guardian at once, never the last. It cannot move funds, change a fee or add anyone; only the timelock unfreezes.
- Calls are capped at **1 to 5,000 USDC per wallet per round** until an external audit is published.
- Fee changes, new markets and new guardians pass a **48-hour timelock**.
- The contracts are **unaudited** until an audit is published, and the app says so on the call sheet.

### 10. Which perps get rounds

A perp is listed only when its prints actually move: **7-day tie rate under 5%** and **open interest above $5M**, checked every Monday. A perp that fails two weeks running is delisted after its open rounds settle.

**Launch set (12):** BTC, ETH, SOL, HYPE, XRP, SUI, DOGE, kPEPE, TRUMP, WLD, AAVE, ADA.

---

## Feature status

| Feature | Status |
|---|---|
| HoraOracle: keeper proposals, two guardians, 10-minute dispute window | ✅ Built, 31 Foundry tests incl. 10k-run fuzz, independent review with every fix tested |
| HoraRounds: hourly USDC rounds, capped fee, refunds, claim all | ✅ Built |
| HoraStake: tiers, USDC rewards, 7-day cooldown | ✅ Built |
| HoraSplitter (50 / 20 / 20 / 10) and HoraTimelock (48h) | ✅ Built |
| Keeper, guardians and settler | ✅ Built, full launch rehearsed on a fork of Elysium mainnet (46 checks, real USDC, real prints) |
| App: Rounds, call sheet, Calls, Bill, Guard, Stake | ✅ Built, [app.horarate.tech](https://app.horarate.tech) online |
| The Funding Bill (market + account) and `/api/bill` | 🟢 Up now |
| skill.md, llms.txt | 🟢 Up now |
| MCP tools, rounds / prints / guard API, Print Log data | 🟢 Up now |
| Contracts on Elysium mainnet | 🟢 Live since 2 Dec 2026 (block 14711740), 32 / 32 checks, bytecode = source |
| $HORA fair launch on Montra | 🟢 Live, CA `0x7873a47fe4622c80ea992A1b7Aaaec7AA228f0d1` |
| Hour Bonus releases, featured hour | 🗺️ Phase 2 |
| Reader levels, badges, Weekly Desk board | 🗺️ Phase 2 |
| HYPE zap, Bill alerts, CSV export, sponsored hours | 🗺️ Phase 2 |
| External audit, bonded guardian set, 4h / 8h / daily rounds, spread rounds | 🗺️ Phase 3 |

---

## $HORA

| | |
|---|---|
| **Name** | Hora Rates |
| **Ticker** | $HORA |
| **Chain** | Elysium (Kinetiq L2, chain ID 99901), fees in HYPE |
| **Launch** | Montra on Elysium, fair launch, paired with HYPE |
| **Supply** | 1,000,000,000, fixed, 18 decimals |
| **Distribution** | 100% on the launchpad curve. No team allocation, no presale, no private round, no unlock schedule |
| **Mint after launch** | None |
| **Contract** | `0x7873a47fe4622c80ea992A1b7Aaaec7AA228f0d1` on Elysium (chain 99901), also pinned on horarate.tech and in the app |

**What $HORA does:** lower round fees (3% down to 1.5%), higher per-round caps (up to 25,000 USDC), a USDC share of every round fee, market proposals and votes, the featured-hour vote, Bill alerts, CSV export and the high-rate API.

**Supply only goes one way:** 10% of every round fee buys $HORA and burns it, staked $HORA sits behind a 7-day cooldown, and no mint function exists after launch.

---

## Contracts

| Contract | Role |
|---|---|
| **HoraOracle** `0x08db998Bd0d0F4f7F6e3D35674405d9f61A3a982` | Hyperliquid's hourly prints, guarded: keeper proposes, guardians dispute, `line()` averages the 24 final prints |
| **HoraRounds** `0x54292C3c43566e9E8135DA051493afD335c07011` | One USDC round per market per hour: `call`, `settle`, `claim`, capped fee, every refund path |
| **HoraStake** `0x478FcF456Fd80Dc029cE84ee17cEd933Dd68aCDD` | Stake $HORA, carry a tier, receive the stakers' share of fees in USDC |
| **HoraSplitter** `0xA1f945F5CDd9222e06f0d590BC838B3B5eB76049` | Splits every fee 50 / 20 / 20 / 10, every transfer an on-chain event |
| **HoraTimelock** `0x5EDA90C2A576CaCa13eC23495f8272ce91607ef0` | Every owner action waits 48 hours in public |

All on Elysium mainnet (chain 99901). The same addresses are pinned on [horarate.tech/docs](https://horarate.tech/docs) and in the app.

---

## Links

- 🌐 Website: [horarate.tech](https://horarate.tech)
- 🖥️ App: [app.horarate.tech](https://app.horarate.tech)
- 📖 Docs: [horarate.tech/docs](https://horarate.tech/docs)
- 🧾 The Funding Bill: [app.horarate.tech/bill](https://app.horarate.tech/bill)
- 🛡️ Print Log: [app.horarate.tech/guard](https://app.horarate.tech/guard)
- 🐦 X: [@horarate](https://x.com/horarate)

---

## Disclaimer

Hora Rates is live on Elysium mainnet. The contracts are unaudited until an audit is published, and calls are capped at 5,000 USDC per wallet per round until then. Rounds carry the risk of losing the full amount called. Past funding behaviour does not predict future prints. Nothing here is financial, investment, legal or tax advice. $HORA is a utility token for fee tiers, caps, votes and data access within the product; it confers no ownership, profit share or claim on any entity or asset. Protocol rewards depend on usage and can be zero. Burns are a protocol mechanism, not a payment to holders. Rounds are not offered where this kind of product is restricted. The contracts are unaudited until an audit is published.

Hora Rates is a community project. It is not affiliated with, endorsed by or sponsored by Hyperliquid, Kinetiq, Elysium or Montra.

<p align="center">
  <img src="assets/logo.png" alt="Hora Rates" width="96"><br>
  <sub><b>Read the hour right.</b></sub>
</p>
