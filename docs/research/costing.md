# Research: Costing (harga beli → HPP → profit)

**Status:** stub — not started
**Question:** Who owns the cost basis, and how does it flow into profit?

## What we know

- The incident: an item's initial buying price (harga beli) was set too small
  → profit misreported. **A cost bug, not a profit bug.**
- Cost basis is shared across Procurement (born), Inventory (valued), Sales
  (consumed), Accounting (booked) — a shared kernel.
- Purchasing is the source of truth for cost — and purchasing is the module
  the old/new software do not cover.

## What's still unknown

- Is costing FIFO / average / latest price? Does it change per item?
- What happens to cost when buying price changes over time?
- How is profit computed per transaction (at the till)?
- Where does the owner want to see margin?

## Reference

See `FOUNDATION.md` §2 and §6.
