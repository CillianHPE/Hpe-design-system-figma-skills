# Data states

How to show search, no results, filters applied and sorting on a `Data` composition. Read with `rules.md`.

In every state, the rows, the toolbar summary and the pagination agree.

## Counts

Pagination counts the filtered results, not the whole collection, as it does in code. For 74 items where 7 match:

| Part | Shows |
| --- | --- |
| Toolbar summary | "7 results of 74 items" |
| Pagination summary | "Showing 1-7 of 7 items" |
| Page buttons | The pages needed for 7 results, so 1 |
| Rows | The 7 matches |

With no search or filter, the toolbar summary is "74 items" and the pagination is "Showing 1-20 of 74 items".

## Search

1. On the toolbar's `Search - [Slot]`, set `Value=true` and put the search term in its `Value` text.
2. Set `DataSummary` to `State=Filter Applied`, with `Returned` as the number of matches and `Total` as the full count.
3. Keep only the matching rows, and set the pagination as the Counts table shows.

## Filters applied

1. On the toolbar's `DataFilters`, set `Active=True`. This shows the badge and the "Clear filters" button. Set the badge `Value` to the number of filters applied.
2. Set `DataSummary`, the rows and the pagination as for Search.

## No results

When a search or filter matches nothing, the empty state replaces the table and the pagination. The toolbar stays.

1. Set the search or filter on the toolbar as above, with `Returned` as 0.
2. Remove the `DataTable` grid and the pagination.
3. In their place, add 1 frame named `No results` that fills the width of `Data`. Give it vertical auto layout, centered content, `spacing/xlarge` (48px) padding top and bottom, and `spacing/none` (0px) left and right.
4. In it, place `Empty State - V2` with `Aligned=center` and the icon swapped to `search`.
5. Set the heading to "No <items> found", for example "No devices found".
6. Set the description to "No <items> match your search or filters. Try different criteria or clear them to see all <items>."
7. Turn on `show Options`, with 1 button and no anchor. Set the button to `Kind=default` with the label "Clear search and filters".

This applies only when the collection has items but none match. A collection that is empty before any search is a different empty state.

## Sorting

1. Turn on `is Sortable` on the header of the sorted column only.
2. On that header, set the nested `⌽ Sorting - Tables` to `Kind=ascending` or `Kind=decending`.
3. Put the rows in that order.

## After changing rows

Recheck that the grid's row count matches the rows shown, and that only the last body row has its bottom border off.
