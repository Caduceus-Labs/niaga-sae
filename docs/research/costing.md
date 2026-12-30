# Research: Costing (harga beli → HPP → profit)

**Status:** resolved for slice 1 — rounding still open
**Question:** Who owns the cost basis, and how does it flow into profit?

## What we know

- The incident: an item's initial buying price (harga beli) was set too small
  → profit misreported. **A cost bug, not a profit bug.**
- Cost basis is shared across Procurement (born), Inventory (valued), Sales
  (consumed), Accounting (booked) — a shared kernel.
- Purchasing is the source of truth for cost — and purchasing is the module
  the old/new software do not cover.
- **Default costing method: latest purchase price per base unit.**
- **Legacy stock with unknown cost falls back to moving weighted average** of
  known-cost purchases (the old stock's cost is gone; average is the fallback).
- **HPP uses the full (gross) purchase price.** Supplier discounts arrive as
  separate transactions and are not tracked — discount does not reduce cost.
- Cost basis is derived per base unit from the packaging price: packaging price
  ÷ conversion factor (via the UoM model, see `uom.md`).

## What's still unknown

- Rounding of cost per base unit (packaging price ÷ factor is rarely exact).
- How profit is computed per transaction (at the till).
- Where the owner wants to see margin.

## Reference

See `FOUNDATION.md` §2 and §6.
