# Tier 2 — Data

Read-only accessors over EMS state. Each returns a copy or a scalar, so nothing you receive aliases live engine data. There are no setters here — you read state, you don't write it.

## `API:GetSequenceList()`

```lua
for _, s in ipairs(API:GetSequenceList()) do
    print(s.name, s.currentStep .. "/" .. s.stepCount, s.stepFunction)
end
```

Returns an array of summaries for the active sequences, sorted by name. Each entry:

| Field | Type | Meaning |
|---|---|---|
| `name` | string | sequence name |
| `stepCount` | number | how many steps the button actually cycles through -- the *execution* count. Equals `#GetSequenceSteps(name)` outside hold mode, and is the correct denominator for `currentStep`. |
| `currentStep` | number | step the sequence is currently on (1 when idle) |
| `stepFunction` | string | active version's step-function id (e.g. `"Sequential"`) |

!!! note "Two step counts, two meanings"
    `stepCount` here is the **execution** count: the length of the expanded array the
    secure button cycles through. `GetSequenceInfo`'s `activeStepCount` is the
    **compiled** count: the length of the flat step array the active version compiles
    to *before* the step function expands it. They are equal for `Sequential` and
    `Random`, and they differ for `Priority`, `ReversePriority`, and any registered
    step-function expander -- a 4-step Priority sequence has a compiled count of 4 and
    an execution count of 10, because Priority pre-expands `[A,B,C,D]` into
    `[A, A,B, A,B,C, A,B,C,D]`. Pair `currentStep` with `stepCount`; never with
    `activeStepCount`.

    Neither field is the *authored* count. A sequence is authored as an action tree,
    and compiling it inserts interleave copies, unrolls loops, and applies the
    version's repeat count -- so `activeStepCount` can exceed the number of steps the
    user actually wrote. The authored **base order** is available via
    `API:GetAuthoredSteps(name)`, and the authored **tree** itself, with intervals, Loop
    repeat counts and IF branches, via `API:GetAuthoredActions(name)` from EMS 2.4.29.

This is the lightweight listing view. For richer per-sequence metadata, call `GetSequenceInfo`.

## `API:GetSequenceInfo(name)`

```lua
local info = API:GetSequenceInfo("My Rotation")
if info then
    print(info.versionCount, "version(s), active is", info.activeVersionIndex)
end
```

Returns a metadata snapshot for one sequence, or `nil` when no sequence by that name is active. Every field is a scalar or a fresh copy, so nothing you get back aliases stored data:

| Field | Type | Meaning |
|---|---|---|
| `name` | string | sequence name |
| `stepFunction` | string \| nil | active version's step-function id |
| `versionCount` | number | how many versions the sequence has |
| `defaultVersion` | number \| nil | the default version index |
| `activeVersionIndex` | number \| nil | version resolved under the current context |
| `activeStepCount` | number | how many steps the active version *compiles to*, before the step function expands them. For an expanding step function this is smaller than `GetSequenceList`'s `stepCount` -- see the note above. Not the same as the number of steps the user authored: compiling inserts interleave copies, unrolls loops, and applies the version's repeat count. |
| `contextVersionCount` | number | versions tracked for context resolution |
| `classID` | number \| nil | class the sequence is tagged to, if any |
| `specID` | number \| nil | spec the sequence is tagged to, if any |
| `author` | string \| nil | the sequence's author, if set |
| `description` | string \| nil | the sequence's description, if set |
| `help` | string \| nil | the sequence's help text, if set |
| `helplink` | string \| nil | the sequence's help link, if set |
| `changelog` | string \| nil | the sequence's change notes, if set |
| `talentString` | string \| nil | the sequence's talent import code, if set |
| `url` | string \| nil | the sequence's source URL, if set |
| `privacyMode` | string \| nil | the privacy mode stamped on the sequence |
| `version` | string \| number \| nil | the sequence's stored version, normally the string `"1"` |
| `createdAt` | number \| nil | creation timestamp |
| `updatedAt` | number \| nil | last-modified timestamp |
| `disabled` | boolean | whether the sequence is disabled |
| `keybind` | string \| nil | the first key bound to the sequence, the first entry of `keybinds`, or `nil` if unbound |
| `keybinds` | table | fresh array of every key bound to the sequence: the active loadout's keys, then the spec's, each group sorted. Empty if unbound. From EMS 2.4.22 (`API_VERSION` 5) |
| `formKeybinds` | table | fresh array with a row for each key that plays the sequence in one form only: `{ key, form, formName }`. `form` is the spell ID of the form, or `"stealth"`, and `formName` its name in the language of the client. Empty when there is none. From EMS 2.5.0 (`API_VERSION` 8) |
| `variableDeps` | table | fresh sorted array of variable names the sequence depends on |

