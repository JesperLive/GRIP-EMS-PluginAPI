# Guide: action-bar plugins

A sequence lives behind a keybind. Some plugins want it on an action button too — assigned to an empty slot, draggable out of the EMS window, with button glow and a cooldown swipe that a plain macro can't draw. v3 adds three pieces that make this work through supported API instead of reaching into EMS internals: per-step spell data to draw chrome from, the sequence's own action-bar macro to put on a button, and a `/gems` subcommand for your plugin's controls.

!!! warning "The macro on a bar shows the step. It doesn't cast"

    Earlier editions of this guide called the macro a way to run a sequence from a bar. It isn't one. A press on it moves the
    sequence to its next step and casts nothing, by mouse and by key alike. We measured that on Retail 12.1.7 and on WoW Forever
    1.60.1 on 25 December 2026. [The honest limit](#the-honest-limit) says why.

This guide ties them together. Feature-detect each with `GetCapabilities` — the ids are `stepdata`, `macro`, and `slash` — and gate on `RequireVersion(3)` before you use any of them.

```lua
if not API:RequireVersion(3) then return end  -- this EMS predates the action-bar surface
```

## Put a sequence on a button

EMS already keeps a real WoW macro for a sequence. On a button it shows the icon of the current step. Make sure it exists, then pick it up — the player drops it on whatever slot they want:

```lua
local index, reason = handle:EnsureSequenceMacro("My Rotation")
if index then
    PickupMacro(index)
else
    print("no macro: " .. tostring(reason))
end
```

`EnsureSequenceMacro` is owner-scoped and reversible. A macro your plugin caused EMS to create is deleted when your plugin is disabled; a macro EMS or the user already had is handed back untouched and never deleted on your behalf. It returns `false` plus a reason in combat, when the macro slot pool is full, or for a sequence EMS doesn't have loaded (the reason string reads `unknown sequence`). If the player deleted the macro by hand, it makes a new one.

To read the slot without creating anything, use [`GetSequenceMacroIndex`](../api/data.md#apigetsequencemacroindexname) — it returns `nil` when there's no macro yet. The slot moves down one when the player deletes an earlier character macro, so read it right before you pick the macro up.

## Draw the chrome

Glow and a cooldown swipe need to know which spell the current step casts. `GetSequenceSteps` gives you the active version's steps as plain public data:

```lua
local steps = API:GetSequenceSteps("My Rotation")
-- steps[i] = { index = i, spellID = ..., spellName = ..., icon = ... }
```

Then follow the live step with the `SEQUENCE_STEP_ADVANCED` event and ask WoW for the cooldown yourself:

```lua
API:On("SEQUENCE_STEP_ADVANCED", function(seqName, step, numSteps)
    if seqName ~= "My Rotation" then return end
    local s = steps[step]
    if s and s.spellID then
        local cd = C_Spell.GetSpellCooldown(s.spellID)
        -- drive your button's swipe and glow from cd and s.icon
    end
end)
```

Spell id, name, and icon are public — never secret-tagged the way a unit's health is — so nothing here risks taint. EMS resolves the ids through the same path the engine compiles from, so they match what the sequence actually fires.

## Add your controls under /gems

Rather than register a whole separate slash command, hang a subcommand off EMS's:

```lua
handle:RegisterSlashCommand("acme", function(args)
    if args == "bind" then
        local index = handle:EnsureSequenceMacro("My Rotation")
        if index then PickupMacro(index) end
    else
        print("usage: /gems acme bind")
    end
end, "Acme action-bar controls")
```

Now `/gems acme bind` runs your handler. It's journaled like everything else on the handle, so the subcommand disappears when your plugin is disabled, and a `helpText` puts a line under `/gems help`.

## The honest limit

EMS's generated macro clicks the sequence's secure button, and that button runs macro text. The game runs no button's macro text from inside a macro that is running. So the click arrives and the sequence moves on, but nothing is cast. This is a rule of the game, and a macro of your own that clicks the button meets it too.

One more thing stays off-limits: setting a keybind from a plugin. Binding is taint-sensitive and is EMS's core promise, so it has no plugin write path. You read a sequence's keybind through `GetSequenceInfo`, you don't write it. The [lock list](../reference/lock-list.md) has the full boundary.

So: read the steps, draw your chrome, put the macro on a bar to show where the sequence stands, and drive your plugin from a `/gems` subcommand. The casting stays with the key that the player sets in EMS.
