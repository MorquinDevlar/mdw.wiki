# Header Menus

The header bar at the top of the screen holds five dropdown menus. From left to right:

- **Admin** (a gear icon, tooltip "Admin / Uninstall"): Contains a single **Uninstall MDW** action. Uninstalling is a two-step confirm - the first click arms it and the row turns red reading "Click again to confirm"; click again within a few seconds (`uninstallConfirmWindow`, 4s) to uninstall. Uninstalling restores your original main-console font size and deletes the saved layout.
- **Sidebars**: Toggle visibility of the left sidebar, right sidebar, and prompt bar. When a sidebar is hidden, its border space is reclaimed by the main display. Docked widgets are preserved and restored when the sidebar is shown again. (The items come from `mdw.config.sidebarsMenuItems`.)
- **Widgets**: Toggle visibility of individual widgets, listed alphabetically with a `[x]` checkmark showing the current state. Clicking a row toggles that widget and leaves the menu open. Only individual widgets are listed - tabbed [groups](Grouped-Widgets) are not. Unchecking a grouped widget removes just that tab from its group; re-checking it brings it back.
- **Font Size**: Adjust font sizes with `- value +` steppers. Rows: **Top Menu** (header buttons and menus), **Widget Header** (widget and group tab labels), and **Main Font Size** (the Mudlet console). Under a **Widget Font Size** heading come **Prompt** (the prompt bar) and one row per widget for its per-widget offset.
- **Theme**: Switch between color themes (gold, fantasy, emerald, sapphire, ruby, slate, violet, copper), each drawn in its own accent color. Hover a theme to preview it live; click to apply. Applying leaves the menu open.

Click anywhere outside a menu to close it. Only one menu can be open at a time.

## Programmatic Control

```lua
mdw.toggleWidget("Inventory")   -- Toggle a widget's visibility by name
mdw.setTheme("emerald")         -- Apply a theme by name
mdw.cycleTheme(1)               -- Cycle to the next theme (-1 for previous)
```