From EMS v2.4.21 on, the sequence's own fields in this table, `defaultVersion`, `classID`, `specID`, `author`, `description`, `help`, `helplink`, `changelog`, `talentString`, `url`, `privacyMode`, `version`, `createdAt` and `updatedAt`, hold the types it documents, because EMS checks them when a sequence is imported, registered, edited in the Source tab or loaded.

There's no separate "active version" accessor — `activeVersionIndex` already carries the index the current context resolves to. The richer fields (`author`, `description`, `keybind`, `variableDeps`, and the timestamps) are what a metadata or about panel reads; v1 returned only the first seven.

## `API:GetSequenceSteps(name)`

```lua
local steps = API:GetSequenceSteps("My Rotation")
if steps then
    for _, s in ipairs(steps) do
        print(s.index, s.spellID, s.spellName, s.icon)
    end
end
```

Returns an array of the active version's steps, or `nil` when no sequence by that name is active. Each entry is a fresh table of public scalars — a spell's id, name, and icon are public data, never secret the way a unit's health is, so nothing here aliases engine state or carries a taint risk:

| Field | Type | Meaning |
|---|---|---|
| `index` | number | the step's position, 1-based |
| `spellID` | number \| nil | the step's resolved spell id, or `nil` for a step that isn't a single spell |
| `spellName` | string \| nil | the spell name, when one resolves |
| `icon` | number \| nil | the spell's icon texture id, for a button face |
| `text` | string | the step's macro text, `""` when it is empty. A step such as `/use 13` has no spell, so only this field tells you what it does. From EMS 2.4.29 (`API_VERSION` 7) |

This is the per-step view an action-bar plugin draws chrome from. Pair it with the `SEQUENCE_STEP_ADVANCED` event, which hands your handler `(seqName, step, numSteps)`, to know which entry is live, then call `C_Spell.GetSpellCooldown` yourself for the swipe and glow. EMS resolves the ids through the same path the engine compiles from, so they match what the sequence actually casts. From EMS 2.4.25 (`API_VERSION` 6), while hold mode is active for the sequence this returns the steps unexpanded, the array the hold button cycles, so the `step` that event hands you still indexes it. The [action-bar plugin guide](../guides/action-bar-plugin.md) walks through the whole flow.

## `API:GetAuthoredSteps(name)`

```lua
-- On EMS 2.4.0 and later, RequireVersion(4) gates this cleanly. Keep the
-- presence check if you also support 2.3.7, where this method shipped
-- while API_VERSION stayed at 3.
if API.GetAuthoredSteps then
    local steps = API:GetAuthoredSteps("My Rotation")
    if steps then
        for _, s in ipairs(steps) do
            print(s.index, s.spellID, s.spellName, s.icon)
        end
    end
end
```

!!! warning "Added in EMS 2.3.7 -- gate on `RequireVersion(4)`, or presence-check to reach 2.3.7"

    From EMS 2.4.0 this method is covered properly: `API_VERSION` is `4` and it has its
    own `authoredsteps` capability id, so `RequireVersion(4)` is a clean gate.

    EMS 2.3.7 itself is the hole, and it is in the wild. There `API_VERSION` is still `3`
    -- the accessor was additive, and the contract at the time bumped only on a breaking
    change -- and the `stepdata` capability predates the method. So neither
    `RequireVersion(3)` nor the capability list can tell you whether a 2.3.x build has
    `GetAuthoredSteps`: both answer yes on EMS 2.3.6, where it is `nil`. If you support
    2.3.7, test for the method itself: `if API.GetAuthoredSteps then ... end`. Reading a
    key the API does not have returns `nil` rather than raising, so the check is safe on
    any build, including builds newer than 2.4.0.

Returns the active version's steps in **authored base order** — the order the user actually wrote, before the step function expands the sequence and before interleave copies are inserted — or `nil` when no sequence by that name is active. Each entry is the same fresh table of public scalars `GetSequenceSteps` returns, so nothing here aliases engine state or carries a taint risk:

| Field | Type | Meaning |
|---|---|---|
| `index` | number | the step's position in authored order, 1-based |
| `spellID` | number \| nil | the step's resolved spell id, or `nil` for a step that isn't a single spell |
| `spellName` | string \| nil | the spell name, when one resolves |
| `icon` | number \| nil | the spell's icon texture id, for a button face |
| `text` | string | the step's macro text, `""` when it is empty. A step such as `/use 13` has no spell, so only this field tells you what it does. From EMS 2.4.29 (`API_VERSION` 7) |

