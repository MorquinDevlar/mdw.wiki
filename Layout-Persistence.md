# Layout Persistence

MDW automatically saves and restores widget layouts across profile reloads and package updates.

## What's Saved

- Widget dock positions (left, right, or floating)
- Widget sizes and positions
- Row order and side-by-side arrangements (including width ratios)
- Visibility state
- Active tab and tab order for tabbed widgets
- Tabbed groups: their members, order, and active tab (and each member's group)
- Dock widths
- Sidebar and prompt bar visibility
- Prompt bar height
- Font sizes (content, main console, prompt offset, header, menu, and tab)
- The font family (the one you chose, not a fallback MDW substituted for a session)
- Per-widget font adjustments
- Fill state
- Active theme
- Your original main-console font size, and its family when `applyMainFont` is on (so a full uninstall can restore them)
- Game package settings (`mdw.gameSettings`, stored under the `game` key and restored before `onReady` callbacks run - see [Getting Started](Getting-Started))

## When It Saves

Layout is saved automatically when:
- The profile exits or the package is updated
- A widget is docked, undocked, or has its visibility toggled
- Widgets are grouped, ungrouped, or a group's tab is switched
- Dock edges, widget borders, or splitters are resized
- The prompt bar is resized
- Font sizes or the font family are changed
- The theme is changed
- Tabs are reordered
- A scripted placement, size, or visibility change is made ([Scripted Control](Scripted-Control))
- Your package calls `mdw.saveLayout()` after changing `mdw.gameSettings`

## Layout API

```lua
mdw.saveLayout()       -- Manually save current layout
mdw.loadLayout()       -- Manually load saved layout (usually automatic)
mdw.clearLayout()      -- Delete the saved layout file; defaults apply on the next profile load
mdw.resetLayout(opts)  -- Delete it AND rebuild the UI from the factory defaults right now
                       -- (opts.keepGameSettings, default true, preserves mdw.gameSettings)
mdw.describeLayout()   -- The current layout as plain data (see Scripted Control)
mdw.showLayout()       -- Print saved layout details to main window
mdw.showWidgets()      -- Print current widget state to main window
```

The layout file is stored at: `getMudletHomeDir() .. "/mdw_layout.lua"`
