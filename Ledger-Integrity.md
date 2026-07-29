# Ledger Integrity: Failure Modes and Invariants

**Language**: **English** · [中文](zh/Ledger-Integrity.md)

> This page catalogues the **structural failure modes** that threaten a hybrid on-chain / off-chain exchange ledger, and the **invariants** Avodex enforces against them. Like the perp [adversarial-lessons survey](Perp-Adversarial-Lessons.md), it is principle-based: it describes *how the accounting is kept correct*, and intentionally omits incident, operational, and infrastructure detail.

An exchange like Avodex keeps value across several accounting surfaces at once — on-chain custody, the matching engine's authoritative in-memory ledger, a durable projection (read-model) of that ledger, per-bot [sub-ledgers](Balances.md), and the app-facing account balance. Almost no ledger bug is a "hack." Instead — exactly as with the [perp failure modes](Perp-Adversarial-Lessons.md) — **an assumption baked into the accounting quietly fails**, and the surfaces drift apart. Cataloguing those assumptions lets a venue enforce a machine-checked invariant for each, rather than discovering drift in production.

## The failure modes

| Class | The assumption that fails | What it produces |
|---|---|---|
| **1 — Untyped money** | "An amount is just a number." | A base-unit integer read as a human-decimal amount, or one asset's decimals applied to another (on-chain vs engine scaling). Silent phantom or mis-scaled balances. |
| **2 — Unreconciled parallel ledgers** | "The surfaces agree because they consume the same events." | The projection, sub-ledgers, and engine state drift apart with no invariant tying them; the drift is invisible until someone sums it. |
| **3 — Mint-before-conservation** | "Off-chain credit is safe because it's rare and reviewed." | The capability to credit a balance exists *before* a structural guarantee that every credit is backed. An unbacked or duplicated credit is indistinguishable from a real deposit. |
| **4 — Non-conserving recovery** | "Snapshot + replay restores the exact state." | Recovery reloads balances without checking them against an authoritative commitment, so it can silently drop or double-count rows — including previously-applied corrections. |
| **5 — Compensation by estimation** | "Reconcile the drift by crediting the aggregate difference." | Repaying from a Σ-difference instead of per-item attribution over-pays or double-pays — because the corrective credit is *itself* a new ledger row that re-enters the sum. |

These interlock: untyped money **creates** drift, unreconciled ledgers **hide** it, mint-before-conservation lets a *fix* become a new error, non-conserving recovery **reintroduces** already-healed drift, and estimation-based compensation **multiplies** it. The defence is the same shape as the perp lessons — treat each assumption as an attack target and enforce an invariant, not a happy path.

## The invariants

### A — Money is typed
Every amount carries its **asset and decimals**; conversions between contexts are explicit and total, never implicit. The scale from on-chain token decimals to canonical engine units is **chain-driven and single-authority** — exactly one component owns it, and any static decimals tables are cross-checked against that authority at start-up. An amount without a unit is treated as a bug, not a number.

### B — The engine ledger is authoritative; projections may lag
The matching engine's in-memory balance is the **gold standard** (see [Balances](Balances.md)). The durable projection is a *read-model* that can lag or drift, and is **never** the basis for moving money. Reconciliation, audits, and compensation all anchor on **signed authoritative reads** of the engine — never on projection sums. This is the same "confirm, don't assume" rule the [order reconciliation](Order-Reconciliation.md) uses for fills, applied to balances.

### C — Escrow closes to zero
When an order rests, it **reserves** funds; when it fills or cancels, that reserve is **consumed by the fill or released** back. So every *terminal* order must satisfy:

> **Σ(reserve + release) = 0** — no order leaves residue in escrow.

A continuous watchdog asserts this across terminal orders. A negative residue means funds were locked and never returned to the user — so it is surfaced as a **first-class "user funds stuck" signal**, detected by invariant rather than waited for as a support ticket. Because the watchdog reads the projection, a flagged residue is first **confirmed against the authoritative engine balance** (invariant B) before it is treated as a real loss — a projection that does not correspond to the authority (invariant G) can show a residue the engine's own ledger does not — or, in the mirror case, an apparent over-release the engine never performed.

### D — A projection guard replicates the authority's predicate, not a proxy
When the read-model decides whether to project an order's reservation, it must answer *"does this order rest on the book?"* using the **exact predicate the engine uses** (from the order's time-in-force and type), not a status label that merely *correlates* with resting. Guarding on a proxy signal projects phantom reservations for orders that never rested (for example, immediate-or-cancel orders that partially fill and then expire). The rule generalises: **derive a read-model from the same predicate as the authority, never from a proxy for it.**

### E — Recovery verifies before it serves
After a node rebuilds state from snapshot + replay, the reconstructed balances are **checked against an authoritative baseline / commitment before the node serves traffic**; a mismatch **fails closed** rather than serving silently-wrong state. Anchoring the *balance* state to a commitment — not only the trade history — is what makes recovery conservation-checkable in the first place.

