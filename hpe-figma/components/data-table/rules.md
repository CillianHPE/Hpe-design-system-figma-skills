# Data table rules

A data table is a native grid of connected HPE V2 cell instances. To build one, follow every rule. To audit one, check every rule against the nodes and report the ones that fail. Keys and property values are in `reference.md`.

Before building, ask when something material is unclear, such as which column identifies the record, or whether rows are selectable.

## Grid

1. The frame is named exactly `DataTable` and has `layoutMode: "GRID"`. The name matches the code component `<DataTable>`. Nested row frames, a layout-grid overlay or hand-positioned cells do not count.
2. `spacing/none` (0px) is bound to all 4 paddings and both grid gaps, and `radius/none` (0px) to all 4 corners.
3. "Clip content" is off.
4. There is 1 column track per displayed column, including a selection or actions column. There is 1 header row, 1 row per record, and a footer row only for summaries. No holes, overlaps or spare tracks.
5. Every cell is a direct child of the grid, placed at an explicit row and column with a span of 1, and fills its grid area in both directions. Do not rely on child order.
6. Row tracks hug, so a wrapped cell grows its whole row. Column tracks size to their content. 1 descriptive column flexes only when the table has to fill a width.
7. Titles, toolbars and pagination sit outside the grid.

## Cells

8. Every cell is a connected V2 instance with its library layer name: `Header Cells - V2` in the header row, `DataCell - [Slot]` in body rows, `Footer Cells - V2` in the footer row. Their own padding and tokens are untouched.
9. **Header:** `Kind=text` with the label in its text property, aligned to match the column. A selection column uses `Kind=selectable`.
10. **Units:** a column whose values have a unit, such as MB, GB or %, has `show Units` on and the unit in `Unit Text`. The unit is never typed into the header text: "Capacity" with a unit of "GB", not "Capacity (GB)".
11. **Body:** text and numbers use `Content=string`, with the value in the text property. Links, checkboxes, radio buttons, status indicators and other components use `Content=slot`. `State=enabled` by default.
12. **Primary column:** the first data column, which identifies the record. A leading selection column, holding a checkbox or a radio button, is a utility column and does not count. The primary column is a plain text cell with `is Primary="true"` on every body cell, and no extras such as an avatar. Other text cells take `"false"` and slot cells take `"n/a"`. If the identifier has to be an Anchor in a slot, keep the Anchor's own styling and do not fake the weight.
13. **Slot content:** the slot stacks its content vertically. To put 2 things side by side, wrap them in 1 horizontal frame with a gap of `spacing/3xsmall` (6px), and bind any text in it to the `dataCell` tokens.
14. **Dates and times:** `Date and Time - V2`. Set the `Format` on its nested time before setting the time text.
15. **Row actions:** `Menu - [Slot]` with `is Icon Only=True`, and its nested button at `Size=xSmall` so the row stays 48px.
16. **Footer:** only for column summaries. Do not invent totals.
17. **Last body row:** the bottom border is off on every cell in it, by binding the border color to `color/transparent`. The header and every other row keep theirs. Recheck after adding, removing or reordering rows.

## Content

18. Only what was asked for is present. No selection, sorting, resizing, actions or footer just because the components support them.
19. The identifying column comes first. Headings are short, readable labels in sentence case, not raw field names: `Serial_No` becomes "Serial number". Ask or flag when a field name is unclear.
20. The primary column is not wrapped or truncated. Headings, numbers and statuses are never truncated.
21. A value that has not been set shows `--`. Real `0` and `false` values are kept. "N/A" is used sparingly, only when a column does not apply to that record.
22. Quantities are right-aligned, with their header and footer cells. An ID containing digits is not a quantity.
23. A status has a shape, a color and a text label, using the status icons in `../../shared/gotchas.md`.
24. If rows hold checkboxes, links or menus, navigation is an Anchor in the primary column, with no row hover state. A clickable row is used only when navigation is the row's only action.
25. The table is only as wide as its content needs, and the data sets its height.
26. The headings, records and summaries match the data given.

## Check

27. In a screenshot of the whole table, nothing is clipped, column edges line up, and wrapped rows have grown to fit. Check a large table in sections.
