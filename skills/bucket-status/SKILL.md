---
name: bucket-status
description: Review an EVE Mogul watch list (bucket) and how its value changed. Use when the user asks about a saved item group over 30, 90, or 365 days.
---

# Watch list status

1. Call `list_buckets` to get IDs and names.
2. Call `get_bucket` with the matching ID. Default range is 90 days unless they ask for 30 or 365.
3. Quote start value, end value, and change. Do not invent prices.
4. Do not create or edit watch lists from this skill.
