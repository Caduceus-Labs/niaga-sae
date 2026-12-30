# Design — add-purchasing-cost-basis

## Context

Greenfield: no code exists yet (see `proposal.md` — Why). The foundation
(`docs/FOUNDATION.md`) fixes the bounded contexts (§6), the two spines (§4), and
the stack (§10: C#/.NET, EF Core + SQLite, xUnit). The design-relevant
constraint is the **cost basis shared kernel**: Procurement *creates* cost,
Inventory *values* stock with it, Sales *consumes* it, Accounting *books* it.
This slice owns the "creates" end and must leave a clean seam for the rest.

## Goals / Non-Goals

**Goals**

- Model purchasing as a **behavioural domain**, not tables: an aggregate with
  invariants you can test without a database.
- Make **cost originate from a purchase line** and be traceable back to it.
- Keep the persistence schema a *consequence* of the model (EF Core mapping),
  never its driver.
- Leave a declared seam (a domain event) for stock and accounting to consume.

**Non-Goals**

- No AP/`hutang` settlement, no two-books posting, no POS, no opname, no
  returns, no mobile, no UI. Those consume this slice later; they are not built
  here.
- No legacy data migration — there is no legacy store to import (greenfield).

## Decisions

**D1 — Layered (hexagonal) structure; the domain depends on nothing.**
`Domain` (aggregates, value objects, invariants, repository *interfaces*,
domain events) ← `Application` (command/query handlers, the use case) ←
`Infrastructure` (EF Core mappings, SQLite, DI) ← `Api`/`Tests` as driving
adapters. Rationale: this is the literal correction to "DB-first" — the model
cannot reference EF, so business rules can't leak into the persistence layer.
*Alternative:* a single project with folders — rejected, it tempts the schema to
drive the model.

**D2 — One aggregate: `Pembelian` (root) + `PembelianLine` (entities).**
All invariants live inside the aggregate: at least one line, non-negative
quantities, line totals recomputed on change. Load and save the aggregate whole.
Rationale: consistency boundary around the purchase; lines have no meaning apart
from their purchase. *Alternative:* `PembelianLine` as its own aggregate —
rejected, it would scatter the invariant "a purchase has ≥ 1 line".

**D3 — Value objects: `Money`, `Quantity`, `UnitPrice`, `Percentage`.**
`.NET` ships no first-party `Money` type (only raw `decimal` + `System.Globalization`
formatting), so `Money` is **owned by us** as a `readonly record struct` over an
**integer rupiah** amount (`long` minor units; IDR has no practical minor unit).
Rationale: ownership keeps the domain's rules — legal currency, rounding,
non-negativity — inside the domain, and integer rupiah is *exact* (no rounding
drift, no culture surprises). It is a domain value object: its rules are our
rules, not a package's.
*Alternatives considered:* **NodaMoney** (the maintained general-purpose library:
multi-currency, ISO 4217, rounding contexts, allocation) — rejected as overkill
for a single-currency grocery, and it would couple the domain core to a
third-party package; if multi-currency or allocation ever appears, adopt it
*wrapped behind our own `Money`*, never referenced from `Domain` directly.
**`decimal`** — rejected for this domain (IDR needs no minor unit); keep it as the
fallback only if multi-currency with cents appears. **`double`** — never:
floating-point money silently corrupts cost and profit, exactly the class of bug
this project exists to kill.

**D4 — Cost basis = the item's latest purchase unit price (net of discount).**
Kept behind a `CostBasisPolicy` interface so the method is one swappable policy,
not logic smeared across the codebase. Rationale: simplest correct-enough basis
for a first slice, and it matches the spec literally ("cost becomes P").
*Alternative:* moving weighted average or FIFO — more correct for profit, but
that is the `docs/research/costing.md` question; resolving it becomes its own
later change, and the policy seam makes that a local edit.

**D5 — Stock-in happens via a domain event, not inside the aggregate.**
`Pembelian` raises `PembelianDicatat` (carrying item + qty + effective unit
cost). An inventory handler in the Application layer applies it. Rationale: keeps
the "physical spine" movement decoupled from procurement, and previews the same
seam Sales/Accounting will use. *Alternative:* mutate stock directly in the
aggregate — rejected, it couples two bounded contexts.

**D6 — Repositories are interfaces in `Domain`; EF Core implements them in
`Infrastructure`. Schema is derived last.** Map `Pembelian`/`PembelianLine` to
tables after the model settles; there is no separate "schema design" step.

**D7 — `Barang` and `Supplier` are referenced by identity only.** They are thin
CRUD aggregates owned by other contexts; this slice holds their ids, not their
data. Rationale: keeps the domain deep where it matters and avoids gold-plating
master data.

## Risks / Trade-offs

- **Placeholder costing method (D4)** → isolated behind `CostBasisPolicy`; the
  swap to average/FIFO is one implementation, no spec change to this slice.
- **Event handler failure loses a stock movement** → for this slice run the
  handler in the same transaction (outbox deferred); revisit when reliability
  matters.
- **Over-modelling vs a grocery's CRUD reality** → kept in check by D7: only
  purchasing/costing is modelled richly.
- **Discount conventions** (per-*line* vs per-*nota*) are assumed per-line here;
  confirm against the legacy `Input Nota Pembelian` screen before building.

## Migration Plan

Greenfield — no migration. EF Core creates the SQLite schema on first run; ship
a small dev seed (a couple of items and a supplier) so tests and a manual smoke
run have data. Rollback is "delete the DB file" until real data exists.
