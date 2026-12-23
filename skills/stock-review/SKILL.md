---
name: stock-review
description: Find EVE Online stock that is not selling or is tying up ISK. Use when the user asks about old or dead stock, what to clear out, how long stock will last, or what to restock.
---

# Stock review

1. Call `query_my_data` on `stock`, grouped by `item` and `type_id`, with `units`, `total_cost`, `jita_sell_value` and `oldest_days`. Sort by `total_cost`.
2. Call `query_my_data` on `trades` for the last 30 days, grouped by `item` and `type_id`, with `units_sold`. Filter `type_id` with `in` to the items from step 1.
3. Days of stock left is `units` divided by units sold per day. An item with no sales in the period is not moving.
4. Call it slow only when it is both old and has many days left. New purchases have not had time to sell.
5. For restocking, look for items with good margin and few days left.

`stock` is what Mogul tracks at the price paid, not everything in a hangar. Use the `assets` dataset for that.
