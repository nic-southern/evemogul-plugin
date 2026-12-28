---
name: order-check
description: Find the user's EVE Online market orders that have been undercut or outbid and suggest new prices. Also checks order slots, broker fees and sales tax. Use when they ask which orders to update, whether they are undercut, what to reprice, or how many more orders they can place.
---

# Order check

1. Call `check_order_prices`. Pass `side` or `locationId` if they name one. Use `search_locations` to turn a station name into an ID.
2. List the orders that need a change, most valuable first, with their price, the best price and `priceToBeat`.
3. Compare `priceToBeat` with `averageCost` on sell orders. Warn when the new price would be at or below cost. Cost does not include sales tax or broker fees, so a thin gap can still be a loss.
4. Say how old the market prices are, from `marketPricesFrom`. Someone may have changed an order since.
5. `covered-by-yours` means their own order is already the best, so it needs nothing.
6. For free order slots, fees or which character should trade, use `get_trade_skills`. Slots left is `maxOrders` minus `openOrders`.

You can't change orders in the game. The user has to do that in EVE.
