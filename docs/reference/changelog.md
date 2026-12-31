# API changelog

What changed in the public plugin API, per EMS release. This is not the EMS changelog: the addon ships plenty that never touches your plugin, and that noise is exactly what makes a full changelog useless for this. Everything below either adds something you can call, changes what an existing call returns, or fixes a case where a call misbehaved.

Newest first. A release that isn't listed didn't change the API surface.

!!! warning "One release `API_VERSION` won't tell you about"

    From EMS 2.4.0, `API_VERSION` bumps on **any addition** to the surface, so
    `RequireVersion` is a real gate again. One release predates that rule and is
    still in the wild: EMS **2.3.7** added `GetAuthoredSteps` while the contract
    stayed at `3`, on the older "breaking changes only" policy. So
    `RequireVersion(3)` answers yes on 2.3.0 and on 2.3.9 alike, and the
    capability list can't separate them either: `stepdata` predates the method.

    If you support 2.3.7, **feature-detect the specific thing you need**:

    ```lua
    if API.GetAuthoredSteps then
        -- 2.3.7 or newer
    end
    ```

    Reading a key the API doesn't have returns `nil` rather than raising, so the
    check is safe on any build.

## EMS 2.7.0 - 2026-12-31

### Added

- **One window more for [`API.UI:OnWindowBuilt`](../api/ui-layout.md#windows-and-parts)**: `starter`, the window with the ready sequences. Its parts are `titleBar`, `titleText` and `closeBtn`. No function changed, and `API_VERSION` stays `8`. An older EMS has no such window, so your handler never gets it there.

## EMS 2.5.0 - 2026-12-27

### Added

- **`formKeybinds` in [`API:GetSequenceInfo(name)`](../api/data.md)**: a row for each key that plays the sequence in one form only, with `key`, `form` and `formName`. Such a key isn't in `keybinds`, so a plugin that draws keys can show both.
- **Five windows more for [`API.UI:OnWindowBuilt`](../api/ui-layout.md#windows-and-parts)**: `merge`, `debugCounts`, `iconPicker`, `collectionRemove` and `lineBuilder`. The debug window has the new part `viewBtn`.

### Changed

- **`API_VERSION` is now `8`.** `RequireVersion(8)` is the gate for everything above. No existing field changed.

## EMS 2.4.31 - 2026-12-26

### Changed

- **The player reads why your [import provider](../api/authoring.md) could not read a string.** Raise the reason with `error("...")` in `Parse`. When no format takes the string, the import window shows that text without your file and line. With several providers the first reason counts. Up to 2.4.30 the window said "unknown format" whatever you raised. No function changed, and `API_VERSION` stays `7`.
- **A renamed sequence keeps its macro.** EMS used to delete the macro and make a new one, so a bar button that your plugin had filled with it went empty. The macro's name and text do change, so ask [`API:GetSequenceMacroIndex(name)`](../api/data.md#apigetsequencemacroindexname) with the new name.

## EMS 2.4.30 - 2026-12-25

### Changed

- **A sequence's macro on an action bar casts its step.** That is the macro that [`handle:EnsureSequenceMacro(name)`](../api/authoring.md#sequence-macros) makes and [`API:GetSequenceMacroIndex(name)`](../api/data.md#apigetsequencemacroindexname) finds. A press casts the `/cast`, `/spell` and `/use` lines of the step and moves the sequence on. The [action-bar guide](../guides/action-bar-plugin.md#the-honest-limit) names the commands that still need the player's key. No function changed, and `API_VERSION` stays `7`.
- **The macro has a new text.** It clicks the sequence's button with a mouse button named `Bar`, and further lines click `GRIPEMS2` to `GRIPEMS5` when a step has more than one cast. EMS rewrites the standing macros when the player logs in. If your plugin looks for the old `/click` line in the macro list, ask `GetSequenceMacroIndex` instead.
- **An error in the `OnRegister` of a [step function](../api/registries.md#apiregisterstepfunctionid-spec)** reaches the game's error handler with your file and line, as an error in the other callbacks has since 2.4.28.

## EMS 2.4.29 - 2026-12-25

### Added

- **[`API.UI:OnWindowBuilt(handler)`](../api/ui-layout.md#apiuionwindowbuilthandler)** runs your function for each EMS window once it is built, with the window's buttons and panels by name. [`API.UI:OffWindowBuilt(token)`](../api/ui-layout.md#apiuioffwindowbuilttoken) ends it, and [`API.UI:GetWindowParts()`](../api/ui-layout.md#apiuigetwindowparts) lists the windows and the names EMS won't change. On the handle, `handle:OnWindowBuilt(handler)` ends when the plugin is disabled. Capability `windows`.
- **[`API:GetAuthoredActions(name)`](../api/data.md#apigetauthoredactionsname)** returns the active version as its author built it, a tree of copies with every Loop, If, pause, embed, interleave and disabled step. `shapeVersion` tells you which shape you read. Capability `authoredactions`.
- **`text` on every step** of [`API:GetSequenceSteps(name)`](../api/data.md#apigetsequencestepsname) and [`API:GetAuthoredSteps(name)`](../api/data.md#apigetauthoredstepsname): the step's macro text. A trinket step such as `/use 13` has no spell, so until now it looked like an empty one.

### Changed

- **`API_VERSION` is now `7`.** `RequireVersion(7)` is the gate for everything above. No existing field changed.
- **A sequence keeps its button until the player reloads.** After an edit, an import or a call of `handle:UpdateSequence`, its key and a `/click` line play the new steps at once. EMS used to make a second button under the same name, and the game stays with the one that it found first.

### Corrected in these docs

- **A sequence's macro on an action bar casts nothing.** The [action-bar guide](../guides/action-bar-plugin.md#the-honest-limit) and the pages on [`EnsureSequenceMacro`](../api/authoring.md#sequence-macros) and [`GetSequenceMacroIndex`](../api/data.md#apigetsequencemacroindexname) called it a simplified way to run the sequence. A press moves the sequence to its next step, and the game casts nothing. No function of the API changed.

## EMS 2.4.28 - 2026-12-25

### Changed

- **An error in [`OnEnable` or `OnDisable`](../api/plugins.md), or in the [`OnRegister`](../api/registries.md) of a provider or a condition,** reaches the game's error handler with your file and line. EMS used to swallow it without a word. It still never stops EMS.
- **[`handle:EnsureSequenceMacro(name)`](../api/authoring.md#sequence-macros)** answers with the slot of a macro that already stands for the sequence, and doesn't count that macro as your plugin's. Disabling your plugin leaves it alone.

## EMS 2.4.25 - 2026-12-04

### Added

- **[`API:GetTempoInfo(name)`](../api/data.md#apigettempoinfoname)** returns the tempo EMS recommends for a sequence in the current spec: `recommendedMs`, the recommended click rate, its `confidence`, the spell classification `complexity` and the `mismatch` state, `"slow"`, `"fast"` or `"none"`. It is `nil` when the sequence has no tempo data. Capability `tempo`.
- **[`TEMPO_RECOMMENDATION_UPDATED`, `TEMPO_MISMATCH_SLOW` and `TEMPO_MISMATCH_FAST`](../reference/event-catalog.md#tempo)** are on the public bus, and `ListEvents` lists them. Each hands you the sequence's name.

### Changed

- **`API_VERSION` is now `6`.** `RequireVersion(6)` is the gate for `GetTempoInfo` and the three tempo events. No existing call changed outside hold mode and the context keys of rated play.
- **[`API:GetSequenceSteps(name)`](../api/data.md#apigetsequencestepsname)** returns the steps unexpanded while hold mode is active for the sequence, the array the hold button cycles, so the `step` of `SEQUENCE_STEP_ADVANCED` still indexes it.
- **[`API:GetCurrentContext()`](../api/data.md#apigetcurrentcontext) and [`CONTEXT_CHANGED`](../reference/event-catalog.md#core-change-signals)** name the map's key in rated play on a map that has a context of its own, such as `Arena_CageOfCarnage` or `BG_SlayersRise`. 2.4.24 named the rated mode there: `SoloShuffle`, `RatedArena`, `RatedBG` or `BattlegroundBlitz`. A plugin that checks for a rated mode's key now sees the map's on those maps.

## EMS 2.4.22 - 2026-11-01

### Added

- **[`API:GetSequenceInfo(name)`](../api/data.md#apigetsequenceinfoname)** returns `keybinds`, a fresh array of every key bound to the sequence, as a sequence can now hold more than one. The active loadout's keys come first, then the spec's, each group sorted. The array is empty when no key is bound. `keybind` stays, and is its first entry.

### Changed

- **`API_VERSION` is now `5`.** `RequireVersion(5)` is the gate for `keybinds`. No existing call changed.

## EMS 2.4.21 - 2026-10-17

### Changed

- **[`handle:CreateSequence(name, data)`](../api/authoring.md#owned-sequences)** refuses a name whose action buttons would overlap another sequence's, and a name EMS keeps for its own frames. A modifier variant's button adds `_v` and a number, so `Acme Burst v2` is refused while `Acme Burst` exists, and `Acme Burst!` clashes with `Acme Burst`. A name you already own isn't checked again.
- **[`handle:EnsureSequenceMacro(name)`](../api/authoring.md#sequence-macros)** answers `false` and a reason for a sequence with no button because another sequence or frame uses its button name.
- **`SEQUENCE_UPDATED`** also fires when a variable rename rewrites a sequence, and when Auto-refresh macro-reference steps updates a step.
- **[`API:GetSequenceInfo(name)`](../api/data.md#apigetsequenceinfoname)** hands back the sequence's own fields in the types the data reference lists, because EMS now checks them when a sequence is imported, registered, edited or loaded. `version` is a string, a number or `nil`, normally the string `"1"`.
- **The [event catalog](../reference/event-catalog.md#when-sequence-events-fire)** now says when each sequence event fires. A rebuild fires `SEQUENCE_DELETED`, then `SEQUENCE_CREATED`, for a sequence that still exists.

### Fixed

- **`handle:CreateSequence`** refuses a name whose saved sequence isn't yours before EMS restores the saved sequences at the first `PLAYER_ENTERING_WORLD`. Called from `PLAYER_LOGIN`, it used to replace the player's saved sequence with yours.
- **`handle:EnsureSequenceMacro(name)`** remakes the macro the player deleted by hand, where it used to answer `false` with `macro creation failed`.
- **[`API:GetSequenceMacroIndex(name)`](../api/data.md#apigetsequencemacroindexname)** and `EnsureSequenceMacro` find the macro by its body, so deleting another macro can't leave them on the wrong slot.
- **`API:GetSequenceInfo(name)`** lists a variable used only in a modifier variant, Key Press or Key Release in `variableDeps`. Its `createdAt` is a number for a sequence your plugin made, stamped when you send none.

## EMS 2.4.12 - 2026-09-03

### Fixed

- **[`API:GetSequenceInfo(name)`](../api/data.md#apigetsequenceinfoname)** reports `activeVersionIndex` again for a sequence that has a live version. 2.4.11 moved the type screen for the active version onto the engine's accessor, but this function kept hand-rolling its own position loop against the value it had screened locally. Once the two stopped agreeing, the field came back `nil` for exactly the sequence whose in-game badge was showing V2 live. The position now comes from the engine, which reads the unscreened element deliberately: an array position stays knowable even when the element at it is malformed. Nothing else in the returned table changed. A `nil` check you added around `activeVersionIndex` after 2.4.11 is still correct and still worth keeping: a version that genuinely does not resolve returns `nil` here, as it always has.

## EMS 2.4.11 - 2026-09-02

### Fixed

- **[`API:GetSequenceInfo(name)`](../api/data.md#apigetsequenceinfoname)** stopped raising on a sequence whose active version is not a table, and stopped reporting a step count for one whose `steps` field is not a table either. The old code read `stepFunction` off whatever the version resolved to, so a number or a boolean there threw inside your call. A string `steps` field failed more quietly: the length operator ran on the string, so a sequence holding `"abcd"` came back with an `activeStepCount` of `4`. The resolved version is screened now, and three keys move with it on a corrupt sequence: `stepFunction` and `activeVersionIndex` are `nil`, and `activeStepCount` is `0`. `activeVersionIndex` is the one to look at if you were relying on it, because it used to name the corrupt version's position rather than raising. A sequence with well formed data is unaffected, so this only ever changes a case that used to throw or hand back a count nothing authored.

## EMS 2.4.0 - 2026-08-14

### Added

- **[`API:GetActiveSequence()`](../api/data.md#apigetactivesequence)** returns the name of the sequence EMS most recently drove, or `nil` when none has been driven this session. A read-only string with no setter. It saves you mirroring `SEQUENCE_STEP_ADVANCED` into your own variable just to answer "which sequence?". Read the name literally: it is **most recently driven**, not currently running. The value is never cleared when a sequence stops, and hold-mode activation writes it just as a secure-button click does, so a non-nil result tells you what ran last, not that anything is running now. For live start/stop, stay on `SEQUENCE_STEP_ADVANCED`.
- **`authoredsteps` capability id**: [`GetAuthoredSteps`](../api/data.md#apigetauthoredstepsname) now has an id of its own. It previously sat under `stepdata`, which predates it and therefore couldn't detect it.

### Changed

- **`API_VERSION` is now `4`, and the bump rule changed.** The contract used to say it bumped only on a breaking change; in practice v2 and v3 both bumped on purely additive growth, and 2.3.7's `GetAuthoredSteps` was the one addition that didn't. The rule now matches the practice: **any addition to the surface bumps `API_VERSION`.** Nothing about an existing call changed, so no plugin needs edits. This makes `RequireVersion(4)` a reliable gate for everything listed above, and leaves 2.3.7 as the single build where a presence check is still the only option.

## EMS 2.3.15 - 2026-07-29

### Fixed

- **[`API:GetSequenceInfo(name)`](../api/data.md#apigetsequenceinfoname)** stopped raising on a sequence whose stored `versions` field is not a table. The old code handed that value straight to `ipairs`, so the error surfaced inside your call instead of the function returning something you could check. A non-table now reads as an empty list: the call returns normally, with `versionCount` and `contextVersionCount` both `0` and `activeVersionIndex` left `nil`. A sequence with well formed data is unaffected, so this only ever changes a case that used to throw.

## EMS 2.3.7 - 2026-07-11

### Added

- **[`API:GetAuthoredSteps(name)`](../api/data.md#apigetauthoredstepsname)** returns the active version's per-step spell data in **authored base order**, as `{ index, spellID, spellName, icon }`. This is the order the user wrote, before the step function expands it and before interleave copies land. Use it when you want per-spell frequency or the base order; keep using [`GetSequenceSteps`](../api/data.md#apigetsequencestepsname) for anything that has to line up with the live step.

### Changed

- **`SEQUENCE_STEP_ADVANCED` now reports the expanded `numSteps`.** It previously fired the *authored* count while the button cycled the *expanded* array, so a 4-step Priority sequence advanced through steps 1..10 while the event told you `numSteps = 4`. It now fires `10`, and `numSteps` matches `#GetSequenceSteps(name)` for the same sequence.

    !!! danger "This one can break a working plugin"

        If you drew a progress readout from this payload, it was wrong before and
        is right now, so nothing needs to change. But if you **compensated** for the old
        mismatch (recomputing the real count yourself, or scaling the step index
        against it), that workaround now double-counts. Drop the compensation.
        Sequential and Random sequences are unaffected: expanded and authored are
        the same array there, so those never disagreed.

- **`GetSequenceList()[i].stepCount` now sits in the execution domain for dormant sequences too.** A registered-but-not-activated sequence reported the compiled count while `#GetSequenceSteps(name)` reported the expanded one: the same 4-vs-10 split, reachable through `GetSequenceList` because it iterates dormant entries. `stepCount` now always equals `#GetSequenceSteps(name)` and is a valid denominator for `currentStep`, which is what [the data reference](../api/data.md#apigetsequencelist) always claimed.

## EMS 2.3.4 - 2026-07-03

### Added

- **[`GetSequenceInfo`](../api/data.md#apigetsequenceinfoname) gained five metadata fields**: `help`, `helplink`, `changelog`, `talentString`, and `url`. All scalar copies, all `nil` when the author didn't set them. `talentString` carries a sequence's talent loadout string, which survives import, save, re-export, and duplication, so a plugin can offer "load this build" next to a rotation without asking the user to paste anything.

## EMS 2.3.1 - 2026-06-30

### Fixed

- **`GetSequenceList()` and `SEQUENCE_STEP_ADVANCED` no longer error on a version with no steps.** Three accessors checked that the version table existed but not that its `steps` field did, so an empty version raised `attempt to get length of a nil value` on the length operator. They short-circuit to `0` now.

## EMS 2.3.0 - 2026-06-30

### Added

- **`API_VERSION` 3**, with the `stepdata`, `macro`, and `slash` capabilities. This is the action-bar surface: [`GetSequenceSteps`](../api/data.md#apigetsequencestepsname) and [`GetSequenceMacroIndex`](../api/data.md#apigetsequencemacroindexname) to read, [`handle:EnsureSequenceMacro`](../api/authoring.md#sequence-macros) and [`handle:RegisterSlashCommand`](../api/authoring.md#slash-commands) to author. See the [action-bar plugin guide](../guides/action-bar-plugin.md).

## Getting notified

New entries here are posted to the **plugin-dev channel** on [Discord](https://discord.gg/temptingus) when they ship, so you don't have to poll this page.

If you'd rather not sit in Discord, watch [the docs repo](https://github.com/JesperLive/GRIP-EMS-PluginAPI): **Watch → Custom → Releases**. Every API change here gets a matching release, and GitHub will mail you.

## Something missing?

If a release changed behaviour your plugin depends on and it isn't written down here, that's a bug in this page. [Open an issue](https://github.com/JesperLive/GRIP-EMS-PluginAPI/issues) and it gets added.
