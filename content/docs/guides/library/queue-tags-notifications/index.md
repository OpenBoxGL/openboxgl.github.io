---
title: Queue, tags, and notifications
description: Manage the persistent play queue, normalized tags, notifications, and webhooks.
---

OpenBox's Queue, Tags, Notifications, and Webhooks dialogs open from the top bar — **Play queue** in the Actions zone, and **Tags**, **Notifications**, and **Webhooks** in the Tools menu. All of them are persistent local state stored in the library file (schema version 7).

<Callout type="note" title="Why these caps matter for automation">

The queue is capped at **500 entries** (`CAP` in `crates/openbox-runtime/src/play_queue.rs`), notifications at **200**, and webhook configs at **32** (`MAX_WEBHOOKS` in `crates/openbox-runtime/src/webhooks.rs`). A full webhook queue drops the event with a failure notification rather than blocking your library, this prevents a misconfigured webhook from grinding the server to a halt. See [How OpenBoxGL works](/reference/how-it-works/#the-webhook-dispatcher) for the delivery pipeline.

</Callout>

## Play queue

Open **Queue** to see the queue, **Play next**, **Add selected game**, and a Remove button per entry. The queue is capped at **500 entries**, each note is limited to **200 characters**, and entries are stored by stable game ID so they survive reordering and library edits.

- **Enqueue** adds games at the end (or at a requested position) with an optional note.
- **Advance** (Play next) walks forward, skipping entries whose game is missing or whose path no longer exists; those entries are marked `skip` and left in place. It returns the next playable entry or `null` when the queue is exhausted.
- **Reorder** takes `ordered_game_ids`, the full ordered list of the current queue's game ids, and rejects partial lists or lists that do not match the current entries.
- **Remove** deletes the given entries. Missing games resolve to a "Missing" label with the entry retained so you can remove it.

## Tags

Tags are canonicalized: trimmed, whitespace-collapsed, case-insensitively deduplicated (first spelling wins), up to **50 tags per game** and **64 characters per tag**. Over-long tags raise an error rather than being silently truncated.

- **Replace** sets the full tag list.
- **Add** appends only labels not already present (case-insensitive).
- **Remove** deletes exact case-insensitive matches, preserving order.
- Replace and adjust cannot be combined in one request; adding and removing the same label in one request is rejected.

The Tags dialog lists tag counts (visible, non-hidden games only, sorted by count then name). Clicking a tag filters the library with a `tag:<name>` search. **Save tags on selected game** writes comma-separated tags to the currently selected game.

## Notifications

The Notification Center stores up to **200 entries**, newest first. Titles are capped at 200 characters, bodies at 2000. The unread count is fetched at boot, so the Tools menu badge is right without opening the center. Notifications are deduplicated within 10 minutes when the kind and title match, or immediately when an explicit `dedupe_key` matches (webhook delivery failures reuse a per-event key). **Mark all read** and **Clear** act on the whole list or selected IDs. Webhook delivery failures surface here as error-level notifications so you can notice them without polling.

Since 1.17.0, notices raised by the server — cloud sync results, launch-check changes, rejected emulator-definition packs, and webhook failures — also carry `title_key`, `body_key`, and their parameters. The Notification Center resolves those keys in the active locale (English, Spanish, German, French, or Portuguese); notifications stored by older versions keep their English title and body and still render normally.

## Webhooks

Webhooks deliver signed, best-effort JSON events to your own endpoints. The API holds up to **32 webhooks**, each with a URL, an optional secret (no minimum length; leave it empty for unsigned deliveries), and a comma-separated event list. The **Webhook Settings** dialog edits only the first webhook in the list; use the API to manage the rest. Available events:

- `session.started` and `session.stopped` (with `launch_id`, `game_id`, `name`, seconds, exit code, timestamps)
- `queue.advanced` (from/to game and entry IDs)
- `library.imported` (source, found, added)
- `library.changed` (action, game IDs, count)
- `metadata.synced` (status)
- `backup.created` (archive name, items)
- `update.installed` (version)
- `plugin.changed` (action, plugin)

Delivery is asynchronous: a bounded queue of 128 pending items feeds a single dispatcher that spawns one delivery task per item. Each delivery is a POST with `Content-Type: application/json`, `X-OpenBox-Event-Id`, `X-OpenBox-Event`, `X-OpenBox-Timestamp`, and `X-OpenBox-Signature: sha256=<hex>` (HMAC-SHA256 over `timestamp + "." + body`). Retries happen for HTTP 408, 425, 429, and 5xx, with delays of 1, 2, 4, 8 seconds (Retry-After honored and clamped to 30 seconds), default 3 attempts (max 5), default 5-second timeout (max 15). Redirects are treated as terminal failures.

Safety rules:

- HTTPS is required. HTTP targets only work when `OPENBOX_ALLOW_HTTP_WEBHOOKS=1`, meant for trusted local testing.
- URLs may not embed credentials, contain fragments, or exceed 2048 characters. Non-loopback targets must resolve to public addresses only, so private LAN addresses are rejected. Loopback URLs are allowed, except one whose port matches the running OpenBox server.
- Secrets never leave the server in GET responses; the API returns a `secret_set` flag instead. Logs redact token, password, secret, API key, and authorization values.

**Test webhook** performs one synchronous `test.ping` delivery and reports `ok` with the status or an error, without exposing the response body. **Save webhook** saves the dialog's webhook (the first in the list) back through the API. Delivery failures are recorded per webhook (`last_status`, `last_error`, `last_sent_at`, `last_delivery_at`) and surfaced as notifications.

See [Webhooks](/integrations/webhooks/) and [API automation](/reference/api/) for request shapes.
