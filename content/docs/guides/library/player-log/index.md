---
title: Player's Log — Time Capsules and Milestone Cards
description: Sealed notes to your future self, plus nine deterministic milestone cards with PNG export.
---

Player's Log (ADR 0112, 3.0) has two halves: **Time Capsules**, sealed notes and questions that unlock on a date you choose, and **Milestone Cards**, deterministic snapshots of library and play milestones that export as 1200x630 PNGs.

## Time Capsules

**Player's Log** is a section at the bottom of the **Play Insights** panel below the library grid; there is no Tools menu entry for it. Scroll to it there, or use a game's **Seal a memory** action (in the Details pane's **More actions**) to seal a capsule for that game. A capsule has a `kind` of `note` or `question`, a body of up to 4,000 characters, and an unlock date.

- The body stays **redacted server-side** until the unlock date. `GET /api/v2/capsules` returns locked entries without their body.
- Unlocking happens once at **local midnight** on the unlock date. The Rust server's hourly tick calls `unlock_due_capsules`; `opened_at` is durable, so a missed tick does not reopen or lose the capsule.
- `game_id` is display metadata, not a foreign key: deleting a game keeps its capsules.

```bash
# Create
curl -X POST -H "X-OpenBox-Token: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Before the finale","body":"What did you think of the ending?","kind":"question","unlock_at":"2027-01-01"}' \
  http://127.0.0.1:$PORT/api/v2/capsules

# Read (locked bodies are redacted), open, delete
curl -H "X-OpenBox-Token: $TOKEN" http://127.0.0.1:$PORT/api/v2/capsules
curl -X POST -H "X-OpenBox-Token: $TOKEN" -H "Content-Type: application/json" \
  -d '{"id":"CAPSULE_ID"}' http://127.0.0.1:$PORT/api/v2/capsules/open
```

## Milestone Cards

`GET /api/v2/insights/milestones` returns nine deterministic milestone kinds with binary-searched crossing dates:

1. Per-game playtime (`playtime_game`)
2. Playtime total (`playtime_total`)
3. First clear (`first_clear`)
4. Play sessions (`sessions`)
5. RetroAchievements points (`ra_points`)
6. RetroAchievements completion (`ra_complete`)
7. Active-week streak (`streak`)
8. Library age (`library_age`)
9. Collection size (`collection`)

The card renderer is offline and shared with Moments. It draws a **1200x630 PNG** using your active theme's tokens, so the card matches the app. Use **Share PNG** on the milestone card to download it.

## State and storage

`time_capsules` is a top-level `library.json` collection. Capsule bodies are not included in the public library projection while locked. Milestone cards are derived on demand; the stored state is the capsule collection plus `ui_state.milestones_seen`, the ids of milestone cards you have marked seen with **Mark all seen**.

## Related pages

- [Library](/guides/library/)
- [Play Insights](/guides/library/insights/)
- [API 3.0 changes](/reference/api/three-zero/)
