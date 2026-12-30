# Tasks — add-purchasing-cost-basis

> Each task should land as a small PR. Tests and docs for a group live in that
> group, not deferred to the end.

## 1. Solution scaffold

- [ ] 1.1 Create the solution and the four projects `Domain`, `Application`, `Infrastructure`, `Tests` with the dependency directions from design D1 (Domain references nothing); verify with `dotnet build` that the solution compiles and that `Domain` has no reference to `Infrastructure` or EF Core.
- [ ] 1.2 Add xUnit to `Tests` and confirm `dotnet test` runs green on the empty solution.

## 2. Domain model — value objects

- [ ] 2.1 Implement `Money` as integer rupiah with arithmetic (add, subtract, non-negative guard, equality); unit tests cover no-decimals and rejection of negative amounts.
- [ ] 2.2 Implement `Quantity` (positive integer) and `UnitPrice` (Money) with validation; unit tests cover the invalid-value cases (zero/negative qty).
- [ ] 2.3 Implement `Packaging` (name + positive integer factor to the base unit and base-unit conversion (`qty × factor`), configured per item; unit tests cover per-item factors (cigar: 1 press = 10 pack; 1 bal = 10 press = 100 pack, another item 200) and reject a non-positive factor.

## 3. Domain model — the `Pembelian` aggregate

- [ ] 3.1 Implement `Pembelian` (root) + `PembelianLine` with `AddLine`; enforce "at least one line" and recompute line totals on change; unit tests cover the reject-empty-purchase scenario and a multi-line total.
- [ ] 3.2 Implement the `PembelianDicatat` domain event, raised on recording a purchase, carrying item id + base-unit quantity + cost per base unit; unit test asserts the event is raised with the right payload.
- [ ] 3.3 Implement `CostBasisPolicy` (design D4: latest price per base unit, moving-average fallback for unknown-cost stock) behind an interface; unit tests cover both paths.

## 4. Application — the use case

- [ ] 4.1 Implement the `RecordPembelian` command + handler (the driving use case) with an in-memory `IPembelianRepository`; unit test drives the full path purchase → aggregate → stored → event raised.
- [ ] 4.2 Implement the stock-in event handler consuming `PembelianDicatat` (design D5) against an `IStockRepository`; unit test asserts stock on hand increases by the base-unit quantity (spec: stock increases by the converted quantity).

## 5. Infrastructure — persistence (schema derived last)

- [ ] 5.1 Configure EF Core + SQLite `DbContext`, mapping `Pembelian`/`PembelianLine` and the value objects (Money → integer column); integration test round-trips a purchase and asserts the money value survives exactly.
- [ ] 5.2 Implement `IPembelianRepository` / `IStockRepository` over EF Core; integration test re-reads a saved purchase (including lines) with no data loss.
- [ ] 5.3 Add a dev seed (2 items, 1 supplier) and a `dotnet run` entry that records the spec's example purchase against a real SQLite file; verify the DB file is created and the row is present.

## 6. Query — cost is queryable and traceable

- [ ] 6.1 Implement the "current cost of item" query returning the cost value and its source purchase line (spec: cost basis is queryable and traceable); test asserts the returned source line is the one that set it.
- [ ] 6.2 Add a test asserting the invariant "no operation sets cost except recording a purchase" (design D7 / spec: cost cannot be set outside purchasing) — enumerate cost-affecting operations and assert the only writer is `RecordPembelian`.
- [ ] 6.3 Implement the derived packaging view (sellable bal = floor, physical boxes = ceil) and the opname "bal + loose" count normaliser (spec: packaging availability is derived; opname accepts packaging plus loose); tests cover 43 and 201 base units with a 100 factor.

## 7. Integration check

- [ ] 7.1 End-to-end test over a temp SQLite file: record the spec example purchase → assert cost basis, stock increase, and traceability in one run; verify `openspec validate add-purchasing-cost-basis` passes.

## 8. Docs

- [ ] 8.1 Write `docs/purchasing.md` covering the module boundary, the cost-basis rule, and the stock-in seam; verify the doc's example commands run as written.
