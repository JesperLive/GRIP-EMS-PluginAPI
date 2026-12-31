# Tier 3 — UI and layout

Replacing the EMS window with a layout of your own takes four pieces, all on `GRIPEMS.API.UI`:

- a **layout provider** that positions EMS's host frames and owns the chrome,
- **`MountPanel`** to pull EMS's built-in panels — the sequence list, the editor, and the rest — into those hosts,
- **`SetClassicChrome(false)`** to hide the default two-panel chrome so yours shows instead,
- **`RegisterView` / `SetActiveView`** for navigation between screens.

A provider on its own gets you seven empty host frames and nothing to put in them. That was the limit of the first version of this API, and it's why a real reskin used to mean editing EMS's source. The panel-mount, chrome, and view methods close that gap: you position the hosts, mount the built-in content into them, hide the classic chrome, and drive your own nav.

EMS keeps its built-in `"classic"` provider — the two-panel window you see by default — and never removes it, so a user can always switch back.

One thing never moves: EMS's single in-window secure button (the Simplified Mode run button) stays parented to the window root, outside every host, so a layout can't taint it. Two panel ids, `vehiclePet` and `metadata`, are reserved with nothing to mount yet. Everything else is yours to place.

## Host frames

The main window (`GRIPEMS_MainFrame`) carries seven plain, empty, hidden host frames. The classic layout ignores them and drives its own two panels; your provider positions and shows the ones it needs and mounts content into them.

| Host | Intended for |
|---|---|
| `navHost` | a navigation rail / sidebar |
| `listHost` | the sequence list |
| `metadataHost` | per-sequence metadata |
| `editorHost` | the editor body |
| `configHost` | a config sidebar |
| `globalViewHost` | global / about-style views |
| `iconFooterHost` | the preview icon strip / footer |

These are intended roles, not enforcement — a host is just a `Frame`. Use the ones that fit your layout.

!!! warning "Hosts are non-secure — keep them that way"
    Host frames are plain `Frame` objects, and a provider may reparent them, so **no secure frame or secure button may ever live under a host.** EMS keeps its one in-window secure button (the Simplified Mode run button) on the window root, outside every host, exactly so a layout plugin can't taint it. If you create secure templates in your plugin, parent them outside the hosts. This is the single most important safety rule on this tier.

### `API.UI:GetHost(name)`

```lua
local editor = API.UI:GetHost("editorHost")
```

Returns the named host frame, or `nil` if the window hasn't been built yet (it's lazy-created the first time the user opens EMS). Resolve hosts inside your provider callbacks — by the time `OnInitPanels` runs, all seven exist.

## The layout provider

A provider is a table with an `id`, a `name`, and a set of optional lifecycle callbacks. EMS calls the callbacks as plain functions with the arguments shown — they are not method-style, so don't expect `self`.

```lua
local provider = {
    id = "acme_modern",          -- must equal the id you register under
    name = "Acme Modern",        -- shown to the user

    OnRegister = function(self) end,                 -- called once, at register time
    OnInitMainFrame = function(mainFrame, hosts) end, -- before panels are built
    OnInitPanels = function(mainFrame, hosts)         -- build your chrome into hosts
        local nav = hosts.navHost
        nav:ClearAllPoints()
        nav:SetPoint("TOPLEFT", mainFrame, "TOPLEFT", 0, -40)
        nav:SetPoint("BOTTOMLEFT", mainFrame, "BOTTOMLEFT", 0, 0)
        nav:SetWidth(160)
        nav:Show()
        -- ... build and parent your widgets into nav, hosts.editorHost, etc.
    end,
    OnApplyLayout = function(context) end,            -- reposition on a layout pass
    OnMinimize = function(mainFrame) end,             -- collapse to title bar
    OnRestore = function(mainFrame) end,              -- expand again
}
```

Every callback is optional, but each must be a function if present. The `id` and `name` are required and must be strings, and the `id` field inside the table must equal the id you register under.

### `API.UI:RegisterLayoutProvider(id, provider)`

```lua
local ok, reason = API.UI:RegisterLayoutProvider("acme_modern", provider)
```

Validates the provider against the contract above, stores it under `id`, and runs its `OnRegister`. Returns `true`, or `false` plus a reason — a malformed contract, a non-function callback, an `id` mismatch, or a duplicate id (it never overwrites an existing provider, including the built-in `"classic"`).

### `API.UI:SetActiveLayoutProvider(id)`

```lua
local ok, reason = API.UI:SetActiveLayoutProvider("acme_modern")
```

Makes `id` the active provider and persists it to the `uiLayout` setting. Returns `false` plus a reason for an unknown id. Call this when the user opts into your layout — not automatically on load, or you'll override their choice.

### `API.UI:GetActiveLayoutProvider()`

