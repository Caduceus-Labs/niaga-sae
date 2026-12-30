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

### Requirement: A purchase line establishes the cost basis

The effective unit price of a purchase line SHALL become the item's cost basis.
Recording a purchase is the only operation that sets an item's cost.

#### Scenario: Recording a purchase sets item cost

- **WHEN** a purchase line for item X is recorded at unit price P
- **THEN** item X's cost basis becomes P, net of that line's discount

### Requirement: Discount reduces effective unit cost

The system SHALL compute a line's effective unit cost as
`(quantity × unit price − discount) ÷ quantity`. Discount MAY be expressed as a
percentage or as an absolute rupiah amount.

#### Scenario: Percentage discount

- **WHEN** a line has quantity 100, unit price 155040, and 10% discount
- **THEN** the effective unit cost is 139536

#### Scenario: Absolute discount

- **WHEN** a line has quantity 100, unit price 155040, and Rp 155040 discount
- **THEN** the effective unit cost is 139536

### Requirement: Receiving a purchase increases stock

Receiving a purchase SHALL increase the stock on hand of each line's item by the
line quantity, in the item's stock unit.

#### Scenario: Stock increases by quantity purchased

- **WHEN** a purchase line of quantity Q for item X is received
- **THEN** item X's stock on hand increases by Q

### Requirement: Cost basis is queryable and traceable

The system SHALL expose the current cost basis of an item together with the
purchase line that last set it.

#### Scenario: Query current cost

- **WHEN** the current cost of item X is requested
- **THEN** the system returns the cost value and the source purchase line

### Requirement: Cost cannot be set outside purchasing

The system SHALL NOT provide any operation that sets an item's cost basis other
than recording a purchase.

#### Scenario: No manual cost entry

- **WHEN** the operations that affect item cost are enumerated
- **THEN** the only one that changes the cost basis is recording a purchase
