# Data rules

`Data` wraps a toolbar, a data table and pagination, as `<Data>` does in code. To build one, follow every rule. To audit one, check every rule against the nodes and report the ones that fail. Keys and parts are in `reference.md`.

## Wrapper

1. The frame is named exactly `Data`, with vertical auto layout. The name matches the code component `<Data>`.
2. `spacing/none` (0px) is bound to all 4 paddings and the gap, and `radius/none` (0px) to all 4 corners.
3. It has no fill, stroke or effect, and "Clip content" is off, so parts such as the filter badge are not cut off.
4. Its direct children are, in order, the toolbar, the table and the pagination. Only the parts the design needs are present, and nothing else: no spacers, dividers or extra frames. The space between the parts is built into the components.

## Parts

5. **Toolbar:** a connected instance of `Toolbar`, filling the width of `Data`.
6. **Table:** the grid from `../data-table/rules.md`. Those rules apply to it too.
7. **Pagination:** a connected instance of `Pagination - V2`, the same width as the table.
8. Neither instance has spacing or token overrides, and both keep their library layer names.

## Toolbar controls

9. Only the controls the design needs are shown, 5 at most. The default is search and filter only. No library default controls are left over.
10. There is no sort control when the table's columns are sortable.
11. Column settings appear only when asked for and the table has more than 4 columns. A view toggle or saved views appear only when the data has 2 or more views. Actions appear only when asked for, at the trailing end.
12. When search or filter is shown, the summary is shown, with its count set to the number of records.

## Pagination

13. `has Summary` and `has Step Options` are on. The page size is 20 by default, with 10 and 20 as the options.
14. The summary and page buttons fit the record count and page size, never the component's default. For example, 74 records at 20 per page is 4 pages, with "Showing 1-20 of 74 items".

## Check

15. In a screenshot, the 3 parts line up on the left edge, and nothing overlaps or is clipped.
