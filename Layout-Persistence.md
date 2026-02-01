# Layout Persistence

MDW automatically saves and restores widget layouts across profile reloads and package updates.

## What's Saved

- Widget dock positions (left, right, or floating)
- Widget sizes and positions
- Row order and side-by-side arrangements (including width ratios)
- Visibility state
- Active tab for tabbed widgets
- Dock widths
- Sidebar and prompt bar visibility

## When It Saves

Layout is saved automatically when:
- The profile exits
- The package is updated

## Layout API

```lua
mdw.saveLayout()     -- Manually save current layout
mdw.loadLayout()     -- Manually load saved layout (usually automatic)
mdw.clearLayout()    -- Delete saved layout, reset to defaults
mdw.showLayout()     -- Print saved layout details to main window
mdw.showWidgets()    -- Print current widget state to main window
```

The layout file is stored at: `getMudletHomeDir() .. "/mdw_layout.lua"`
