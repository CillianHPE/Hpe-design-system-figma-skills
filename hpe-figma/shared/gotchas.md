# Figma gotchas

A list of mistakes seen in past Figma output. It grows as the user works.

## Using the list

- **Before building or editing in Figma:** read every gotcha and avoid it.
- **When asked to check an output:** inspect the given frame against every gotcha, fix what breaks one, and report briefly what was fixed, by gotcha title.
- **Scope includes slot content inside instances.** Content placed into a slot (list items, containers, content headers, app shell zones) is editable and counts, however deeply nested. Set `figma.skipInvisibleInstanceChildren = false` so hidden layers are seen.
- If a gotcha does not apply to the work at hand, skip it silently.

## Adding or changing a gotcha

When the user reports an issue or says to add a gotcha, edit this file straight away, then confirm in one line. Do not ask for confirmation first.

- Add it to the list below in the format shown, written as a rule that holds for future work, not as a note about the current file.
- If it overlaps an existing gotcha, update that one instead of adding a duplicate.
- If the user says a gotcha is wrong or no longer applies, change or remove it.
- Then fix the issue in the current work as well, if there is any.

Format:

```
### Short title
**Wrong:** what the output did.
**Right:** what it should do.
```

## Gotchas

<!-- New gotchas go below this line. -->

### Icons use the icon wrapper
**Wrong:** placing an icon on the canvas directly, as a bare icon instance or vector.
**Right:** place an instance of the "⌽ Icon Wrapper - V2" component and set the icon through its nested "Icon" instance.

### Headings use the heading component
**Wrong:** adding a heading to the canvas as a plain text layer.
**Right:** place an instance of the "Heading - V2" component and set the heading text on it.

### No border on the last row or item
**Wrong:** leaving the border on the last row of a data table or the last item of a list.
**Right:** turn the border off on the last row or item. Recheck after adding, removing or reordering rows, so only the last one has it off.

### Grouping frames in data tables and lists use spacing none
**Wrong:** frames that group rows or items in a data table or list with raw 0px, unset or other values for gap or padding.
**Right:** bind the spacing none (0px) token to the vertical gap, horizontal gap and padding on all four sides of every grouping frame.

### Content header zones hold only what is used
**Wrong:** leaving unused or hidden layers in the "Leading" or "Trailing" slot of a ".Content header" instance, for example a hidden "Icon wrapper", "Pre title" or "Sub title".
**Right:** delete everything inside the "Leading" and "Trailing" slots that is not needed for the look, so each slot contains only the layers that are actually shown. Keep the slots themselves, even when one is empty or hidden, and never edit the ".Content header" main component.

### Toggle group items that show a status use the status icon and color
**Wrong:** a "⌽ Item - ToggleGroup" that represents a status (for example Healthy, Warning, Critical, Unknown) keeping a generic icon in the default `fig/toggleGroup/item/rest/iconColor` token.
**Right:** by default, icons in toggle group items keep `fig/toggleGroup/item/rest/iconColor`. The exception is an item that represents a status: swap its icon for the matching status icon and bind that icon's color variable. Leave the label text color and the rest of the item on the toggle group tokens.

| Status | Icon | Color variable |
| --- | --- | --- |
| Critical | `status-critical` | `color/icon/critical` |
| Warning | `status-warning` | `color/icon/warning` |
| Good, OK, Healthy | `status-good` | `color/icon/ok` |
| Info | `status-info` | `color/icon/info` |
| Unknown | `status-unknown` | `color/icon/unknown` |
| Disabled | `status-disabled` | `color/icon/default` |

If a label does not clearly map to one of these statuses, flag it instead of guessing. Guidance: https://design-system.hpe.design/templates/status-indicator

### Dividers are a full-width line on the weak border tokens
**Wrong:** separating content sections with a rectangle, a raw-coloured line, a fixed-width line, or extra padding alone.
**Right:** use a 1px horizontal line layer named "Divider", stroke bound to `color/border/weak`, stroke weight bound to `borderWidth/default` (1px), set to fill the width of the frame it sits in. Place it between content sections in a detail zone (and anywhere else a divider is needed).

### Actions menus use the menu component
**Wrong:** representing an actions menu with a "Button - V2" instance, for example an "Actions" button in the trailing area of a detail zone header.
**Right:** place an instance of the "Menu - [Slot]" component from HPE Design System Components V2 for any control that opens a list of actions, and set its label on the menu's own button. Use "Button - V2" only for a control that performs a single action.

### Card text stays inside its shape
**Wrong:** placing a card's title and description as sibling layers beside its background shape, so they can be selected independently from the card.
**Right:** contain the title and description within the card shape or a single card group, so selecting the card selects its text and background together.
