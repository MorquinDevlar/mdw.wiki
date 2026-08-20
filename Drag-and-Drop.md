# Drag and Drop

MDW widgets are moved, docked, grouped, and resized by dragging. A short movement threshold (5 pixels by default, `dragThreshold`) distinguishes clicks from drags, so a plain click never repositions anything.

## Moving a floating widget

Drag a floating widget by its title bar to move it. The widget follows the cursor and stays floating - a title-bar drag never docks it. To dock a widget, drag its **tab** (see below).

## Docking and the tab drag

Every widget carries a tab (its title reads as a tab even when it is on its own). Dragging that tab is how you dock, undock, and combine widgets:

- Drag a tab over a **sidebar** to dock it there.
- Drag a docked widget's tab away from the dock to tear it out and float it.
- Drop a tab onto another widget to place it beside, above, below, or grouped with that widget.

While dragging over a sidebar, MDW shows where the widget will land:

- **Dock highlight** - the target sidebar lights up (`dockHighlight` color) when the tab is over it.
- **Drop preview block** - a grey block shows the exact slot the widget will take.
- **End band** - when the tab is over a sidebar but not over any specific widget, a band at the top or bottom edge (`dropEndBandHeight`, 48px) previews docking at that end of the column.

Dropping somewhere that is not a dock zone leaves the widget floating.

## Where a drop lands on a target widget

When you drop a tab onto an existing widget, the region of that widget you release over decides the result:

- **Tab bar** (the strip across the top): the two widgets are combined into a tabbed [group](Grouped-Widgets). A ghost tab shows where the new tab will slot in.
- **Left or right edge**: the widget is placed **side-by-side** in the same row.
- **Top or bottom edge**: the widget is inserted as a new row above or below.
- **Bottom of a multi-column row**: the widget is stacked as a sub-column.

## Side-by-side docking

Widgets in the same dock can share a row. Drop a widget on the left or right edge of an existing widget to place them side-by-side; the new widget matches the target's height.

Once side-by-side, a splitter appears between the widgets. Drag it horizontally to adjust their relative widths (down to `minWidgetWidth`, 50px). The width ratios are preserved in the saved layout.

## Grouping widgets

Dropping a tab onto another widget's tab bar combines the two into a single tabbed group that shares one dock slot. This is a distinct feature with its own page - see [Grouped Widgets](Grouped-Widgets) for grouping, ungrouping, and the `mdw.Stack` API.

## Resizing

**Docked widgets** have a bottom resize handle for adjusting height. When resizing within a shared row, heights snap to adjacent widgets and column edges when they are within `snapThreshold` (15px). The bottom widget in a dock column fills the remaining height automatically, so it has no manual bottom handle.

**Dock edges** have splitters that resize the whole sidebar width, clamped between `minDockWidth` (150) and `maxDockWidth` (1000). Their grab area extends `dockGap` pixels into the gap beside the main display, so the thin line is easy to catch; the prompt bar's separator works the same way.

**Floating widgets** have resize handles on all four edges and four corners. Drag an edge to resize one dimension or a corner to resize both. Minimum dimensions are enforced (`minFloatingWidth`, `minWidgetHeight`), and growth is capped so the widget stays inside the main window.
