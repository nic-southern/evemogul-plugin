---
name: trading-questions
description: Answer specific questions about the user's own EVE Online trades, orders, contracts, assets, jobs or net worth over time. Use for breakdowns, rankings, comparisons and trends, such as profit by station, best weekday, or margin by item.
---

# Trading questions

1. Pick the dataset. `trades` for buying, selling and profit. `orders` for what is listed. `stock` for unsold purchases. `assets` for hangars. `net_worth` for wealth over time. `industry_jobs` and `contracts` for those, including who issued or accepted a contract. `contract_items` for what was in one.
2. Call `query_my_data` with `groupBy` and `metrics`. Let it do the adding up. Do not fetch single rows and total them yourself.
3. If you are unsure what a field means, call `describe_my_data` for that dataset.
4. Match names with `contains`, since players shorten station and item names. For an exact item, use `bulk_lookup_types` and filter on `type_id`.
5. Dates are EVE time (UTC) and both ends are included. A `trades` query covers at most 366 days, so ask twice for longer spans and combine them.
6. If `moreRowsAvailable` is true, the list is cut short. Say so, or raise `limit`.
7. Never add net worth snapshots together. Group by day or month and use `closing`.
8. Say which period the answer covers. If nothing comes back, check the dates and filters before saying there is no data.
