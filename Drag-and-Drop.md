# Drag and Drop

Drag a widget by its title bar to reposition it. A short movement threshold (5 pixels by default) distinguishes clicks from drags, so clicking the title bar won't accidentally undock the widget.

## Drop Zones

When dragging over a sidebar, visual indicators show where the widget will land:

- **Horizontal indicator** (top/bottom of a row): the widget will be inserted as a new row above or below
- **Vertical indicator** (left/right edge of a widget): the widget will be placed side-by-side in the same row
- **Dock highlight**: the entire dock lights up when a widget is over the drop area
- **No indicator**: dropping the widget will leave it floating

The top and bottom ~10% of each row triggers vertical insertion. The middle area allows side-by-side placement when the widget is dragged past the edge of an existing widget.

## Side-by-Side Docking

Widgets in the same dock can share a row. Drag a widget to the left or right edge of an existing widget to place them side-by-side. A vertical drop indicator shows where the widget will be inserted.

Once side-by-side, a splitter appears between the widgets. Drag it horizontally to adjust their relative widths. The width ratios are preserved in the saved layout.

When resizing widget heights within a shared row, heights snap to match adjacent widgets when they are within 15 pixels (configurable via `snapThreshold`).

## Floating Widgets

Floating (undocked) widgets have resize handles on all four edges. Drag any edge to resize. Minimum dimensions are enforced (`minFloatingWidth`, `minWidgetHeight`).

## Docked Widget Resizing

Docked widgets have a bottom resize handle for adjusting height. When resizing in a shared row, heights snap to adjacent widgets within the `snapThreshold` distance. Dock edge splitters resize the entire sidebar width.
