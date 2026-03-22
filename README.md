# soroban-oracle-bridge
 

> A decentralized, multi-source price feed oracle for Soroban (Stellar) —
> aggregating off-chain asset prices, committing signed updates on-chain,
> and exposing a monitoring dashboard for oracle health.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built with Soroban](https://img.shields.io/badge/Soroban-Rust-orange)](https://soroban.stellar.org)
[![Drips Wave](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## Overview

DeFi protocols on Soroban — lending markets, synthetic assets, perpetuals —
all require trustworthy, manipulation-resistant price feeds.
`soroban-oracle-bridge` provides:

- 📡 **Multi-source aggregation** — Binance, CoinGecko, and Band Protocol
  prices are fetched independently and combined via weighted median
- 🛡️ **Deviation protection** — on-chain contract rejects any submission
  deviating more than a configurable % from the last accepted price
- ⏱️ **Staleness guards** — consumers can check `last_updated_at` and
  revert if data is older than their threshold
- 📊 **Health dashboard** — live monitoring of relayer uptime, per-source
  prices, and on-chain submission history

---

## Technical Architecture

### System Overview
```
┌─────────────────────────────────────────┐
│           Relayer Service               │
│  ┌──────────┐ ┌──────────┐ ┌────────┐  │
│  │ Binance  │ │CoinGecko │ │  Band  │  │  ← Price sources
│  └────┬─────┘ └────┬─────┘ └───┬────┘  │
│       └────────────┴───────────┘        │
│              Weighted Median             │
│              Keypair Signer              │
└──────────────────┬──────────────────────┘
                   │ Signed price payload
                   ▼
        ┌──────────────────────┐
        │  AggregatorContract  │  ← Validates signature, checks deviation
        │  (Soroban / Rust)    │
        └──────────┬───────────┘
                   │ Stores accepted price
                   ▼
        ┌──────────────────────┐
        │   OracleContract     │  ← get_price(asset) → {price, timestamp}
        └──────────────────────┘
                   │
                   ▼
        DeFi Protocols (consumers)
```

### Contract Interface
```rust
// Any Soroban contract can consume prices:
let price_data = oracle_client.get_price(&symbol!("XLM/USDC"));
assert!(price_data.timestamp > env.ledger().timestamp() - MAX_STALENESS);
let price: i128 = price_data.price; // 7 decimal fixed-point
```

### Relayer Config
```yaml
# config/feeds.yaml
feeds:
  - pair: XLM/USDC
    sources: [binance, coingecko, band]
    interval_secs: 10
    max_deviation_pct: 2.0
  - pair: BTC/USDC
    sources: [binance, coingecko]
    interval_secs: 30
    max_deviation_pct: 1.5
```

---

## 🌊 Drips Wave Program

This repository is an **active participant in the
[Drips Wave Program](https://drips.network)** — contributors earn
USDC/DAI for solving scoped, well-defined GitHub issues.

### How to Participate

1. **Browse Open Issues**
   Visit the [Issues tab](../../issues) and filter by:
   - 🟢 `drips:trivial` — Add a new price source stub, improve
     config validation error messages, fix dashboard layout
     bugs (~1–2 hrs)
   - 🟡 `drips:medium` — Implement a new price source adapter
     (e.g., Kraken, OKX), add relayer retry logic, write Rust
     unit tests for deviation checks (~4–8 hrs)
   - 🔴 `drips:high` — Multi-relayer consensus model, TWAP
     (time-weighted average price) on-chain computation,
     alerting webhook system (~1–3 days)

2. **Register on Drips**
   - Visit [drips.network](https://drips.network)
   - Connect your Ethereum-compatible wallet
   - Search for **`soroban-oracle-bridge`** under "Explore"

3. **Claim an Issue**
   - Comment: `"Claiming via Drips Wave — ETA [X days]"`
   - Maintainer assigns you and locks the bounty on-chain via Drips

4. **Submit Your PR**
   - New price adapters must include a mock test fixture
   - Contract changes must pass `cargo test` in CI
   - Dashboard changes must include a screenshot in the PR description

5. **Earn Rewards**
   Bounty amounts (USDC/DAI) are listed on each issue before
   claiming. Automatically released to your wallet on merge.

---

## Project Structure
```
soroban-oracle-bridge/
├── contracts/
│   ├── oracle/               # OracleContract — get_price storage
│   ├── aggregator/           # AggregatorContract — validation logic
│   └── tests/                # Rust unit + integration tests
├── relayer/
│   ├── src/
│   │   ├── fetchers/
│   │   │   ├── binance/      # Binance WebSocket price stream
│   │   │   ├── coingecko/    # CoinGecko REST polling
│   │   │   └── band/         # Band Protocol RPC adapter
│   │   ├── aggregator/       # Weighted median computation
│   │   ├── signer/           # Stellar keypair payload signer
│   │   ├── submitter/        # On-chain transaction submission
│   │   ├── utils/            # Logging, retry, config loader
│   │   └── types/            # Shared TypeScript interfaces
│   └── config/               # feeds.yaml, network configs
├── frontend/
│   ├── src/
│   │   ├── app/              # Next.js App Router pages
│   │   ├── components/
│   │   │   ├── PriceFeed/    # Live price ticker per asset pair
│   │   │   ├── OracleHealth/ # Relayer uptime + source status
│   │   │   ├── SubmissionLog/# On-chain submission history table
│   │   │   └── DeviationAlert/ # Alerts for outlier submissions
│   │   ├── hooks/            # useOraclePrices, useRelayerHealth
│   │   └── lib/              # Contract client, API helpers
│   └── public/
├── tests/
│   ├── unit/                 # Relayer aggregator + signer tests
│   ├── integration/          # Relayer → Testnet submission tests
│   └── e2e/                  # Full pipeline tests
├── scripts/                  # Deploy contracts, register relayer
├── docs/                     # Oracle design, deviation spec
├── docker-compose.yml
└── .env.example
```

---

## Quick Start
```bash
# 1. Deploy contracts to Testnet
cd contracts
cargo build --target wasm32-unknown-unknown --release
cd ../scripts && npx ts-node deploy.ts --network testnet

# 2. Start the relayer
cd ../relayer
cp .env.example .env  # Add STELLAR_SECRET_KEY, RPC_URL
npm install && npm run start

# 3. Start the monitoring dashboard
cd ../frontend && npm install && npm run dev
# Visit http://localhost:3000
```

---

## License

MIT © waveforge-labs contributors
