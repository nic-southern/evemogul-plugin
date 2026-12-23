---
name: portfolio-status
description: Summarize the user's EVE Online wealth and what is in progress across characters. Use when they ask about net worth, NAV, wallets, characters, or jobs in progress.
---

# Portfolio status

1. Use `get_nav_snapshot` for the latest net worth and what it is made of.
2. For a trend, use `query_my_data` on `net_worth`, grouped by `day` or `month`, with `closing`.
3. Use `get_characters` for each character's wallet.
4. Use `get_industry_jobs` for builds in progress and jobs ready to deliver.
5. For open listings, use `query_my_data` on `orders`, grouped by `side` or `location`.
6. If they ask about a saved item group or watch list, use `list_buckets` then `get_bucket`.
7. For trading results, use the trading-review skill.