```lua
local id = API.UI:GetActiveLayoutProvider()  -- e.g. "classic"
```

Returns the active provider id. Falls back to the stored `uiLayout` setting, then to `"classic"`.

## Mount a built-in panel

`API.UI:MountPanel(panelId, host)` pulls one of EMS's built-in panels out of the classic chrome and into a host you control. This is what fills your layout with EMS's real content instead of leaving you to rebuild the sequence list and editor yourself.

```lua
local ok, reason = API.UI:MountPanel("editor", API.UI:GetHost("editorHost"))
```

Content panels reparent their content root into the host and pin it to fill. The mountable content panels:

| Panel id | What it is |
|---|---|
| `sequenceList` | the sequence list |
| `editor` | the sequence editor body |
| `variables` | the variables panel |
| `conditions` | the conditions panel |
| `macros` | the macros panel |
| `source` | the raw source view |

A few ids behave differently:

- `preview` hands off to the [Preview facade](preview.md), the same as `API.Preview:MountSidebar(host)`.
- `options`, `import`, `export`, and `about` are dialog-class. They open their existing standalone window and ignore the `host` argument.
- `vehiclePet` and `metadata` are reserved — known ids, but no panel is built for them yet, so mounting one returns `false`.

Returns `true`, or `false` plus a reason for an unknown id, a reserved id, or a non-table host on a content panel.

