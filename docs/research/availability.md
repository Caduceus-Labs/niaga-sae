# Research: Availability / architecture

**Status:** stub — not started
**Question:** How to harden the PC-first + home-wifi setup cheaply?

## What we know

- Constraint: **PC-first, home wifi**. If the main PC is down or wifi is down,
  the cashier is down.
- Failure modes and cheap fixes:
  - main PC sleeps/dies → dedicated always-on mini box (or repurposed laptop)
  - wifi blips → wire the server to the router; tills queue sales offline
  - power out → small UPS on the server
  - data loss → nightly backup
- Architectural fork: thin-client vs local-first.
- Sweet spot for a small grocery: one cheap always-on box, wired, on a UPS.

## What's still unknown

- How reliable is the home wifi actually?
- Is one always-on box acceptable, or do we need per-till resilience?
- What does local-first cost in complexity (sync/conflict)?
- Budget ceiling?

## Reference

See `FOUNDATION.md` §9.
