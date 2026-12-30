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
  with one or more line items (item, quantity, packaging unit, unit price).
- Model **units as packaging**: each item has a base unit (smallest sold — pack
  for cigars) and packaging units with conversion factors, **configured per
  item**. For cigars: 1 press = 10 pack; 1 bal = 10 press (= 100 pack), some
  items 1 bal = 20 press (= 200 pack). The store buys in **bal**; stock is
  stored in base units only.
- A purchase line's **unit price (*harga beli*) is the origin of the item's cost
  basis**, expressed per base unit. The system now owns that number instead of a
  human typing it later. Default policy is **latest purchase price**; legacy
  stock with unknown cost falls back to **moving average**.
- HPP uses the **full purchase price**; supplier discounts are separate
  transactions and are not tracked here.
- Receiving a purchase increases **stock** (the physical spine) in base units —
  goods in. Packaging availability is derived (sellable bal = floor, physical
  boxes = ceil).
- The **current cost basis of an item becomes queryable**, and it is traceable
  back to the purchase line that set it.
- **Out of scope** (deliberately deferred): settling the supplier debt
  (*hutang*/AP), the two-books model, POS/cashier, stock opname, returns, the
  mobile app, discount tracking, and any UI. This slice is the domain core plus
  its persistence.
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

## Resolved in this change

- **Costing method**: latest purchase price per base unit by default; legacy
  stock whose cost is unknown falls back to the moving weighted average of
  known-cost purchases.
- **Units / packaging**: stock is held in one base unit; bal and press are
  packaging conversion factors, **configured per item** (cigars: 1 press = 10
  pack, 1 bal = 10 or 20 press). Purchases are entered in bal. Sellable bal =
  `floor(stock ÷ factor)`; physical boxes = `ceil(stock ÷ factor)`; opname
  accepts "bal + loose".
- **Scope of "stock"**: include stock-in — a purchase without goods-in is not a
  purchase. "Stock-in" is the goods-in created by a purchase, **not** opname;
  opname stays out of scope and currently cannot be finalised. Stock is *book
  stock* only.
- **Discount**: HPP uses the full purchase price; supplier discounts are
  separate transactions and are not tracked in this slice.

## Still open

- **Rounding of cost per base unit** (packaging price ÷ factor is rarely exact).
- **Factor edits** — if an item's packaging factors ever change, keep the old
  factor for history or overwrite?