!!! note "Mount order doesn't matter"
    If you call `MountPanel` before the panel has been built (it's lazy, like the window), EMS records your host as a pending mount and applies it the moment the panel comes up. So you can mount from `OnInitPanels` without checking whether a given panel exists yet.

Disable un-mounts every panel your plugin mounted, returning each to the parent it had before — part of the [reversibility](../concepts/reversibility.md) guarantee.

## Hide the classic chrome

`API.UI:SetClassicChrome(enabled)` shows or hides the default two-panel chrome — the left panel, the divider, the right panel, and the title bar — so your layout presents its own instead of sitting on top of EMS's.

```lua
API.UI:SetClassicChrome(false)  -- hide the classic chrome
API.UI:SetClassicChrome(true)   -- show it again
```

`false` hides; `true` (or `nil`) shows. The frames are only toggled, never reparented or destroyed, and their children hide and show with them. Returns `false` with a reason only when the window isn't built yet. If your plugin hid the chrome, disable shows it again for you.

## Views and navigation

Classic EMS has no nav region — it's one window with two panels. A modern layout usually wants named screens (Sequences, Editor, Variables, and so on) with a way to switch between them. Views are that: you register the screens your layout offers, then tell EMS which one is active.

### `API.UI:RegisterView(id, def)`

```lua
local ok, reason = API.UI:RegisterView("sequences", { id = "sequences", name = "Sequences" })
```

Registers a named view. `def` needs an `id` that matches the registry id and a `name`. A duplicate id is rejected. Classic registers no views; the registry is empty until your provider fills it.

### `API.UI:SetActiveView(id)`

```lua
API.UI:SetActiveView("sequences")
```

Makes `id` the active view and fires `GEMS_UI_NAV_CHANGED` with the id, so the rest of your UI (and any listener) can react. Rejects an unknown id. The active view is in-memory only — your provider rebuilds it each load, so it isn't persisted.

### `API.UI:GetActiveView()`

```lua
local id = API.UI:GetActiveView()  -- nil under classic (no active view)
```

Returns the active view id, or `nil` when none is set, which is the classic default.

## Restyle the built-in windows

A layout provider moves the pieces of the main window around. When you only want EMS to look different, you don't need one. `API.UI:OnWindowBuilt` hands you each EMS window once it is built, with its buttons and panels by name, so you don't have to walk through a frame's children and compare the text on them. It is new in EMS 2.4.29: `API_VERSION` 7, capability `windows`.

### `API.UI:OnWindowBuilt(handler)`

```lua
local token, reason = API.UI:OnWindowBuilt(function(windowId, frame, parts)
    if parts.closeBtn then
        Acme_SkinCloseButton(parts.closeBtn)
    end
    if windowId == "export" then
        Acme_AddBorder(frame)
    end
end)
```

EMS builds most windows the first time the player opens them. Your handler runs once for each window, when the window is complete and before it first shows. Windows that already exist when you call `OnWindowBuilt` reach your handler at once, in the order EMS built them, so it doesn't matter how early you call it. EMS can build up to four popup editors, and your handler runs for each of them.

| Argument | Type | Meaning |
|---|---|---|
| `windowId` | string | an id from the table below |
| `frame` | frame | the window |
| `parts` | table | the window's widgets under the part names from the table below |

Each handler gets a `parts` table of its own, so you can change it without affecting another plugin.

`OnWindowBuilt` returns a token, or `false` plus a reason when `handler` isn't a function. An error in your handler stays there: the window opens, other handlers still run, and the message goes to EMS's debug log, which `/gems debug` turns on.

### `API.UI:OffWindowBuilt(token)`

Ends the handler. Windows built later no longer reach it. An unknown token does nothing.

EMS can't undo what your handler changed. If you called `handle:OnWindowBuilt(handler)` on your [plugin handle](plugins.md), EMS ends the handler when the player disables your plugin, but the windows keep their new look until the next `/reload`. Tell the player so in your `OnDisable`.

### `API.UI:GetWindowParts()`

Returns a fresh table that lists the windows of the running EMS: `{ [windowId] = { partName, ... } }`. It holds the same names as this table.

### Windows and parts

These names are part of the API. EMS won't rename or remove an id or a part while the window has it, and a later version can add more. The part is `nil` when a setting has switched it off, as with `tabVariants`, so test for a part before you use it.

| Window id | What it is | Parts |
|---|---|---|
| `main` | the main window | `titleBar`, `titleText`, `versionText`, `closeBtn`, `minimizeBtn`, `settingsBtn`, `resizeGrip`, `leftPanel`, `divider`, `rightPanel` |
| `sequenceList` | the sequence list in the main window | `searchBox`, `classFilterCheck`, `otherCharsCheck`, `scrollBox`, `scrollBar`, `buttonBar`, `newBtn`, `importBtn`, `sortBtn` |
| `editor` | the editor in the main window | `header`, `iconTex`, `nameEditBox`, `saveBtn`, `discardBtn`, `disableBtn`, `exportBtn`, `sendBtn`, `forkBtn`, `recordBtn`, `keyPressEditBox`, `keyReleaseEditBox`, `metadataSection`, `resetModSection`, `versionBar`, `versionBtn`, `addVerBtn`, `dupVerBtn`, `delVerBtn`, `defVerBtn`, `previewFrame`, `previewEditBox`, `previewIconScroll`, `previewToggleBtn`, `previewCopyBtn`, `tabBar`, `tabSteps`, `tabKeybind`, `tabMacros`, `tabContext`, `tabVariables`, `tabVariants`, `tabRaw`, `helpBtn`, `contentArea`, `scrollBar` |
| `steps` | the step list of the editor | `scrollBox`, `scrollBar`, `actionBar`, `addBtn`, `dupBtn`, `upBtn`, `downBtn`, `delBtn`, `saveBtn`, `editArea`, `editHeader`, `editBox`, `editScrollBar` |
| `popupEditor` | a popup editor | `titleBar`, `titleText`, `closeBtn`, `headerArea`, `iconTex`, `nameLabel`, `saveBtn`, `discardBtn`, `versionBar`, `versionBtn`, `tabBar`, `contentArea`, `stepScrollBox`, `actionBar`, `addStepBtn`, `delStepBtn`, `moveUpBtn`, `moveDownBtn` |
| `import` | the import window | `titleBar`, `titleText`, `closeBtn`, `previewBtn`, `clearBtn` |
| `export` | the export window | `titleBar`, `titleText`, `closeBtn` |
| `compare` | the Sequence Comparison window | `titleBar`, `titleText`, `closeBtn` |
| `merge` | the window for an update of a sequence that the player edited, from EMS 2.5.0 | `titleBar`, `titleText`, `closeBtn` |
| `starter` | the window with the ready sequences, from EMS 2.7.0 | `titleBar`, `titleText`, `closeBtn` |
| `debug` | the debug window; `viewBtn` from EMS 2.5.0 | `titleBar`, `titleText`, `closeBtn`, `clearBtn`, `copyBtn`, `viewBtn`, `resizeGrip` |
| `debugCounts` | the counts of the debug window, from EMS 2.5.0 | `titleBar`, `titleText`, `closeBtn` |
| `iconPicker` | the icon window, from EMS 2.5.0 | `titleBar`, `titleText`, `closeBtn`, `searchBox`, `autoBtn`, `scrollBar` |
| `repair` | the Repair window | `titleBar`, `titleText`, `closeBtn`, `doneBtn`, `undoBtn`, `fixAllBtn`, `scrollBox`, `scrollBar` |
| `keyConflicts` | the Keybind Conflicts window | `titleBar`, `titleText`, `closeBtn`, `refreshBtn`, `undoBtn`, `fixAllBtn`, `scrollBox`, `scrollBar` |
| `browser` | the browser for other players' sequences | `titleBar`, `titleText`, `closeBtn` |
| `collectionRemove` | the window that removes a collection, from EMS 2.5.0 | `titleBar`, `titleText`, `closeBtn`, `removeBtn`, `cancelBtn` |
| `spellCache` | the spell cache viewer | `titleBar`, `titleText`, `closeBtn`, `resizeGrip` |
| `spellPicker` | the spell picker | `titleText`, `closeBtn`, `helpBtn`, `searchBox` |
| `conditionPicker` | the condition picker | `titleText`, `closeBtn`, `applyBtn`, `convertBtn`, `cancelBtn` |
| `conditionBuilder` | the condition builder | `titleText`, `closeBtn`, `applyBtn`, `cancelBtn`, `addBtn` |
| `lineBuilder` | the line builder, from EMS 2.5.0 | `titleText`, `closeBtn`, `applyBtn`, `cancelBtn`, `readyBtn` |
| `help` | the help popover | `titleText`, `bodyText`, `closeBtn` |
| `tour` | the tour | `titleText`, `bodyText`, `closeBtn`, `backBtn`, `skipBtn`, `nextBtn` |
| `whatsNew` | the window with what's new | `titleText`, `closeBtn` |
| `tracker` | the tracker on the screen | `modText`, `restrictText` |
| `tempo` | the tempo overlay | `titleBar`, `titleText`, `closeBtn` |
| `quickMenu` | the floating quick menu | `expandBtn` |
| `dialog` | the question and input dialog | `bodyText`, `editBox`, `button1`, `button2`, `button3` |

Two windows are left out on purpose. The one that asks the player to allow imported code isn't reported, so that no plugin gets the parts of that question. The settings window belongs to AceConfigDialog, which builds it anew each time.

### What to watch out for

- **Hook, don't replace.** Use `HookScript` on a part. `SetScript` takes away the script EMS put there.
- **Buttons repaint themselves.** An EMS button sets its background and border when the mouse enters, leaves or presses it, and again when the player changes the theme. To keep colours of your own, set them again in `HookScript("OnEnter", ...)`, `HookScript("OnLeave", ...)`, `HookScript("OnMouseDown", ...)` and `HookScript("OnMouseUp", ...)`.
- **Leave the main window's place alone in combat.** `main` holds the secure run button of Simplified Mode, so the game refuses to show, hide, move or resize the window during combat. Test `InCombatLockdown()` first. Colours, textures and fonts are fine at any time.
- **Rows come and go.** The rows of a list aren't parts. `scrollBox` is Blizzard's `WowScrollBoxList`, which reuses its rows while the player scrolls. `ScrollUtil.AddInitializedFrameCallback(parts.scrollBox, callback, owner, true)` gives you each row when it is set up.
- **Don't move a part to another parent.** EMS places its parts again when a window changes its size or its text.

## Lifecycle and dispatch

The window is lazy-created the first time the user opens it. On that first open, EMS:

1. builds `GRIPEMS_MainFrame` and the seven hosts (empty, hidden),
2. resolves the active provider (default `"classic"`),
3. calls `OnInitMainFrame(mainFrame, hosts)`, then `OnInitPanels(mainFrame, hosts)`,
4. fires `GEMS_UI_READY`,
5. builds a read-only `context` and calls `OnApplyLayout(context)`, then fires `GEMS_UI_LAYOUT_APPLY`.

The minimize button routes through your `OnMinimize` / `OnRestore`. If your `OnInitPanels` throws, EMS logs it and falls back to the classic layout, so a broken provider degrades to the stock UI rather than an empty window.

### The `context` passed to `OnApplyLayout`

A read-only snapshot — scalars and `IsShown` booleans, no live frame handles:

| Field | Type | Meaning |
|---|---|---|
| `navId` | string \| nil | active nav region (`nil` under classic) |
| `editorTab` | any \| nil | the editor's active tab |
| `selectedSequence` | string \| nil | currently selected sequence |
| `panelVisibility.left` | boolean | is the left panel shown |
| `panelVisibility.right` | boolean | is the right panel shown |
| `previewMode` | string \| nil | current preview mode |
| `frameWidth` / `frameHeight` | number \| nil | current window size |

## Taking over the first paint (load order)

The active provider is resolved when the window is built, which is the first time the user opens it. So to own the first paint, your provider must be registered **and** active before that happens:

- Register at `PLAYER_LOGIN` (EMS has loaded; the window usually hasn't been opened yet).
- Persist the user's opt-in with `SetActiveLayoutProvider` — because it writes `uiLayout`, the next time the window builds, EMS resolves your provider on its own.

If you register after the window already exists this session, EMS won't rebuild it underneath the user. Apply your layout on the next `GEMS_UI_LAYOUT_APPLY`, or let it take effect when they reopen or `/reload`.

## Theme integration

`API.UI:RegisterPanelFrame(frame, category, class)` also lives on this sub-table. It's the Tier 5 hook for making your frames inherit the active EMS skin — see [Tier 5 - Theme](theme.md).
