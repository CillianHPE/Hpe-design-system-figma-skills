# Data reference

**Verified:** 2026-12-17. Keys and property names go stale. Check them against the live library, and update this file when they differ.

## Components

From HPE Design System Components V2.

| Component | Type | Key |
| --- | --- | --- |
| `Toolbar` | Component | `5b6baebcb2142158a537a8e4ed1b255ae1ead50e` |
| `Pagination - V2` | Component set | `6d5e0b52ba1b2d6d60ebef5d0bfbb757328f3729` |
| `Empty State - V2` | Component set | `2b4022a8ae3bd784451d0bf36af1d40ed97ad242` |

The keys for `spacing/none` (0px) and `radius/none` (0px) are in `../../shared/components.md`.

## Toolbar parts

`Toolbar` has 5 slots: `Find controls`, `Saved views`, `Customization controls`, `Actions` and `Summary`. The last 4 are turned on and off with `show Saved views`, `show Customization`, `show Actions` and `Show Summary`.

- `Find controls` holds `DataSearch`, `DataSort` and `DataFilters` by default. Delete the ones not needed.
- `DataFilters` has `Active`: False, True.
- `Summary` holds `DataSummary`, with the text properties `Total`, `Returned` and `Selected`, and a `State` of `Default`, `Filter Applied` or `Selection`.

## Pagination parts

`Pagination - V2` has `has Summary`, `has Step Options` and `Breakpoint`. Inside it:

- `⌽ Summary - Pagination` has the text properties `Range` and `Total`.
- `⌽ Controls - Pagination` has `Pages` (1 to 7) and `Active Page` (first, middle, last).
- The page size is the `Value` text inside the `Select - [Slot]`.

## Empty state parts

`Empty State - V2` has `Aligned` (center, left), `show Icon`, `show Options` and an icon swap. Its nested `.⌽ Options - EmptyState` has `show Button` and `show Anchor`.

## How it maps to code

| Figma layer | Code component, from `grommet` |
| --- | --- |
| `Data` | `<Data>` |
| `Toolbar` | `<Toolbar>`, with `<DataSummary>` below it |
| `DataTable` | `<DataTable>` |
| `Pagination - V2` | `<Pagination>` |

In code `Data` is a plain box with no gap or padding, which is why the wrapper has none. The space around the table is built into the Figma components: the `Toolbar` summary carries 3xsmall (6px) above and below, and `Pagination - V2` carries a top border with 3xsmall (6px) above and below.

## Sources

Not needed to run the skill. For checking the rules against their origin.

| Source | Link |
| --- | --- |
| `Data` source | https://github.com/grommet/grommet/blob/master/src/js/components/Data/Data.js |
| HPE theme, data section | https://github.com/grommet/grommet-theme-hpe/blob/master/src/js/themes/data.js |
| Coded data collection, with no results state | https://github.com/grommet/hpe-design-system/blob/master/shared/aries-core/src/js/examples/data-collections/devices/DevicesTable.tsx |
| Knowledge base pattern | https://github.com/grommet/hpe-design-system/blob/master/knowledge/core/data/patterns/data-table-with-filtering.yaml |
