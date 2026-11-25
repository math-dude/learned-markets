<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/damper-logo-light-text.svg">
  <img alt="Damper" src="assets/logo/damper-logo-dark-text.svg" width="220">
</picture>

Damper is a memecoin exchange on Solana where the only edge is knowing which memes will catch on.

On today's launchpads, the money goes to whoever wins the latency race or games the supply. Bots snipe launches, insiders hide behind dozens of wallets, and influencers dump on their followers. Damper changes the rules of the market itself so those tricks stop making money.

Built by Eren Onder, Soham Kyada and Isha Mohanty for UBC Hackathon 2026 (DeFi and Onchain Applications, Best Use of Solana). The repo still uses our working name, `learned-markets`.

## The rules

**Sealed batches.** Orders are collected into short sealed batches. Nobody can see anyone else's order, and everyone in the batch gets the same price, so being first gets you nothing.

**One person, one wallet.** Every trader verifies once and trades from a single wallet. Our Anchor program ties each participant to one wallet using Solana Attestation Service badges on Token-2022.

**Holding caps.** Each person can hold at most 0.5% of a coin in the Line and 2% of a coin on the Board, so nobody can corner the supply.

**Fees.** Every trade pays 1%. Selling soon after you buy costs extra, and that extra fades the longer you hold. It's set when you buy and can never be raised afterwards. You can always sell, and the total fee can never go above 25%. We considered lockups and dropped them, because a coin you can't sell looks like a scam.

## A coin's life

**The Line.** Anyone verified can launch a coin by paying a small launch fee, half of which goes into the coin's own reserve. Every new coin starts in the Line, where it trades for real. A coin builds heat when different people trade it, and heat fades quickly. After a grace period, the coldest coin in the Line is periodically removed.

**The Board.** At regular intervals, the hottest coins in the Line move up to open Rookie seats on the Board. Each seated coin gets a health bar. Every batch, its health goes up if more people traded it than the average coin on the Board and down if fewer did. It counts people, not money, so a single large holder can't keep a coin on the Board. Health is capped, so a coin can't bank a hot streak and coast. A Rookie that draws enough traders graduates to a Regular seat, and if the Regular seats are full, the Regular coin with the lowest health gives up its place.

**Retirement.** When a coin's health runs out, it's retired at the next checkpoint. The health bar is public the whole time, and once it gets low the early-selling fee is switched off, so holders can see it coming and leave freely. Anything still held at retirement is lost. The coin's reserve is then split on-chain: 60% to the coins still on the Board, 20% to their creators and 20% to the platform.

## The agents

Two agents trained with reinforcement learning tune the market inside hard limits.

- **The market maker** trades in every batch, so there's always someone to trade with. It sets its own prices, the early-selling fee and the holding limit. It commits to its prices before the batch opens and gets no priority over anyone else.
- **The second agent** sets the launch fee, the length of the Line, the number of seats and how fast health drains. It can move each one only a small step at a time.

Neither agent decides which coin moves up, loses its seat or is retired. A maker that holds coins and also decides which coins survive would have an obvious conflict of interest, so that's left to public rules.

## Architecture

```mermaid
flowchart LR
    DP[pump.fun history<br/>Jetstreamer → ClickHouse] -- calibrates --> SIM[Simulator]
    SIM --> CORE[Market core<br/>Python + PyTorch]
    PPO[PPO training] --> CORE
    BE[FastAPI backend] --> CORE
    PPO -- trains --> AG[Market maker<br/>+ second agent]
    CORE -- batches replayed,<br/>balances match --> LM[Anchor program<br/>settlement ledger]
    AS[Enrollment service<br/>Hono + SQLite] -- badges --> SAS[Solana Attestation Service<br/>Token-2022]
    LM -- one wallet per person --> SAS
```

**One market core.** A single Python and PyTorch core holds the batch auction, the ledger and the trading terms. The simulator, the PPO training and the FastAPI backend all call that same core, so the maker sees the same inputs in training and in production.

**Simulator.** It runs thousands of coins at once on a GPU against a crowd of noise, retail and informed traders plus six scripted attackers. We calibrated it with a Jetstreamer pipeline that pulls pump.fun history from Solana's Old Faithful archive into ClickHouse. We clustered 724,686 launches into 3,289 memes and used how fast attention decays, a median half-life of about 12 minutes, to calibrate the simulated crowd.

