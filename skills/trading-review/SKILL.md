---
name: trading-review
description: Review how the user's EVE Online trading went over a week, month or other period. Use when they ask how they are doing, for a weekly or monthly report, or why profit went up or down.
---

# Trading review

1. Call `get_trading_overview` for the period. It covers 30 days unless they name one, and 92 days at most.
2. Compare profit, sales and margin with the previous period. If profit moved, say whether sales or margin moved it.
3. To explain a change, call `query_my_data` on `trades`, grouped by `item`, `location` or `day`, for each period.
4. Report in this order: profit and change, what drove it, items losing money, then one or two things worth doing.
5. Keep market profit and contract profit separate, and say so if you add them together.
6. If the period ends today, mention that today is not finished.

Write large amounts the way players do, such as 1.2B or 340M ISK. Quote only numbers the tools returned.
