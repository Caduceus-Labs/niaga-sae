# Research: Units & packaging

**Status:** model + real factors known — rounding still open
**Question:** We buy in bal, sell in smaller units — how is stock kept, and
what does "bal" mean to the owner?

## What we know

- The store buys in **bal**; purchasing is always entered in bal.
- It used to sell only in bulk (*party*); it now also sells smaller units.
  HPP is needed for those smaller units.
- The owner wants stock readable in **bal** ("keep bal as bal").
- **Cigars**: base unit is **pack** (smallest UoM).
  - 1 press = 10 pack
  - 1 bal = 10 press (= 100 pack) — some items 1 bal = 20 press (= 200 pack)
  - So factors are **per item, stored on the item master** — never hardcoded.
- Model (design D8): stock is stored in **one base unit**; packaging units are
  configured per item with integer factors to the base. Stock is never stored
  per packaging level.
- Derived views: **sellable bal = floor(stock ÷ factor)** — an opened bal is
  not sellable as a bal; **physical boxes = ceil(stock ÷ factor)** — an opened
  box still counts as a box when counting the shelf.
- Operational rule: an opened bal is counted the same as an unopened bal on the
  shelf, but is expected to be finished down to the pack. That is a counting
  convention, not a stock state.
- Opname accepts "bal + loose" and normalises to base units.

## What's still unknown

- Are factors ever changed for an item (packaging changes) → how is history kept?
- Which units are actually sellable per item (press a sale unit, or only pack)?
- Rounding of cost per base unit (see `costing.md`).

## Next

- Confirm per-item factor edit rules (point-in-time vs current).