**On-chain.** The Anchor program ties each participant to one wallet using Solana Attestation Service badges on Token-2022. Its settlement ledger replays the core's batches and matches every balance, and the reserve split at retirement happens on-chain.

**Enrollment.** A TypeScript service built with Hono and SQLite handles enrollment and sessions.

## Results

All results are from our simulator. We compared pump.fun's bonding curve with our two makers, which ran under exactly the same rules and caps.

| | pump.fun curve | Our hand-written maker | Trained maker |
| --- | --- | --- | --- |
| Top-10 holders' share of a coin | 16.1% | 7.2% | 6.8% |
| Retail profit per person (SOL) | −0.40 | −0.27 | 0.00 |
| Money stuck in dead coins (SOL per world) | 386 | 140 | 209 |
| Price impact per SOL | 16 | 23 | 74 |

- The ten biggest holders owned about 7% of a coin, compared with about 16% on pump.fun's curve.
- Retail traders lost less than half as much as on pump.fun's curve.
- The trained maker priced memes closer to their true value than our hand-written maker on 95% of 192 memes, and it won back about a third of the trading activity our safety rules had cost us.
- The second agent beat hand-set launch rules by about 11% on our activity score across three seeds.
- The maker trains in about eight minutes on a single gaming GPU.

The trained maker still moves the price more per SOL traded than pump.fun's curve does, and that's the next thing to train down. [Full evaluation](docs/ai-gen/results/2026-11-20-evaluation.md).

## Program IDs

| Program | Network | ID |
| --- | --- | --- |
| `learned_markets` (ours) | devnet | `nuX7BMKKWz9WG6EDRn5dXnSZArRW8uLkyKC5iTenqQz` |
| Solana Attestation Service | devnet | `22zoJMtdu4tQc2PzL74ZUT7FrwgB1Udec8DdW4yw4BdG` |
| Token-2022 | devnet | `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb` |

## Risks

- **Maker solvency.** Fees and profit from noise trading have to cover what the maker loses to informed traders.
- **Identity.** Badges are operator-approved test identities until a real proof-of-personhood provider is plugged in.
- **Retirement.** If you hold a coin when it's retired, you lose that position. The public health bar and the fee switch-off are there so nobody is surprised.
- **Simulator realism.** pump.fun data can't tell us how people react to holding caps and exit fees.
- **Regulatory.** This is a prototype with no real funds.

## What's next

1. **Live delivery of settlement transactions,** so batches cleared by the backend land on-chain.
2. **Harder tests for the agents:** a copy-trading scenario where an influencer dumps on followers, and attackers that adapt instead of following a script.
3. **Train the attackers too.** Adversary agents that learn to extract as much as they can, with the maker trained against them, the same way game-playing agents get strong through self-play.
4. **A live market** with real traders and real money, so the agents can retrain on Damper's own order flow.

## Repo layout

| Path | What's there |
| --- | --- |
| `programs/learned-markets` | Anchor program |
| `tests/program-tests` | LiteSVM tests (separate Cargo workspace) |
| `packages/core` | Market core |
| `packages/simulation` | Simulator and pump.fun calibration |
| `packages/training` | PPO training and evaluation |
| `packages/client`, `packages/attestations` | TypeScript program bindings and attestation tools |
| `apps/backend` | FastAPI backend |
| `apps/attestation-service` | Enrollment and sessions |
| `apps/web` | Front end (React + Vite) |
| `data/` | pump.fun pipeline |
| `fixtures/`, `scripts/` | Test vectors and scripts |
| `docs/` | Design specs, decisions log, results |

## Run it

You'll need Rust, Solana CLI 4.4, Anchor 1.2.2, Node ≥ 24.12 and Python 3.12 with uv.

```bash
npm ci && uv sync --locked --all-packages --all-extras

npm run test:programs                  # Anchor program + LiteSVM tests
npm run typecheck && npm test          # TypeScript
uv run --locked --all-packages --all-extras pytest -p no:pytest_anchorpy \
  packages/core/tests packages/simulation/tests apps/backend/tests
```

See the [web app README](apps/web/README.md) to run the front end locally.

More: [design specs](docs/ai-gen/design/), [decisions log](docs/ai-gen/decisions.md), [backend](apps/backend/README.md).
