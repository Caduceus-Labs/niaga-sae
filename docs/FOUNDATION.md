# niaga-sae — Foundation

> A small-grocery ERP for Indonesian retail, built for real-world constraints.
>
> **This is the source of truth for the project.** It is a living document —
> update it as the domain is explored and decisions are made. Specs, changes
> and research hang off this.

---

## 1. What this is

`niaga-sae` is an ERP-ish system for a small Indonesian grocery / retail store.
It covers:

- **purchasing** — buying from distributors
- **stock opname** — physical stock count
- **cashier (POS)** — selling to customers
- **accounting** — two books: cashflow vs tax
- **returns (retur)** — customer → us, and us → supplier

It is being built as an **owned system**: the store currently runs on an old,
closed POS product from a sole developer — which cannot be integrated, cannot
be extended without that developer, and has produced a real cost/profit error
(see §2).

It is also a deliberate learning ground for domain-driven design, and a public
portfolio piece.

---

## 2. Why (the problem)

### The current situation

- The store runs on an **old POS system**. It covers sales and a manually
  editable "master stock", but **does not cover purchasing**.
- A **newer product** was bought from a sole developer. Still no purchasing.
  It is old, and integration with a mobile app is blocked:
  - requires the sole developer's permission, or
  - commissioning another app from him — which he would outsource to another
    freelancer, whose quality is not trusted.
- A concrete incident: when editing an item's **initial buying price
  (harga beli)**, the developer had set an initial amount that was very small,
  which misreported the profit achieved from a transaction.

### The insight

The profit error is not a bug in profit — it is a bug in **cost**, reported
faithfully. Without purchasing, the cost basis is hand-typed with no source of
truth behind it. Everything downstream (margin, both books, what the owner
thinks they earned) inherits the error.

> **Purchasing is not a missing module. It is the source of truth for cost.**

### The goal

- Take ownership of the stack.
- Own the cost basis → own the profit number.
- Learn the domain in and out (a DDD case study).
- Ship a public portfolio piece: an ERP for small Indonesian grocery retail,
  designed for the real constraints (see §9).

---

## 3. Domain map

```
   SUPPLIER                 US (TOKO)                 CUSTOMER
      |                         |                          |
      |     purchasing          |      cashier / POS       |
      +------------------------>|------------------------->|
      |     (barang masuk)      |      (barang keluar)     |
      |                         |                          |
      |<------------------------+                          |
      |   retur ke supplier     |                          |
      |   (barang balik)        |<-------------------------+
      |   -> barang baru ATAU   |   retur dari customer    |
      |      uang               |   (barang balik)         |
      |                         |   -> refund only         |
                                |
                                v
                          [   STOCK   ]
                                ^
                                |
                          stock opname
                          (hitung fisik)
```

Return flows are **not symmetric**:

```
  retur dari customer :  barang balik -> kas KELUAR   (refund only, no credit)
  retur ke supplier   :  barang balik -> barang BARU  (tukar)
                                       ATAU  kas MASUK (refund)
```

---

## 4. Two spines

Every movement has a physical side (barang) and a money side (uang).

```
        PHYSICAL SPINE              MONEY SPINE
        (barang)                    (uang)

        pembelian   ------------>   hutang        (utang ke distributor)
        kasir / POS ------------>   kas masuk     (tunai)
                    ------------>   piutang       (bon)
        retur cust  ------------>   kas keluar    (refund only)
        retur supp  ------------>   kas masuk     (kalau dapat uang)
                                    barang baru   (kalau tukar)
        utang       ------------>   kas keluar    (bayar hutang)
        piutang     ------------>   kas masuk     (terima piutang)
```

Two credit loops, mirror images of each other:

```
   LOOP 1 - we owe the distributor  (utang / AP)
   pembelian ---> hutang ---> [utang] ---> kas keluar

   LOOP 2 - the customer owes us    (piutang / AR)
   kasir(bon) --> piutang --> [piutang] --> kas masuk
```

**bon** (customer credit) exists today and is meant to be **tapered over time**.
The model must support it now (per-customer limits, aging) and let it shrink.

---

## 5. Roles (hats)

These are **activities, not people**. One person can hold several hats.

```
  ACTIVITY      SPINE TOUCHED     MOVES                        MODULE
  ----------    --------------    -------------------------    -----------
  pembelian     physical + money  barang masuk + hutang        purchasing
  gudang        physical          stock count / opname          stock
  kasir         physical + money  barang keluar + kas masuk     POS
  utang         money             bayar hutang ke distributor   AP
  piutang       money             terima piutang dari customer  AR
  owner         both              oversight, both books         reporting
```

One login = one person; a person may hold many hats (kasir today, gudang
tomorrow, owner always).

---

## 6. Bounded contexts (DDD)

