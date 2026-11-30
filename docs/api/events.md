# Tier 1 — Events

A listen-only bus. EMS fires events as things happen; your plugin subscribes and reacts. You can't fire EMS's events — there's no public `Fire` — and you can only subscribe to names in the [event catalog](../reference/event-catalog.md).

Payloads handed to your handler are read-only snapshots: any table argument is deep-copied first, so holding onto it never reaches EMS's live state. Your handler runs inside `pcall`, so a bug in it disables your subscription's effect, not the addon.

## `API:On(event, handler)`

```lua
local handle = API:On("SEQUENCE_STEP_ADVANCED", function(seqName, step, numSteps)
    print(("%s advanced to step %d/%d"):format(seqName, step, numSteps))
end)
```

Subscribes `handler` to `event`. Returns an opaque handle string you keep for `Off`. On a bad call it returns `false` plus a reason — an unknown event name, or a handler that isn't a function:

```lua
local handle, reason = API:On("NOT_AN_EVENT", fn)
-- handle == false, reason == "On: unknown event 'NOT_AN_EVENT'"
```

Your handler receives the event's payload arguments only — the event name is not passed. Each event's payload is listed in the [catalog](../reference/event-catalog.md). For `SEQUENCE_CREATED` that's `(name, data)`; for `SETTING_CHANGED` it's `(key, value)`; some events carry nothing.

## `API:Off(handle)`

```lua
API:Off(handle)
```

Cancels the subscription that `On` returned. An unknown or already-removed handle is a no-op, so it's safe to call twice.

## `API:ListEvents()`

```lua
for _, name in ipairs(API:ListEvents()) do
    print(name)
end
```

Returns a fresh array of the event names you may subscribe to — the same set documented in the [event catalog](../reference/event-catalog.md). A new copy each call.

## Subscribe at the right time

Subscribe from an init point (see [Getting started](../getting-started.md)), not at file scope. For UI events (`GEMS_*`), subscribe after `GEMS_UI_READY` fires, since the window and its host frames don't exist until the user first opens EMS.

Subscribing from `PLAYER_LOGIN` doesn't cost you the player's sequences. EMS restores them at the first `PLAYER_ENTERING_WORLD`, which comes after `PLAYER_LOGIN`, and fires `SEQUENCE_CREATED` for each one then.

## Core change signals

EMS exposes the signals a plugin most often wants to watch: `SEQUENCE_UPDATED` when a sequence changes, `KEYBIND_CHANGED` when a binding changes, `CONTEXT_CHANGED` when the content context shifts, and `LOADOUT_CHANGED` on a talent-loadout change. All four fire from the engine on a real change; v2 adds them to the public catalog. `SEQUENCE_UPDATED` fires for a save, a version pin set or cleared, a disable, a variable rename that rewrites the sequence, and Auto-refresh macro-reference steps updating one of its steps. Enabling a sequence again fires `SEQUENCE_CREATED` instead. Their payloads are in the [catalog](../reference/event-catalog.md) — note `KEYBIND_CHANGED` can arrive with `nil` arguments on a bulk or clear change, so guard for that in your handler.

## Tempo events

From EMS 2.4.25 (`API_VERSION` 6), under capability `tempo`, three events report the tempo EMS recommends for a sequence: `TEMPO_RECOMMENDATION_UPDATED` when it stores a new recommended click rate, and `TEMPO_MISMATCH_SLOW` and `TEMPO_MISMATCH_FAST` when the player has pressed slower or faster than that rate for a few seconds. Each hands you the sequence's name; read the rest with [`GetTempoInfo(name)`](data.md). The two mismatch events fire only while the player has tempo alerts on.

## The UI nav events

`GEMS_UI_NAV_CHANGED`, `GEMS_EDITOR_TAB_CHANGED`, and `GEMS_SEQUENCE_SELECTED` fire now — they were reserved in v1. `GEMS_EDITOR_TAB_CHANGED` fires when the editor switches sub-tabs and `GEMS_SEQUENCE_SELECTED` when a sequence is selected in the list, both under the stock UI. `GEMS_UI_NAV_CHANGED` fires from `SetActiveView`, so it's a layout provider driving its own nav that emits it — classic has no nav region. Subscribe to these after `GEMS_UI_READY`, since the window has to exist first.
