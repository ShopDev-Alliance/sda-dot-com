# Globe activity arcs: count every event, show them on the facing side

Status: ready to build. Written 2026-11-27.

This replaces the client behaviour described in section 5 of [`sda-globe.md`](./sda-globe.md) ("The Client (Shopify)"). That section still describes the old KV worker and the rolling-count comparison; leave it as history.

## Why

A Slack test message on 2026-11-27 reached the worker but no arc was seen on the homepage globe. Two causes sit in the theme:

1. **The page compares a rolling 10-minute count.** When an old event expires in the same poll a new one arrives, the number does not change and no arc fires.
2. **An arc can be where nobody can see it.** `triggerGlobeArc()` picks two random member dots anywhere on the globe. About half of them are on the far side at any moment, and two nearby cities give an arc too short to notice.

The worker side is already changed (in the `sda-slack-visualizer` repo). `/activity-check` now returns:

```json
{ "seq": 1234, "recent_count": 3, "window_minutes": 10 }
```

`seq` goes up by exactly one for each Slack message or reaction and never resets.

## Scope

One file: `sections/alliance-globe.liquid`, and only the inline `<script>` in it.

- No schema change, no new settings, no new user-facing text.
- No change to `templates/index.json` or any other editor-owned JSON.
- No change to `assets/globe-gl.js`.
- The file keeps its current pattern: inline script at the bottom, Liquid comments inside it.

## What to build

### 1. Compare `seq` in `startActivityPolling()`

- Read `data.seq`. If it is not a number (the old worker response), fall back to `data.recent_count`, so the theme works whichever side deploys first.
- First poll: store the value as the baseline and fire nothing.
- Value higher than the baseline: fire `value - baseline` arcs, capped at 10 as today, then store the new value.
- Value lower than the baseline: store it as the new baseline and fire nothing. With `seq` this should not happen; with the `recent_count` fallback it is the window expiring.
- If `document.hidden` is true when a poll returns, store the new value and fire nothing. Otherwise a background tab queues a burst of arcs that all play at once when the visitor comes back.

### 2. Fire the first arc straight away

Today every arc waits a random 0–4 seconds. Change it so the first arc of a batch fires immediately and only the rest are spread over the 0–4 second range. A single message then shows within one poll.

### 3. Pick dots on the facing side in `triggerGlobeArc()`

`globeInstance.pointOfView()` returns the `{ lat, lng, altitude }` the camera is looking at, and stays correct while the globe auto-rotates.

- Add one small helper that returns the angle between two `{ lat, lng }` points, in radians. Clamp the cosine to the range -1 to 1 before `Math.acos`; without that, two points at the same place can give `NaN`, which makes the arc vanish instantly. Use the helper for the existing distance calculation too, so the formula exists once.
- **Facing:** a location within 60 degrees of the point of view.
- **Start dot:** random among the facing locations.
- **End dot:** random among facing locations that are at least 10 degrees from the start, so the arc is long enough to see.
- **Fallbacks, in order:** if no facing end dot qualifies, use any location at least 10 degrees from the start; if there are fewer than two facing locations, fall back to today's fully random pick. Never fail to fire because of the filter.

The Pulse button calls the same function, so it gets the same behaviour with no extra work.

### 4. Reduced motion

If `window.matchMedia('(prefers-reduced-motion: reduce)').matches`, do not start activity polling and make `triggerGlobeArc()` return early. This covers the code this task changes.

## Known debt in this file: flag it, do not fix it

Per `AGENTS.md`, do not copy these patterns and do not expand the task to clean them up. List them in the report.

- `var` inside the `htmlElement` callback.
- `!important` in the `<style>` block and in the inline `cssText` strings.
- Raw hex and `rgba()` colours instead of tokens.
- The globe auto-rotates and the member dots pulse even when reduced motion is set.
- The Pulse and Reset buttons have hard-coded English text and are under 44px tall.

## New code rules

- `const` and `let` only.
- No new CSS. If any turns out to be needed, stop and say why first.
- Keep `window.triggerGlobeArc` exposed; it is used for manual testing.

## How to tell it works

These need a browser and a preview theme, which Taylor runs.

| Do this | Expect |
|---|---|
| Load the homepage, wait 10 seconds, send one Slack message | One arc within about 10 seconds, on the side of the globe facing you |
| Add a reaction in Slack | One arc, same timing |
| Send 3 messages quickly | 3 arcs: one at once, the others over the next few seconds |
| Click Pulse | 5–10 arcs, all starting from dots you can see |
| Run `triggerGlobeArc()` in the console 20 times | Every arc starts on the facing side; none flash and vanish |
| Switch to another tab, send 5 messages, switch back | No burst of 5 arcs on return |
| Turn on "reduce motion" in the OS and reload | No arcs, and no requests to `/activity-check` in the network tab |
| Watch the console throughout | No errors |

## Not in this task

- Making a single arc bigger or brighter (thicker stroke, a ping at each end). Worth deciding after seeing this change live.
- Any worker change.
