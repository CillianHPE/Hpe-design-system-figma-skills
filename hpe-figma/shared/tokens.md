# Tokens

Make sure nothing in scope is untokenized.

## Source of truth

Tokens are Figma variables from the HPE design system libraries connected to the file. The libraries have no styles, so never apply or create a style. Never invent a token name, create a local variable, or use a variable from another library.

## What to check

Every layer in scope, for these properties:

- **Color:** fills, strokes and effect colors.
- **Spacing:** padding on all 4 sides, and gap in both directions.
- **Typography:** font family, size, weight and line height on every text layer.

A raw value is untokenized. This includes zero: 0px padding or gap is bound to `spacing/none` (0px).

## Fixing

- **Exact match:** bind the token. The rendered value must not change.
- **Spacing with no exact match:** bind the closest spacing token, for example a raw 13px gap takes the 12px token. On a tie, use the smaller one. Report the layer, property, old value and token.
- **Color or typography with no exact match, or several candidates:** flag it. Do not guess. Several semantic color tokens can share 1 value, so pick by the layer's role only when it is unambiguous.
- **Inside a component instance:** change nothing. Report the raw overrides found.

## Verify

Re-read the scope and confirm nothing raw is left apart from what was flagged. Compare screenshots from before and after. The only visible change allowed is spacing snapped to its closest token.

Report values bound, grouped by color, spacing and typography, then spacing that was snapped, then anything flagged.