### F — Compensation is attribution, never estimation
When a discrepancy must be repaid, each unit is **attributed to authoritative state** — per order, and per user via an economic identity:

> **owed = real inflows (on-chain deposits + entitlements) − outflows (withdrawals) − current authoritative holdings**

— all evaluated in authoritative units. Every credit is written under an **idempotent key** and **re-verified live against its target** afterward. The aggregate Σ-difference is **never** minted, because (per failure mode 5) a credit written to fix drift is a ledger row that would otherwise re-enter the very sum it was meant to close. This also caps naïve per-surface figures: a single ledger's local shortfall is only *real* to the extent the whole-user identity confirms it.

### G — The projection and the authority correspond, in both directions
A read-model can guard the right predicate (invariant D) and still be **incomplete**. The engine moves reserved funds on more than the obvious place-and-fill path: housekeeping such as clearing a crossed book, and other engine-internal adjustments to a resting order's quantity, also release or consume escrow. **Every** reserve, release, and fill the engine commits to its authoritative ledger must reach the projection — if one class of these effects is omitted, the read-model under-counts a maker's returned escrow and reports a *phantom* breach of the escrow-closure invariant (C) even though the engine's own ledger is balanced and no user funds are stuck. The rule in this direction: **a projection must be exhaustive over the authority's committed effects, not merely correct on the ones it happens to emit.** This completeness sits beside invariant D — D fixes *which* orders get projected, G fixes that *no committed effect is dropped* — and it is why a suspected escrow breach is always confirmed against the authoritative balance (invariant B) before it is treated as real.

Completeness has a mirror image that is easy to miss: the projection can also emit an escrow effect the authority never committed. Because a read-model re-expresses the ledger **additively**, some of its rows are **synthesised rather than derived** — the authority has no amount to hand it. The clearest case is a resting order's reservation being consumed by a fill: the reservation was a *real* debit at placement, so by fill time the engine has nothing left to move and commits a **zero-amount marker**. The projection must invent a non-zero row there, or it double-debits the maker. Invent it wrongly — attributed to the wrong order, or emitted after that reservation is already exhausted — and the read-model shows *more* released than was ever reserved. That is the exact mirror of the omission case: instead of a phantom stuck-funds residue it manufactures a phantom **over-release**, which downstream reads as minting. So the invariant is a **correspondence in both directions**, not one-way coverage. Neither direction implies a real loss by itself — in both, the engine's own ledger can be perfectly balanced — which is why both are confirmed against authoritative state (invariant B) before anyone acts on them, and why any *quantification* built on the read-model inherits its defects: a figure derived from projected escrow rows is a point estimate with error in both directions, not a bound.

This exposes a general trap in reconciliation checks. The natural way to enforce this invariant is a per-command assertion of the form **Σ(committed authority effects) = Σ(projected rows)** — but such a check can only compare rows that *have* an authoritative counterpart, so the synthesised rows must be **exempted from it**. The one place the read-model invents a number is therefore precisely the place the reconciliation cannot look; that is not a flaw in the assertion but a consequence of the same premise that made synthesis necessary. The rule it implies is general: **an invariant must declare what it does not cover**, in the check itself and not only in a design note — otherwise a green result is read as "everything was verified" when it means "everything comparable agreed." Surfaces a checker structurally cannot see need a *different* check, ideally one that does not consult the read-model at all: for escrow, comparing the authority's own held amount against what its currently-resting orders require is independent of every projected row, and settles in one step which side is wrong. Its limit is worth stating too — it can only be evaluated while the reservation is still live, so it verifies the present, not the past.

The same completeness has to scale past a single order's lifecycle. Value also moves on paths that no order owns — periodic settlements between counterparties, forced closes — and through entirely new settlement kinds added later; each such path is a fresh chance to omit a class of effect. A projection that is *re-derived per settlement kind* reopens that risk every time a kind is added, so the structural form of this invariant is to derive the projection from the authority's committed effects at a single seam — then coverage holds by construction for paths that do not exist yet. Completeness also propagates to the escrow-closure check (invariant C): that check is only as wide as the unit it groups by, so a reservation held by something longer-lived than an order — a margined position, say — must be closed under *that* unit's scope, or an order-scoped check silently cannot see funds a forced close failed to release.

## The one-line takeaway

> A ledger bug is almost never a theft — it is an assumption ("money is just a number," "the surfaces agree," "recovery is exact," "credit the difference") that held until it didn't. The job is to make each assumption a **checked invariant** before it fails, not after.

---

See also: [Balances](Balances.md) · [Order Reconciliation](Order-Reconciliation.md) · [Deposits & Withdrawals](Deposits-and-Withdrawals.md) · [Architecture](Architecture.md) · [Perp Adversarial Lessons](Perp-Adversarial-Lessons.md) · [Glossary](Glossary.md).
