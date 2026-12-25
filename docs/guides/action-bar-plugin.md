# Guide: action-bar plugins

A sequence lives behind a keybind. Some plugins want it on an action button too — assigned to an empty slot, draggable out of the EMS window, with button glow and a cooldown swipe that a plain macro can't draw. v3 adds three pieces that make this work through supported API instead of reaching into EMS internals: per-step spell data to draw chrome from, the sequence's own action-bar macro to put on a button, and a `/gems` subcommand for your plugin's controls.

!!! note "From EMS 2.4.30 the macro on a bar casts"

    A press or a click on it casts the current step and moves the sequence on. Up to EMS 2.4.29 it only moved the step. Some
    commands still need the player's key, and [the honest limit](#the-honest-limit) names them.

This guide ties them together. Feature-detect each with `GetCapabilities` — the ids are `stepdata`, `macro`, and `slash` — and gate on `RequireVersion(3)` before you use any of them.

```lua
if not API:RequireVersion(3) then return end  -- this EMS predates the action-bar surface
```

## Put a sequence on a button

EMS already keeps a real WoW macro for a sequence. On a button it shows the icon of the current step, and a press casts that step. Make sure it exists, then pick it up. The player drops it on whatever slot they want:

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

The player's key runs the whole text of a step. A macro on a bar can't, because the game runs no button's macro text from inside a macro that is running. So the macro takes another road: EMS reads the step's `/cast`, `/spell` and `/use` lines, chooses the spell or item and the target by their conditions at the press, and has its secure buttons cast them. One press takes up to five lines of a step. The Key Press and Key Release lines stand in the macro itself, as far as its 255 characters go. What they cast or target goes in only where the key runs it with every step. Beside a step that is too long for them it stays with the key.

These stay with the key: `/castsequence`, `/castrandom`, `/startattack`, `/petattack`, `/targetenemy` and the other targeting commands, `/run`, and a cast at the cursor. If every step has the same one of them in the same place, that line stands in the macro and runs from the bar as well. While the macro is on a bar, EMS marks each step on the Steps tab that has a line for the key only, and its tooltip lists those lines.

Let `EnsureSequenceMacro` give you the macro, and don't copy its text into a macro or a button of your own. EMS rewrites that text when the sequence changes, and a new version of EMS may write it another way.

One more thing stays off-limits: setting a keybind from a plugin. Binding is taint-sensitive and is EMS's core promise, so it has no plugin write path. You read a sequence's keybind through `GetSequenceInfo`, you don't write it. The [lock list](../reference/lock-list.md) has the full boundary.

So: read the steps, draw your chrome, put the macro on a bar, and drive your plugin from a `/gems` subcommand. For a sequence that needs every line of its steps, tell the player to set its key in EMS.
