# Header Menus

The header bar at the top of the screen contains four dropdown menus:

- **Sidebars**: Toggle visibility of the left sidebar, right sidebar, and prompt bar. When a sidebar is hidden, its border space is reclaimed by the main display. Docked widgets are preserved and restored when the sidebar is shown again.
- **Widgets**: Toggle visibility of individual widgets. Each widget is listed with a checkmark indicating its current state.
- **Font Size**: Adjust font sizes for widget content, main console, prompt bar, and widget headers using +/- controls.
- **Theme**: Switch between color themes (gold, fantasy, emerald, sapphire, ruby, slate, violet, copper). Hover to preview a theme, click to apply.

Click anywhere outside a menu to close it. Only one menu can be open at a time.

## Programmatic Toggle

```lua
-- Toggle a widget's visibility by name
mdw.toggleWidget("Inventory")
```
