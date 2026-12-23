---
name: market-check
description: Check EVE Online market prices and orders through EVE Mogul. Use when the user asks about Jita or hub prices, spreads, trends, or orders for an item.
---

# Market check

When the user asks about prices or orders:

1. Resolve item names with `bulk_lookup_types` before calling market tools.
2. Use `search_locations` if they name a station or system.
3. Prefer `get_item_market_summary` for a Jita or regional snapshot (best bid/ask, spread, 30-day average).
4. Use `get_price_history` when they ask about trend, whether a price is up or down, or recent volume.
5. Use `get_market_orders_by_type` only when they want a fuller regional book.
6. Use `get_market_orders` when they want one structure only.
7. Prefer best bid/ask and spread in the reply. Do not invent prices.
