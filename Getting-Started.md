# Getting Started

MDW is a Mudlet package. Once installed, it builds its sidebar UI automatically when the profile loads and ships a set of example widgets so you can see it working immediately. This page covers how to configure MDW and register your own widgets so they survive reloads and package updates.

## Installing

Install the `.mpackage` through Mudlet's package manager (Toolbox -> Package Manager -> Install). MDW sets up its UI on install and again every time the profile loads. Example widgets appear in the left and right sidebars by default.

## The integration contract

Everything on this page follows one rule: **your scripts never call MDW functions at script-load time - they seed tables that MDW consumes when it builds its UI.** Because of that, none of the following matters:

- where your script sits in Mudlet's script order (above or below MDW)
- whether your package is installed before or after MDW
- MDW package updates (the seeds survive; MDW re-reads them on every setup)

Every snippet below starts with `mdw = mdw or {}` so it is safe even when your script is the first thing that ever mentions MDW.

## Registering your own widgets

Widgets are destroyed and recreated every time the package reloads (profile load or package update). Register a **named** init function in the `mdw.onReady` registry and MDW runs it during every setup:

```lua
-- Safe at any load position: this only touches tables, calls nothing.
mdw = mdw or {}
mdw.onReady = mdw.onReady or {}

mdw.onReady["MyGame"] = function()
  local vitals = mdw.Widget:new({
    name = "Vitals",
    title = "Character Stats",
    dock = "left",
    height = 150,
  })
  vitals:clear()
end

-- If MDW is already running (e.g. your package was just installed),
-- initialize now instead of waiting for the next profile load.
if mdw.isSetUp and mdw.runReadyCallbacks then mdw.runReadyCallbacks("MyGame") end
```

Pick a unique key (`"MyGame"`): if your script re-runs, the assignment replaces your old registration instead of duplicating it. Write the function so it is safe to run repeatedly - `Widget:new()` already returns the existing widget on a name collision, so the usual clear-then-echo pattern is enough.

Registrations run during `mdw.setup()`, sorted by key, before the header menus are finalized - so your widgets are part of the layout from the start. Each registration is isolated: an error in one is reported to the main window and does not stop the others.

MDW's own example widgets register exactly this way (`MDW_Examples.lua` uses `mdw.onReady["MDW_Examples"]`), so they double as a template. If your code depends on newer MDW APIs, check `mdw.version` inside your callback.

> `mdw.registerWidgets(func)` from earlier versions still works, but it is a legacy API: its registrations are anonymous (no replace-on-rerun) and they do not survive package updates. Prefer the registry.

## Configuring MDW

For settings that should be in place before the UI is ever built, seed `mdw.gameConfig` the same way. These act as **defaults**: the player's own saved choices (theme, font sizes, dock widths) still override them.

```lua
mdw = mdw or {}
mdw.gameConfig = mdw.gameConfig or {}
mdw.gameConfig.theme = "sapphire"        -- default theme for new installs
mdw.gameConfig.leftDockWidth = 300
mdw.gameConfig.usePromptTrigger = false  -- your package drives the prompt bar
```

At runtime - from an `onReady` callback, an alias, or any script that runs while MDW is up - use `mdw.configure()` instead. It merges values into `mdw.config` and immediately re-applies settings that can change live (such as `usePromptTrigger`):

```lua
mdw.configure({ usePromptTrigger = false })
```

`mdw.configure()` accepts any [configuration](Configuration) key and returns `mdw` so calls can be chained. Note it is an MDW function, so unlike the seeds above it only exists once MDW has loaded - that is why load-time defaults belong in `mdw.gameConfig`.

## Disabling the example widgets

The bundled example widgets are only there to demonstrate features. To turn them off without editing the package (so the change survives a re-download), seed the flag from your own script:

```lua
mdw = mdw or {}
mdw.loadExamples = false
```

The flag is checked at setup time, so load order does not matter.

## The `mdwReady` event

MDW raises the `mdwReady` event once the UI is fully built. Use it when you only need to *react* to MDW coming up (start GMCP feeds, wire triggers) rather than own widgets:

```lua
registerAnonymousEventHandler("mdwReady", function()
  -- MDW is up; safe to talk to it
end)
```

The event only fires on setups that happen *after* your handler is registered - a script loaded while MDW is already running has missed it, so check `mdw.isSetUp` after registering. The `onReady` registry handles this case for you, which is why it is the recommended path for anything that creates widgets.

In triggers and GMCP handlers, guard your lookups - events can fire in the brief gap while MDW rebuilds during a package update:

```lua
local w = mdw.Widget.get("Vitals")
if w then w:cecho("<green>HP restored\n") end
```

## Where to go next

- [Widget Options](Widget-Options) and [Widget Methods](Widget-Methods) for the widget API
- [Tabbed Widgets](Tabbed-Widgets) for multi-channel widgets
- [Grouped Widgets](Grouped-Widgets) for combining widgets into tabbed groups
- [GMCP Integration](GMCP-Integration) for driving widgets from game data
- [Configuration](Configuration) for the full list of options
