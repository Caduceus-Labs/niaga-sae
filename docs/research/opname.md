# Research: Stock opname

**Status:** stub — not started
**Question:** How does a physical stock count adjust stock (selisih)?

## What we know

- Opname = physical count (hitung fisik).
- It is a physical-spine only activity (gudang hat).
- A count produces a difference (selisih) against system stock.
- The store needs opname but **cannot finish and finalise it** — so system
  stock is book stock only; opname is the correction whenever it happens.
- Counts are entered as whole packaging (bal) plus loose base units (pcs) and
  normalised to the base unit — see `uom.md`.

## What's still unknown

- How is selisih booked — as an adjustment, a write-off, a cost?
- Is opname periodic or continuous? Full-store or per-item?
- Does opname happen while the till is open (conflict risk)?
- Does the selisih feed the two books (tax vs cashflow)?

## Reference

See `FOUNDATION.md` §3 and §5.
