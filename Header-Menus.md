# Header Menus

The header bar at the top of the screen holds the gear at the far left, then any menus a game package has added.

## The gear

A click on the gear (tooltip "Settings") opens its dropdown. From top to bottom it holds:

- **Sidebars**, **Widgets**, **Font Size** and **Theme**. Each of these rows has a `>` at its right edge and opens that menu as a flyout to the right of the dropdown, its top level with the row. The gear's dropdown stays open behind the flyout, and the row stays lit while its flyout is open. A click on another of these rows switches to its flyout, a second click on the same row closes the flyout and leaves the gear open, and a click on the gear closes both.
- Any rows a game package has contributed (see [Scripted Control](Scripted-Control)), between two dividers.
- **Rebuild UI** tears the UI down and builds it fresh, consumer registrations included - the recovery hatch for a half-torn session (`mdw.rebuild()` does the same).
- **Uninstall MDW**, or "Uninstall <uiName>" when a game package brands the UI (see [Getting Started](Getting-Started)), is a two-step confirm: the first click arms it, closes an open flyout and turns the row red, reading "Click again to confirm"; click again within a few seconds (`uninstallConfirmWindow`, 4s) to uninstall. Uninstalling removes every game package registered in `mdw.gamePackages` first, restores your original main-console font size, deletes the saved layout, and then removes MDW itself.

Uninstall is always the last row, so it never moves out from under a pointer that knows where it is.

## The flyouts

- **Sidebars**: Toggle visibility of the left sidebar, right sidebar, and prompt bar - and the input bar, where a game package asked for one and Mudlet can place its input line (see [Getting Started](Getting-Started#the-input-bar)). When a sidebar is hidden, its border space is reclaimed by the main display. Docked widgets are preserved and restored when the sidebar is shown again. (The items come from `mdw.config.sidebarsMenuItems`.)
- **Widgets**: Toggle visibility of individual widgets, listed alphabetically with a `[x]` checkmark showing the current state. Clicking a row toggles that widget and leaves the menu open. Only individual widgets are listed - tabbed [groups](Grouped-Widgets) are not. Unchecking a grouped widget removes just that tab from its group; re-checking it brings it back as a floating widget in the centre (`mdw.showWidget` returns it to its group instead - see [Scripted Control](Scripted-Control)).
- **Font Size**: Adjust font sizes with `- value +` steppers. Rows: **Top Menu** (the header's buttons, the gear's dropdown and its flyouts, and the game menus), **Widget Header** (widget and group tab labels), and **Main Font Size** (the Mudlet console). Under a **Widget Font Size** heading come **Prompt** (the prompt bar) and one row per widget for its per-widget offset.
- **Theme**: Switch between color themes (gold, fantasy, emerald, sapphire, ruby, slate, violet, copper), each drawn in its own accent color. Hover a theme to preview it live, the gear's dropdown behind the flyout included; click to apply. Applying leaves the menu open. However the flyout closes, a preview still showing ends with it.

A flyout too big for the window beside its row is shifted left or up onto it.

## Game menus

A game package's own menus follow the gear, in the order it declared them (see [Scripted Control](Scripted-Control)), so the gear never moves to make room for them. Their rows can be actions, checkboxes, dividers, sliders you drag, or several of those laid side by side in one row.

## Closing menus

Click anywhere outside the open menus to close them. Only one menu is open at a time, apart from the gear's dropdown behind its open flyout: opening a game menu or a context menu closes the gear and its flyout, and opening the gear closes any other menu.

## Programmatic Control

```lua
mdw.toggleWidget("Inventory")         -- Toggle a widget's visibility by name (menu semantics)
mdw.showWidget("Inventory")           -- Reveal by name; see Scripted Control for the full set
mdw.setSidebarVisible("left", false)  -- Sidebars and prompt bar by value
mdw.setMainFontSize(12)               -- Absolute font sizes; the +/- rows call these setters
mdw.setTheme("emerald")               -- Apply a theme by name
mdw.cycleTheme(1)                     -- Cycle to the next theme (-1 for previous)
mdw.toggleMenu("theme")               -- Open the gear with its Theme flyout, or close the flyout
```

Every menu action has a named, set-semantics function behind it (the menu is a thin layer over them) - see [Scripted Control](Scripted-Control).

The menus themselves open and close by key with `mdw.toggleMenu(key)`, `mdw.showMenu(key)` and `mdw.hideMenu(key)`: `"admin"` is the gear, and `"sidebars"`, `"widgets"`, `"layout"` (Font Size) and `"theme"` are its flyouts. `toggleMenu` behaves like a click: opening a menu closes every other one except the gear behind a flyout, and closing a flyout leaves the gear open. `showMenu` on a flyout opens the gear with it and closes any other flyout, and `hideMenu` on the gear closes its flyout too. `mdw.closeAllMenus()` closes every menu. None of them returns anything.
