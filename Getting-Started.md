# Getting Started

MDW is a Mudlet package. Once installed, it builds its sidebar UI automatically when the profile loads and ships a set of example widgets so you can see it working immediately. This page covers how to configure MDW and register your own widgets so they survive reloads and package updates.

## Installing

Install the `.mpackage` through Mudlet's package manager (Toolbox -> Package Manager -> Install). MDW sets up its UI on install and again every time the profile loads. Example widgets appear in the left and right sidebars by default.

## Disabling the example widgets

The bundled example widgets are only there to demonstrate features. To turn them off without editing the package (so the change survives a re-download), set the flag from your own script:

```lua
mdw.loadExamples = false
```

The flag is checked at setup time, so load order does not matter.

## Configuring MDW

Use `mdw.configure()` to change settings. Call it once from your own script at load time. It runs before the UI is built, so your values are in place from the first setup:

```lua
mdw.configure({
  theme = "sapphire",
  leftDockWidth = 300,
  usePromptTrigger = false,
})
```

`mdw.configure()` accepts any [configuration](Configuration) key and merges it into `mdw.config`. It is also safe to call again at runtime - settings that can change live (such as `usePromptTrigger`) re-apply immediately. It returns `mdw` so calls can be chained.

You can also set `mdw.config` values directly, but `mdw.configure()` is preferred because it applies live-changeable settings for you and forwards a `widgets` function to `registerWidgets` (see below).

## Registering your own widgets

Widgets you create must be recreated every time the package reloads (on profile load or package update). Register a creation function so MDW calls it during setup:

```lua
mdw.registerWidgets(function()
  mdw.Widget:new({
    name = "Vitals",
    title = "Character Stats",
    dock = "left",
    height = 150,
  })
end)
```

Registered functions run during `mdw.setup()`, before the header menus are finalized, so your widgets are part of the layout from the start. You can register more than one function; each is called in turn.

`mdw.configure()` can register a creation function in the same call via the `widgets` key:

```lua
mdw.configure({
  theme = "emerald",
  widgets = function()
    mdw.Widget:new({ name = "Vitals", dock = "left" })
  end,
})
```

## The `mdwReady` event

MDW raises the `mdwReady` event once the UI is fully built. This is an alternative to `registerWidgets` for creating widgets or wiring up handlers after MDW is available:

```lua
-- Script with an mdwReady event handler
function onMdwReady()
  mdw.Widget:new({ name = "Vitals", dock = "left" })
end
```

Use `registerWidgets` (or `mdw.configure({ widgets = ... })`) when you want your widgets created as part of the initial layout pass. Use `mdwReady` when you just need to run code once MDW is ready. Either way, widgets are recreated on every reload because the setup runs again.

## Where to go next

- [Widget Options](Widget-Options) and [Widget Methods](Widget-Methods) for the widget API
- [Tabbed Widgets](Tabbed-Widgets) for multi-channel widgets
- [Grouped Widgets](Grouped-Widgets) for combining widgets into tabbed groups
- [GMCP Integration](GMCP-Integration) for driving widgets from game data
- [Configuration](Configuration) for the full list of options