```
   +----------------+        +----------------+        +----------------+
   |  PROCUREMENT   |        |   INVENTORY    |        |     SALES      |
   |  (pembelian)   |        |   (gudang)     |        |    (kasir)     |
   |                |        |                |        |                |
   |  order, terima |        |  stok, opname  |        |  jual, kas,    |
   |  HARGA BELI    |        |  item master   |        |  bon           |
   +-------+--------+        +-------+--------+        +-------+--------+
           |                         ^                         |
           |  sets cost              | moves stock             | creates
           v                         |                         v
   +----------------+        +----------------+        +----------------+
   |    COSTING     |<-------|    RETURNS     |------->|  ACCOUNTING    |
   |  HPP, profit   |        |    (retur)     |        |  utang/piutang |
   |                |        |   both ways    |        |  2 books       |
   +----------------+        +----------------+        +----------------+
```

**The seam: cost basis is shared** across Procurement (born), Inventory
(valued), Sales (consumed), Accounting (booked) — a shared kernel, and exactly
where the old system went wrong.

---

## 7. Two-books model

```
   REAL BOOK (cashflow)          TAX BOOK
   = all real transactions   ->  = real book
   = the truth                   - remove some transactions
                                 + add some (tax / loan adj.)
                                 = a managed derivative
```

Not two independent ledgers. One set of source transactions, plus adjustments
on top.

---

## 8. Deployment shape

```
   FIELD (now)          OWNER (now)         MONITORING (later)
   -----------          -----------         ------------------
   native Windows       web                 mobile app
   kasir, gudang        reports, 2 books    "nice to have"
```

---

## 9. Constraints

- **PC-first. Home wifi network.**
- Failure modes: if the main PC is down or the wifi is down, **the cashier is
  down**.
- Availability is something to improve — cheaply.
- **No real-time physical stock.** A physical count (opname) is needed, but the
  store cannot finish and finalise it. The system's stock is therefore **book
  stock** only — never assume it equals the physical shelf. Opname, whenever it
  happens, is the correction.
- **Packaging hierarchy.** Goods are bought in **bal**; they are now also sold
  in smaller units (for cigars: bal → press → pack). Stock is stored in one base
  unit; packaging units are configured **per item** with conversion factors
  (e.g. 1 bal = 10 press, 1 press = 10 pack; some items 1 bal = 20 press). The
  owner still wants to read stock in bal, so pack views are derived, not stored.
  An opened bal is not sellable as a bal.

Hardening options (ranked, cheapest first):

```
  FAILURE                FIX                                  COST
  -------------------    ---------------------------------    ------------
  main PC sleeps/dies    dedicated always-on mini box         ~low
                         (or repurpose an old laptop)
  wifi blips             wire the server to the router        ~cable
                         + tills that queue sales offline
  power out              small UPS on the server
  data loss              nightly backup to USB / cloud
```

The architectural fork:

- **thin-client** — tills talk to a server; wifi down = dead; simple.
- **local-first** — each till has its own DB, works alone, syncs later;
  resilient, harder (conflicts).

For a small grocery the sweet spot is usually **one cheap always-on box, wired
to the router, on a UPS** — that kills the "main PC" and "power" problems for
very little money. Local-first is the bigger hammer you reach for only if wifi
is genuinely unreliable.

---

## 10. Tech stack

- **Language**: C# (.NET)
- **Persistence**: EF Core + SQLite (single-file, local-first friendly)
- **API**: ASP.NET Core minimal APIs
- **Desktop (field)**: **Avalonia** — develop on macOS, ship a Windows `.exe`
  *(confirmed)*
  - Base theme: Avalonia's built-in `FluentTheme` (or a community theme:
    FluentAvalonia, Material.Avalonia, Semi.Avalonia, SukiUI) — not from scratch.
  - Design system: own tokens + components layered on the base theme.
- **Web (owner)**: Blazor
- **Tests**: xUnit

> WIP — record stack decisions here as they are confirmed.

---

## 11. Glossary (TBD)

The vocabulary risk is **low**: the field already uses software, so the
software's labels are the field's vocabulary. Harvest by screenshotting the
existing old + new software.

Provisional terms seen in this exploration (to be confirmed against the
software):

```
   pembelian   purchasing from distributor
   gudang      warehouse / stock room
   opname      physical stock count
   kasir       cashier / POS
   utang       accounts payable (we owe distributor)
   piutang     accounts receivable (customer owes us)
   bon         customer credit sale
   retur       return
   harga beli  buying price / cost basis
   HPP         cost of goods sold
   nota/struk  receipt
   bal         bulk buy unit (box / bale)
   press       bal's sub-unit for cigars (1 bal = 10 or 20 press)
   pack        smallest unit for cigars (base unit; 1 press = 10 pack)
   satuan      base unit (smallest unit sold)
```

---

## 12. Open questions / research threads

Detailed notes live in `docs/research/`.

- **lexicon** — harvest vocabulary from the existing old + new software.
- **two-books** — the exact "remove some, add some" mechanics.
- **opname** — how selisih adjusts stock.
- **costing** — harga beli → HPP → profit; who owns the cost basis.
- **uom** — units & packaging: buying in bal, selling smaller, derived pack views.
- **availability** — cheap hardening: mini box, UPS, wired, local-first?
- **integration** — old software limits, mobile monitoring later.
- **bon-policy** — how to taper customer credit without breaking it.
