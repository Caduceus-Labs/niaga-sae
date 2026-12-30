# Spec Delta — procurement/purchasing

## Purpose

Records supplier purchases (*nota pembelian*) and establishes the cost basis of
goods, so that the cost of an item has a single source of truth owned by the
system — instead of a hand-typed field with nothing behind it.

## ADDED Requirements

### Requirement: Record a supplier purchase

The system SHALL let a user record a purchase note carrying a supplier, a
document date, payment terms, and one or more line items. A purchase with no
line items MUST be rejected.

#### Scenario: Record a valid purchase

- **WHEN** a purchase is submitted with a supplier and at least one line item
- **THEN** the purchase is stored and its identifier is returned

#### Scenario: Reject a purchase with no lines

- **WHEN** a purchase is submitted with no line items
- **THEN** the system rejects it with a validation error and stores nothing

### Requirement: Items have a base unit and packaging

The system SHALL model each item with a base unit (the smallest unit sold) and
zero or more packaging units, each with an integer conversion factor to the base
unit. Packaging is **configured per item** (stored, never hardcoded) — e.g. for
cigars the base unit is *pack*: 1 press = 10 pack, 1 bal = 10 press (= 100 pack),
and some items have 1 bal = 20 press (= 200 pack). A packaging factor MUST be a
positive integer.

#### Scenario: Convert a packaging quantity to the base unit

- **WHEN** a purchase line records 1 bal of a cigar item whose bal factor is 100
- **THEN** the line corresponds to 100 base units (pack)

#### Scenario: Factors vary per item

- **WHEN** item A has bal factor 100 and item B has bal factor 200
- **THEN** 1 bal of A is 100 pack and 1 bal of B is 200 pack

#### Scenario: Reject a non-positive conversion factor

- **WHEN** a packaging is defined with factor 0 or less
- **THEN** the system rejects it with a validation error

### Requirement: A purchase line establishes the cost basis

The effective unit cost of a purchase line — its total expressed per base unit —
SHALL become the item's cost basis. Recording a purchase is the only operation
that sets an item's cost.

#### Scenario: Recording a purchase sets item cost

- **WHEN** a purchase line for item X records 1 bal at Rp 100,000 (bal factor 100)
- **THEN** item X's cost basis becomes Rp 1,000 per base unit (pack)

### Requirement: Cost basis is latest price, with moving-average fallback

The system SHALL use the item's latest purchase price per base unit as its
default cost basis. When the item holds legacy stock whose cost is unknown, the
cost basis SHALL fall back to the moving weighted average of known-cost
purchases.

#### Scenario: New stock uses the latest price

- **WHEN** an item with no unknown-cost stock is purchased at price P per base unit
- **THEN** its cost basis is P

#### Scenario: Legacy stock uses the moving average

- **WHEN** an item holds stock with unknown cost and a purchase sets a known price
- **THEN** the cost basis falls back to the moving weighted average of known-cost purchases

### Requirement: HPP uses the full purchase price

HPP SHALL be computed from the full (gross) purchase price. Supplier discounts
are separate transactions and SHALL NOT change the cost basis; discounts are not
tracked in this slice.

#### Scenario: No discount adjustment

- **WHEN** a purchase line is recorded
- **THEN** the cost basis is derived from the full unit price, with no discount adjustment

### Requirement: Receiving a purchase increases stock in base units

Receiving a purchase SHALL increase the stock on hand of each line's item by the
line quantity converted to the item's base unit. Stock is stored in base units
only; it MUST NOT be stored per packaging level.

#### Scenario: Stock increases by the converted quantity

- **WHEN** a purchase line of 1 bal (factor 144) for item X is received
- **THEN** item X's stock on hand increases by 144 base units

### Requirement: Packaging availability is derived from base stock

The system SHALL derive packaging availability from base-unit stock. Sellable
bal = `floor(stock ÷ factor)`; physical box count = `ceil(stock ÷ factor)`. An
opened bal MUST NOT be sellable as a bal.

#### Scenario: A partially used bal is not sellable as a bal

- **WHEN** an item has 43 base units on hand and 1 bal = 100 base units
- **THEN** sellable bal is 0 and physical boxes is 1

#### Scenario: Full bal availability

- **WHEN** an item has 201 base units on hand and 1 bal = 100 base units
- **THEN** sellable bal is 2 and physical boxes is 3

### Requirement: Opname accepts packaging plus loose counts

The system SHALL accept a stock count entered as whole packaging units plus
loose base units, and normalise it to base units.

#### Scenario: Count entered as bal plus loose

- **WHEN** a count records 2 bal and 10 pack for an item with bal factor 100
- **THEN** the counted stock is 210 base units

### Requirement: Cost basis is queryable and traceable

The system SHALL expose the current cost basis of an item (per base unit)
together with the purchase line that last set it.

#### Scenario: Query current cost

- **WHEN** the current cost of item X is requested
- **THEN** the system returns the cost value and the source purchase line

### Requirement: Cost cannot be set outside purchasing

The system SHALL NOT provide any operation that sets an item's cost basis other
than recording a purchase.

#### Scenario: No manual cost entry

- **WHEN** the operations that affect item cost are enumerated
- **THEN** the only one that changes the cost basis is recording a purchase
