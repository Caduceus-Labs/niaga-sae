# Proposal — add-purchasing-cost-basis

## Why

The store's profit number is wrong because its **cost basis is hand-typed**, with
no source of truth behind it (FOUNDATION §2). Everything downstream — margin,
both books, what the owner thinks they earned — inherits that error.

Purchasing is the missing source of truth for cost. This change is the first
slice: make the system **record a purchase and let that record establish the
cost basis**, so cost can never again be invented at the point of sale.

## What Changes

- Introduce **purchasing**: record a supplier purchase note (*nota pembelian*)
  with one or more line items (item, quantity, unit price, discount).
- A purchase line's **unit price (*harga beli*) is the origin of the item's cost
  basis**. The system now owns that number instead of a human typing it later.
- Receiving a purchase increases **stock** (the physical spine) — goods in.
- The **current cost basis of an item becomes queryable**, and it is traceable
  back to the purchase line that set it.
- **Out of scope** (deliberately deferred): settling the supplier debt
  (*hutang*/AP), the two-books model, POS/cashier, stock opname, returns, the
  mobile app, and any UI. This slice is the domain core plus its persistence.
- **BREAKING**: none (greenfield — no existing behavior to break).

## Capabilities

### New Capabilities

- `procurement/purchasing`: recording supplier purchases and establishing the
  cost basis of goods. Owns the purchase aggregate and the rule that cost
  originates from purchasing — the shared kernel named in FOUNDATION §6.

### Modified Capabilities

- _(none — first change in the project; no existing specs)_

## Impact

- **New bounded context slice**: `procurement` (Procurement → Costing seam).
- **Domain**: a `Pembelian` aggregate with `PembelianLine` entities and
  `Money` / `Quantity` / `UnitPrice` value objects; a `PembelianDicatat` domain
  event that carries the cost basis forward.
- **Persistence**: a new schema, *derived from the model* (EF Core + SQLite) —
  not designed first.
- **Downstream hooks** (interfaces only, not implemented here): stock valuation
  and accounting will consume the cost basis via the domain event.
- **No dependencies added** beyond what FOUNDATION §10 already names
  (.NET, EF Core, SQLite, xUnit).

## Open questions (to resolve in this change or flag for the next)

- **Costing method**: FIFO vs moving average vs latest price. Blocking for this
  slice (see `docs/research/costing.md`). Needs a decision.
- **Scope of "stock"**: does this slice post stock-in, or only cost basis?
  Recommendation: include stock-in — a purchase without goods-in is not a
  purchase — but keep valuation simple.
- **Discount on a line** (*disc %* / *disc Rp*): reduces the effective unit cost;
  confirm the convention against the legacy screen (`Input Nota Pembelian`).
