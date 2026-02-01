# Header Menus

The header bar at the top of the screen contains two dropdown menus:

- **Layout**: Toggle visibility of the left sidebar, right sidebar, and prompt bar. When a sidebar is hidden, its border space is reclaimed by the main display. Docked widgets are preserved and restored when the sidebar is shown again.
- **Widgets**: Toggle visibility of individual widgets. Each widget is listed with a checkmark indicating its current state.

Click anywhere outside a menu to close it.

## Programmatic Toggle

```lua
-- Toggle a widget's visibility by name
mdw.toggleWidget("Inventory")
```
