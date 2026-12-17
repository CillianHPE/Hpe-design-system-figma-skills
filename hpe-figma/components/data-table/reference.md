# Data table reference

**Verified:** 2026-12-17. Keys and variant values go stale. Check them against the live component, and update this file when they differ.

## Component sets

From HPE Design System Components V2.

| Component set | Key |
| --- | --- |
| `DataCell - [Slot]` | `4ca7b13e5661ccda8370ff333e37e5193d03a156` |
| `Header Cells - V2` | `aa65677be3e6025491d365d58f9f832eb6988e0c` |
| `Footer Cells - V2` | `b7368655045b4cc8ccd991f38c0d7d34d8e760e6` |

The keys for `spacing/none` (0px) and `radius/none` (0px) are in `../../shared/components.md`. `color/transparent` has the key `e73f0db586df131c78384a738b5179feefd16a48`.

## Properties

| Component | Variants | Other properties |
| --- | --- | --- |
| `DataCell - [Slot]` | `State`: enabled, hovered, selected, disabled. `Aligned`: left, right. `Content`: string, slot. `Text behaviour`: hug, wrap, truncate, n/a. `is Primary`: false, true, n/a. | Text `Text / Number`. Slot `Cell Slot`. |
| `Header Cells - V2` | `Kind`: text, selectable, swap, slot. `Aligned`: left, right, center (selectable only), N/A (swap). `State`: enabled, hovered. | Text `Text` and `Unit Text`. Boolean `is Sortable`, `is Resizable` and `show Units`. |
| `Footer Cells - V2` | `Aligned`: left, right. | Text `Text`. Boolean `show Text`. |

- `Content=slot` only exists with `Text behaviour=n/a` and `is Primary=n/a`.
- The sort arrow is a nested `⌽ Sorting - Tables` instance in the header cell, with `Kind`: ascending, unsorted, decending.
- The cell slot's preferred components include `Anchor - V2`, `Button - V2`, `Menu - [Slot]`, `⌽ Control - CheckBox`, `⌽ Control - RadioButton`, `Avatar - V2`, `Status Indicator - V2` and `Tag - V2`.

## Sources

Not needed to run the skill. For checking the rules against their origin.

| Source | Link |
| --- | --- |
| Guidance | https://design-system.hpe.design/components/datatable |
| Knowledge base | https://github.com/grommet/hpe-design-system/blob/master/knowledge/core/data/components/data-table.yaml |
