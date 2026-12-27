---
title: Backlog Itinerary
description: An advisory multi-week play schedule with quick-wins, comeback, and raided strategies.
---

Backlog Itinerary (ADR 0113, 3.0) turns an unfinished library into a capacity-bounded play schedule. It is advisory: it does not change progress or launch games for you.

## Build a plan

Open **Tools > Backlog Itinerary**, or call `POST /api/v2/itinerary/plan`. Inputs:

- **Horizon in days (7–365)** (`horizon_days`).
- **Play pace in minutes per day (5–960)** (`minutes_per_day`).
- **Ordering strategy** (`strategy`): `quick-wins` (Quick Wins, shortest estimates first), `comeback` (Comeback, most hours already invested), or `raided` (RA Mastery Focus, highest RetroAchievements %).
- **Limit to platforms** (`platforms`, optional): leave every platform unchecked for all platforms.
- **Fetch missing time-to-beat estimates from IGDB (when configured)** (`fetch_igdb`, optional, off unless you tick it): only then does building a plan make IGDB requests, and only when IGDB is configured.

The plan comes back nested under `plan`: `plan.entries` (scheduled games with an estimate), `plan.later` (game ids that did not fit), `plan.later_hours`, and `plan.capacity_hours`. When `fetch_igdb` is on, IGDB is configured, and some eligible games are missing estimates, the route instead queues a job and returns `202` with `{"state": "queued", "job_id": ...}`; the fetch runs sequentially, one game at a time, and the plan is stored when the job finishes.

## How estimates are made

1. **IGDB** time-to-beat, when the game has a stored or cached IGDB estimate. Missing estimates are fetched only when you opt in with **Fetch missing time-to-beat estimates from IGDB (when configured)**; that fetch is sequential and caches results under `cache/igdb/`.
2. **Own history** median completion time, when you have at least 3 completed samples for comparable games.
3. **Labeled default** of 8.0 hours when neither is available.
4. **RetroAchievements progress** refines the remaining estimate when a matching cache exists.

The plan shows which source produced each estimate.

## Live status

Each entry is `done`, `on_track`, `behind`, or `stale` (shown as Done, On track, Behind, and Removed/hidden). The status is derived from elapsed days, your playtime since the plan started, and the estimate. A completed entry is pinned; **Re-plan** rebuilds around it.

```bash
curl -H "X-OpenBox-Token: $TOKEN" http://127.0.0.1:$PORT/api/v2/itinerary
curl -X POST -H "X-OpenBox-Token: $TOKEN" -H "Content-Type: application/json" \
  -d '{"horizon_days":42,"minutes_per_day":90,"strategy":"quick-wins"}' \
  http://127.0.0.1:$PORT/api/v2/itinerary/plan
```

**Abandon plan** clears the active plan. The plan is stored in `state["itinerary"]`; deleting it loses only the schedule, not progress.

## Related pages

- [Library](/guides/library/)
- [Backlog](/guides/library/backlog/)
- [API 3.0 changes](/reference/api/three-zero/)