This is the **authored** domain, and it is deliberately kept distinct from the **execution** domain `GetSequenceSteps` returns. Its indices do **not** line up with `currentStep` or the step index `SEQUENCE_STEP_ADVANCED` hands your handler — those live in the execution domain, where the step function has already expanded the array. Use `GetSequenceSteps` when you need to track the live step; use this when you want the base order the user built.

Two limits keep this a flat *base order* rather than the action tree: a Loop is unrolled — a Loop with repeat 3 contributes its children three times — and an IF branch is flattened. The version's own repeat count is **not** applied, and interleave copies are suppressed, so a plugin reading per-spell frequency sees each authored spell once instead of the interleave-inflated count `GetSequenceInfo`'s `activeStepCount` carries.

## `API:GetAuthoredActions(name)`

```lua
local function walk(nodes, depth)
    for _, node in ipairs(nodes) do
        print(("  "):rep(depth) .. node.type, node.macro or node.condition or node.sequence or "")
        walk(node.children or {}, depth + 1)
        walk(node.whenTrue or {}, depth + 1)
        walk(node.whenFalse or {}, depth + 1)
    end
end

local tree = API:GetAuthoredActions("My Rotation")
if tree then
    walk(tree.actions, 0)
end
```

Returns the active version as its author built it: a tree that keeps every Loop, If, pause, embed, interleave and disabled step. `nil` when no sequence by that name is active. New in EMS 2.4.29: `API_VERSION` 7, capability `authoredactions`.

| Field | Type | Meaning |
|---|---|---|
| `shapeVersion` | number | the shape this page describes, `1`. It goes up only when a field you already know changes its meaning. EMS can add fields without that, so ignore the ones you don't know |
| `versionIndex` | number | the version's place in the sequence |
| `stepFunction` | string \| nil | the version's step function |
| `repeatCount` | number | how often the version runs its steps before it starts over, `1` when nothing is set |
| `actions` | array | the nodes of the top level, in order |

Every node has these fields:

| Field | Type | Meaning |
|---|---|---|
| `type` | string | `"action"`, `"loop"`, `"if"`, `"embed"` or `"pause"` |
| `name` | string \| nil | the name the author gave the block |
| `label` | string \| nil | the step's label |
| `disabled` | boolean | `true` when the step is switched off, so the button skips it |

The rest depends on the type:

| `type` | Field | Type | Meaning |
|---|---|---|---|
| `action` | `macro` | string | the step's macro text, `""` when it is empty |
| | `macroName` | string \| nil | the macro a macro reference stands for |
| | `interval` | number \| nil | the step is an interleave and comes back after this many other steps |
| | `oncePerTarget` | boolean | the step runs once for each target |
| `loop` | `repeatCount` | number \| nil | how often the Loop runs its children |
| | `stepFunction` | string \| nil | the Loop's own step function |
| | `children` | array | the nodes inside the Loop |
| `if` | `condition` | string \| nil | the condition as the author wrote it |
| | `conditionIsVariable` | boolean | `true` when EMS works the condition out from a variable, `false` for a macro condition such as `[mod:shift]` |
| | `whenTrue`, `whenFalse` | array | the nodes of the two branches |
| `embed` | `sequence` | string \| nil | the name of the embedded sequence |
| `pause` | `clicks`, `ms` or `gcd` | number \| nil | the length of the pause, in one of the three units |

A version without a tree gives each of its steps as an `action`, so you can read every sequence the same way. Everything in the result is a copy made for this call. You can keep it and change it, and nothing you do to it reaches EMS.

Use this when the structure matters. When a plain list of spells is enough, `GetAuthoredSteps` has the spell ids and icons worked out already.

## `API:GetTempoInfo(name)`

```lua
local tempo = API:GetTempoInfo("My Rotation")
if tempo then
    print(tempo.recommendedMs .. " ms", tempo.confidence, tempo.complexity, tempo.mismatch)
end
```

Returns the tempo advice EMS holds for one sequence in the current spec, or `nil` when no sequence by that name is active or EMS has no tempo data for it yet. Every field is a scalar:

| Field | Type | Meaning |
|---|---|---|
| `recommendedMs` | number | the recommended click rate, in milliseconds between presses |
| `confidence` | string | how far to trust it: `"Calibrated"` once your own presses have tuned it, `"Precise"` when every spell classified, `"Estimated"` when one did not, `"Unknown"` on a record that says neither |
| `complexity` | string \| nil | the classification of the sequence's spells as one rating: `"RELAXED"`, `"STANDARD"`, `"DEMANDING"` or `"INTENSE"` |
| `mismatch` | string | `"slow"` or `"fast"` after a `TEMPO_MISMATCH_SLOW` or `TEMPO_MISMATCH_FAST` for this sequence, back to `"none"` once the press rate is in range again. Those two events fire only while the player has tempo alerts on, so with alerts off this stays `"none"` |

