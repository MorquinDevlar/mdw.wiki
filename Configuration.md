# Configuration

Customize the appearance by modifying `mdw.config` before widgets are created:

```lua
-- Dock dimensions
mdw.config.leftDockWidth = 300
mdw.config.rightDockWidth = 250
mdw.config.minDockWidth = 150
mdw.config.maxDockWidth = 1000

-- Widget dimensions
mdw.config.widgetHeight = 200
mdw.config.titleHeight = 25
mdw.config.minWidgetHeight = 50

-- Colors (CSS format)
mdw.config.sidebarBackground = "rgb(26,24,21)"
mdw.config.widgetBackground = "rgb(30,30,30)"
mdw.config.headerBackground = "rgb(38,38,38)"

-- Text colors (decho format: R,G,B)
mdw.config.headerTextColor = "140,120,80"

-- Typography
mdw.config.fontFamily = "JetBrains Mono NL"
mdw.config.fontSize = 11

-- Rebuild styles after changing colors
mdw.buildStyles()
```

## All Configuration Options

| Category | Option | Default | Description |
|----------|--------|---------|-------------|
| **Dock Dimensions** |
| | `leftDockWidth` | 250 | Initial width of left sidebar |
| | `rightDockWidth` | 250 | Initial width of right sidebar |
| | `minDockWidth` | 150 | Minimum dock width when resizing |
| | `maxDockWidth` | 1000 | Maximum dock width when resizing |
| **Widget Dimensions** |
| | `widgetHeight` | 200 | Default height for new widgets |
| | `titleHeight` | 25 | Height of widget title bars |
| | `minWidgetHeight` | 50 | Minimum widget height when resizing |
| | `minWidgetWidth` | 50 | Minimum width for side-by-side widgets |
| | `minFloatingWidth` | 100 | Minimum width for floating widgets |
| **Layout** |
| | `dockSplitterWidth` | 4 | Width of dock edge splitters (resize handles) |
| | `separatorHeight` | 2 | Height of horizontal separators (header/prompt) |
| | `widgetSplitterHeight` | 2 | Height of between-widget splitters (vertical resize) |
| | `widgetSplitterWidth` | 2 | Width of between-widget splitters (horizontal resize) |
| | `resizeBorderWidth` | 2 | Width of floating widget resize handles |
| | `headerHeight` | 30 | Height of top header bar |
| | `promptBarHeight` | 30 | Height of bottom prompt bar |
| | `minPromptBarHeight` | 20 | Minimum prompt bar height when resizing |
| | `widgetMargin` | 2 | Margin around widgets in docks |
| **Tabs** |
| | `tabBarHeight` | 22 | Height of tab button bar |
| | `tabPadding` | 5 | Horizontal padding inside tab buttons |
| **Menus** |
| | `menuItemHeight` | 28 | Height of dropdown menu items |
| | `menuPadding` | 8 | Vertical padding inside dropdown menus |
| | `menuPaddingLeft` | 10 | Left padding for menu item text |
| | `headerButtonWidth` | 80 | Width of header menu buttons |
| | `menuWidth` | 150 | Width of dropdown menus |
| | `menuOverlap` | 4 | Overlap between menu and header button border |
| **Margins** |
| | `contentPaddingLeft` | 5 | Left padding inside widget content area |
| | `contentPaddingTop` | 5 | Top padding inside widget content area |
| | `promptBarTopPadding` | 2 | Top padding inside prompt bar |
| | `floatingStartX` | 100 | Default X position for new floating widgets |
| | `floatingStartY` | 100 | Default Y position for new floating widgets |
| **Drag Behavior** |
| | `dragThreshold` | 5 | Pixels before click becomes drag |
| | `dockDropBuffer` | 200 | Detection area beyond dock bounds |
| | `snapThreshold` | 15 | Distance for height snap between widgets |
| | `sideBySideOffset` | 20 | Offset to trigger side-by-side docking |
| | `verticalInsertZone` | 0.1 | Top/bottom fraction of row for vertical insert |
| | `sideBySideZone` | 0.2 | Top/bottom fraction that disallows side-by-side |
| **Colors: Backgrounds** |
| | `sidebarBackground` | rgb(26,24,21) | Sidebar background color |
| | `widgetBackground` | rgb(30,30,30) | Widget content background (CSS) |
| | `widgetBackgroundRGB` | {30,30,30} | Widget content background (RGB table) |
| | `widgetForegroundRGB` | {200,200,200} | Widget text color (RGB table) |
| | `headerBackground` | rgb(38,38,38) | Header/title bar background |
| | `menuBackground` | rgb(50,48,45) | Dropdown menu background |
| **Colors: Accents** |
| | `splitterColor` | rgb(57,53,49) | Splitter/border color |
| | `splitterHoverColor` | rgb(106,91,58) | Splitter hover color |
| | `dropIndicatorColor` | rgb(106,91,58) | Drop target indicator color |
| | `resizeBorderColor` | rgb(57,53,49) | Floating widget resize handle color |
| | `checkboxColor` | rgb(140,120,80) | Menu checkbox color |
| **Colors: Text** |
| | `headerTextColor` | 140,120,80 | Title/header text color (R,G,B) |
| | `menuTextColor` | 230,221,202 | Menu item text color |
| | `menuHighlightColor` | 196,169,106 | Menu item hover text color |
| | `tabActiveTextColor` | 196,169,106 | Active tab text color |
| | `tabInactiveTextColor` | 140,120,80 | Inactive tab text color |
| **Colors: Tab Backgrounds** |
| | `tabActiveBackground` | rgb(50,48,45) | Active tab background |
| | `tabInactiveBackground` | rgb(38,38,38) | Inactive tab background |
| **Typography** |
| | `fontFamily` | JetBrains Mono NL | Default font family |
| | `fontSize` | 11 | Default font size |
| **Menu Items** |
| | `layoutMenuItems` | (table) | Items in the Layout dropdown menu |
