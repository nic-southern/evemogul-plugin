---
name: industry-projects
description: Plan and track EVE Online industry projects in EVE Mogul's planner. Use when the user wants to plan a build, see job status or what to start next, match running jobs with a project, record stock, or get a project's buy list.
---

# Industry projects

These tools need a Mogul plan with industry access. Creating and changing need write access.

## Plan something new

1. Resolve unclear item names with `search_industry_products`.
2. Call `preview_industry_project` first. Quote its cost, profit, time and warnings. A `blocker` warning means the job can't be installed at that structure.
3. If they want it saved, call `create_industry_project`. Quantities are units to end up with, not runs.
4. Use `list_industry_facilities` for facility IDs. Without one, costs assume an NPC station in Jita.

## Check progress

1. Find the project with `list_industry_projects`.
2. Call `match_industry_jobs` so the project follows what is running in the game. Jobs with the same blueprint and runs are matched on their own.
3. For each job under `unmatched`: if it could only be one queued job, link it with `links`. If several fit, ask which one, unless they are identical.
4. Call `get_industry_project`. `collect` jobs are finished and waiting in the game, `ready` jobs can start now, and `waiting` jobs need parts first. Lead with what to collect and what to start.
5. EVE Mogul can't start or deliver jobs in the game. Only mark jobs by hand with `update_industry_jobs` when the user says so.

To keep projects current without asking, the user can schedule a task that runs these steps for every project that isn't archived. In a scheduled run nobody can answer, so leave unclear matches unlinked and list them.

## Materials

1. `update_industry_stock` with `countHangar` replaces the count with what is in their hangars. Ask which system if they have several.
2. `get_industry_shopping_list` shows what is left to buy. `save_industry_shopping_list` copies it to a shopping list.
3. For build or buy questions, read the project with `include: ["build_or_buy"]`, then change it with `update_industry_project`.