Capability `tempo`, from EMS 2.4.25 (`API_VERSION` 6). Read it again from a `TEMPO_RECOMMENDATION_UPDATED`, `TEMPO_MISMATCH_SLOW` or `TEMPO_MISMATCH_FAST` handler; each one hands you the sequence's name.

## `API:GetSequenceMacroIndex(name)`

```lua
local index = API:GetSequenceMacroIndex("My Rotation")
if index then
    PickupMacro(index)  -- now drag it onto an action bar
end
```

Returns the slot index of the sequence's action-bar macro, or `nil` when EMS has no macro for it. EMS finds the macro in the macro list by its body when you call this, so the index is right at that moment: deleting any character macro moves every macro after it down one slot. Read it again right before each `PickupMacro` rather than keeping it. Once the player deletes the macro by hand, this returns `nil`. It is read-only and never creates anything. To make sure a macro exists first, use the authoring-tier [`handle:EnsureSequenceMacro`](authoring.md#sequence-macros), which makes a new one when the player deleted it, then read or pick up the index.

A sequence's macro is a standard WoW macro EMS maintains, so it's draggable and `PickupMacro`-able with no taint. On a bar it shows the current step, and from EMS 2.4.30 a press casts it. [Some commands](../guides/action-bar-plugin.md#the-honest-limit) still need the player's key.

## `API:GetActiveSequence()`

```lua
-- Added in EMS 2.4.0 (API_VERSION 4).
local name = API:GetActiveSequence()
if name then
    local steps = API:GetSequenceSteps(name)
end
```

Returns the name of the sequence EMS most recently drove, or `nil` when none has been driven this session. A read-only string — there is no setter, and nothing you do through the API changes it.

Read the name literally: **most recently driven, not currently running.** Two things follow, and both bite a plugin that assumes otherwise.

The name is never cleared when a sequence stops. There is no "nothing is running" value other than the `nil` you get before anything has ever run, so a non-nil return tells you what ran last, not that anything is running now. If you need live start/stop, that's the event bus — `SEQUENCE_STEP_ADVANCED` fires per step and is the only thing that tells you a sequence is actually advancing.

The same value is written when hold mode activates, not only when the secure button is clicked. That is why this isn't called `GetClickedSequence`: a sequence the user put into hold mode becomes the active sequence without a click ever landing on it.

It's the value EMS's own UI reads to decide which sequence a panel is talking about, exposed so a plugin doesn't have to mirror `SEQUENCE_STEP_ADVANCED` into its own variable just to answer "which one?".

## `API:GetCurrentContext()`

```lua
local ctx = API:GetCurrentContext()  -- "none", "Raid", "MythicPlusHigh", "Arena", ...
```

Returns the content context EMS has detected, as a string key. It's `"none"` outside any recognized context. The full set of keys is internal and can grow between patches, so treat unknown values as "some context I don't handle" rather than switching exhaustively on it.

From EMS 2.4.25, in rated play on a map that has a context of its own, this returns the map's key, such as `"Arena_CageOfCarnage"` or `"BG_SlayersRise"`, where 2.4.24 returned the rated mode's: `"SoloShuffle"`, `"RatedArena"`, `"RatedBG"` or `"BattlegroundBlitz"`. `CONTEXT_CHANGED` names the same key. On a rated map with no context of its own, you still get the rated mode.

To react to a change, listen for [`CONTEXT_CHANGED`](../reference/event-catalog.md#core-change-signals), which hands you the new and the old key, or read this when you need it.

## `API:GetSetting(key)`

```lua
local layout = API:GetSetting("uiLayout")  -- "classic" | "modern" | nil
```

Returns the value of an allowlisted setting, or `nil` for anything off the allowlist. The allowlist is deliberately small and scalar-valued:

| Key | Type | Meaning |
|---|---|---|
| `uiLayout` | string \| nil | active layout-provider id; `nil` before one is stored |
| `debug` | boolean | whether EMS debug logging is on |

There's no setter. If you need visibility into a setting that isn't allowlisted, subscribe to `SETTING_CHANGED` — it broadcasts every changed key and value, so you can watch for the one you care about.

## `API:GetRegisteredPlugins()`

```lua
for _, p in ipairs(API:GetRegisteredPlugins()) do
    print(p.name, p.version, p.loaded, p.sequenceCount)
end
```

Returns an array of records for plugins that have registered sequences through the addon registry:

| Field | Type | Meaning |
|---|---|---|
| `name` | string | plugin name |
| `version` | string | plugin version as registered |
| `loaded` | boolean | whether its sequences are loaded into the engine |
| `sequenceCount` | number | how many sequences it registered |
