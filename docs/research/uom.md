# Research: Units & packaging

**Status:** model decided for slice 1 — conversion factors still unknown
**Question:** We buy in bal, sell in smaller units — how is stock kept, and
what does "bal" mean to the owner?

## What we know

- The store buys in **bal**; purchasing is always entered in bal.
- It used to sell only in bulk (*party*); it now also sells smaller units
  (karton → pcs). HPP is needed for those smaller units.
- The owner wants stock readable in **bal** ("keep bal as bal").
- Model (design D8): stock is stored in **one base unit** (smallest sold);
  bal and karton are packaging with integer conversion factors. Stock is never
  stored per packaging level.
- Derived views: **sellable bal = floor(stock ÷ factor)** — an opened bal is
  not sellable as a bal; **physical boxes = ceil(stock ÷ factor)** — an opened
  box still counts as a box when counting the shelf.
- Operational rule: an opened bal is counted the same as an unopened bal on the
  shelf, but is expected to be finished down to the karton. That is a counting
  convention, not a stock state.
- Opname accepts "bal + loose" and normalises to base units.

## What's still unknown

- Actual factors: 1 bal = ? karton = ? pcs — fixed per item, or supplier-dependent?
- Which units are actually sellable per item (karton as a sale unit, or only pcs)?
- Rounding of cost per base unit (see `costing.md`).

## Next

- Ask the owner/field for the real conversion factors; then UoM persistence can
  land.
