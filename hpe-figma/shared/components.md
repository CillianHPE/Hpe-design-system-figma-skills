# Using HPE components

Read this before placing or updating any component.

## Use the latest published component

1. Take the keys from the component's `reference.md`. They are hints, so confirm them against the live library.
2. Read the live property definitions before setting anything.
3. Place fresh connected instances from the HPE Design System Components V2 library. Match by key, not by name, because other libraries publish components with the same names.
4. Never use detached copies, V1 components, local lookalikes, or instances cloned from an example.
5. When updating, keep the instance's text, slot content and properties.

If the published component cannot be found or verified, stop and say so. Do not build a substitute from rectangles and text.

## Setting properties

- Text, boolean and slot property keys carry a generated suffix, such as `Text#30087:0`. Find the key by its name on the live instance.
- Variant values are strings. For example `is Primary` takes `"true"`, not `true`.
- Only set combinations the component actually has.
- Put content in slots through the slot itself. Never detach an instance.
- Do not override a component's own tokens, typography or colors.

## The none tokens

A raw 0 is never enough. Bind the token.

| Token | Variable key | Bind to |
| --- | --- | --- |
| `spacing/none` (0px) | `b8ec5cafab77643dc784c54da838c8e22d79cfaf` | `paddingTop`, `paddingRight`, `paddingBottom`, `paddingLeft`, and the gap: `itemSpacing` on an auto layout frame, or `gridRowGap` and `gridColumnGap` on a grid |
| `radius/none` (0px) | `e14731a64f5627b1ab4f19a1a260af4ca232b542` | `topLeftRadius`, `topRightRadius`, `bottomLeftRadius` and `bottomRightRadius` |

Both come from the Design Tokens - Semantic library. Other libraries hold tokens with the same names, so match by key.

## When the library has changed

Follow the live component, then update `reference.md` and its verified date.
