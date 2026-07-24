# 架构

**语言**：[English](../Architecture.md) · **中文**

Avodex 采用分层设计：Web 应用与 API 层位于自研撮合引擎之前，另有一个独立的网格交易服务和一条链上充值路径。

```
        Web app (Next.js)
              │
        API layer  ──────────────►  Matching engine (in-house)
              │                         · order book
              │                         · trading ledger
        Grid service ───────────────────┘  · trades
              ▲
  On-chain deposit vault ── deposit watcher ── credits trading balance
```

## 各层
- **Web 应用** — 交易界面与网格机器人界面。
- **API 层** — 认证（钱包登录）、余额、向引擎路由订单，以及链上充值管道。
- **撮合引擎** — 中央限价订单簿、权威交易账本以及成交执行。完全自研。
- **网格服务** — 编排自动化网格策略：构建网格、通过引擎下单，并随订单成交推进策略。参见[网格交易](Grid-Trading.md)。
- **链上** — 一个 EVM 充值合约(金库)；充值被检测到后贷记至交易余额。参见[充值与提现](Deposits-and-Withdrawals.md)。

## 设计原则
- **权威账本** — 撮合引擎是成交与余额的权威来源。参见[余额](Balances.md)。
- **确认，而非假设** — 成交依据权威成交数据来确认，而非从含糊的信号中推断。参见[订单对账](Order-Reconciliation.md)。

另见：[账本完整性](Ledger-Integrity.md) · [概览](Overview.md) · [余额](Balances.md)。
