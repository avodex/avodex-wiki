# Glossary

**Language**: **English** · [中文](zh/Glossary.md)

- **DEX** — decentralized exchange.
- **Spot / Perpetuals** — immediate asset trading vs. derivative contracts with leverage.
- **Grid bot** — an automated strategy that places staggered buy/sell limit orders across a price range to profit from oscillation. See [Grid Trading](Grid-Trading.md).
- **Order book** — the set of resting buy/sell orders the matching engine pairs up.
- **Maker / Taker** — a maker adds liquidity (resting order); a taker removes it (crossing order).
- **STP (Self-Trade Prevention)** — an engine safety feature that stops a single account from trading against itself. See [Self-Trade Prevention](Self-Trade-Prevention.md).
- **Deposit vault** — the on-chain contract users deposit into; the exchange credits the corresponding trading balance. See [Deposits & Withdrawals](Deposits-and-Withdrawals.md).
- **SIWE** — Sign-In With Ethereum; wallet-based authentication.
- **Realized PnL** — profit/loss locked in from completed buy→sell cycles.
- **Escrow** — funds the engine temporarily locks while an order rests on the book; not spendable, but still yours. See [Ledger Integrity](Ledger-Integrity.md).
- **Reserve / Release** — the paired ledger operations behind escrow: placing an order reserves funds; cancelling or filling releases them. Every reserve must eventually be matched by a release or a fill — an unmatched reserve is exactly the kind of leak the integrity checks hunt for.
- **Projection** — a read-optimized copy of engine state (orders, trades, balance changes) rebuilt from events. It can lag or drop rows, so money decisions always defer to the engine's live ledger. See [Ledger Integrity](Ledger-Integrity.md).
- **Recovery** — rebuilding engine state from snapshots plus the event log after a restart, verified against balance invariants before serving. See [Ledger Integrity](Ledger-Integrity.md).
- **Attribution** — tracing a balance discrepancy to its exact causal operations (per item, under idempotent keys) before compensating — never paying out an estimated aggregate difference.
