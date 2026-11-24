---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `design/SPEC.md` and `design/CONTRACT.md`, bound 1:1 to approved mockups in `design/ui/overview.html` and `design/ui/reference/overview.png`.

## Tokens and icons
- Token source: `design/tokens/tokens.css` and `design/ui/fonts.css`.
- Brand icons live in `assets/brand/strata-icon.svg` and `assets/brand/README.md`.

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB`, hardcoded `rgb()` or `ColorF`, or literal spacing, radius, or font size where a token in `design/tokens/tokens.css` exists.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.
- Never change visual layout without updating `design/ui/` mockups and `design/CONTRACT.md` first.

## Static lint
- Run `python scripts/design-lint.py` (`strict` mode, `.conclave/design-lint.json`, enforced by `scripts/hooks/pre-commit`).

## Rendered check
- No built desktop app exists yet; each surface section must build or name its own rendered check.
- Planned built-app Playwright E2E harness: `D08 T01 §5` in `todo/08-desktop/TODO-01-app-shell.md`.
