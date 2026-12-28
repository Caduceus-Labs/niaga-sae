# Research: Design system (Avalonia)

**Status:** stub — not started
**Question:** How do we build the Avalonia design system for the field app —
without starting from zero?

## What we know

- Desktop framework: **Avalonia** (confirmed) — develop on macOS, ship a
  Windows `.exe`.
- Avalonia does **not** ship a complete design system out of the box.
- But it ships base themes: `FluentTheme` (built-in), `Simple` (built-in).
- Community themes exist: FluentAvalonia (WinUI-like), Material.Avalonia,
  Semi.Avalonia, SukiUI, ShadUI.
- Approach: pick a **base theme**, define **tokens** (colour, spacing, type),
  then build **components** on top — atomic design, as in Ponder.
- The field app is used at a till: big tap targets, high contrast, fast entry.

## What's still unknown

- Which base theme fits the store — Fluent, Material, SukiUI?
- What is the visual identity? (monochrome + capsule, like Ponder?)
- Design in code (XAML previewer) or a design tool?
- Which components are needed first? (product grid, cart, receipt, …)

## Next

- Pick a base theme; sketch the tokens.
