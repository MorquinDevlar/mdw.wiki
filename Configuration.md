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

-- Theme
mdw.config.theme = "emerald"  -- gold, fantasy, emerald, sapphire, ruby, slate, violet, copper

-- Colors (RGB tuples, theme-aware)
mdw.config.colors.sidebar = { 26, 24, 21 }
mdw.config.colors.headerText = { 184, 134, 11 }

-- Typography
mdw.config.fontFamily = "JetBrains Mono NL"
mdw.config.contentFontSize = 11

-- Rebuild styles after changing colors
mdw.buildStyles()
```

## Color System

Colors are defined as RGB tuples in `mdw.config.colors`. CSS and decho values are derived automatically by `mdw.buildStyles()`. When customizing colors, modify the tuples rather than derived CSS strings.

Themes override specific color keys from `mdw.config.colors`. The default "gold" theme uses the base colors as-is. Changing `mdw.config.theme` and calling `mdw.buildStyles()` applies a different theme.

Available themes: **gold** (default), **fantasy**, **emerald**, **sapphire**, **ruby**, **slate**, **violet**, **copper**.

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
| | `dockGap` | 5 | Gap between sidebars/bottom bar and main window (px) |
| | `dockSplitterWidth` | 4 | Width of dock edge splitters (resize handles) |
| | `separatorHeight` | 2 | Height of horizontal separators (header/prompt) |
| | `dropIndicatorHeight` | 2 | Height of drop target indicators |
| | `widgetSplitterHeight` | 2 | Height of between-widget splitters (vertical resize) |
| | `widgetSplitterWidth` | 2 | Width of between-widget splitters (horizontal resize) |
| | `resizeBorderWidth` | 2 | Visual width of floating widget resize borders |
| | `resizeHitWidth` | 8 | Click target width for resize borders |
| | `resizeCornerSize` | 10 | How far corner grab zones extend along each adjacent edge |
| | `resizeHandleHitPad` | 4 | Extra hit area above bottom resize handle (px) |
| | `headerHeight` | 30 | Height of top header bar |
| | `promptBarHeight` | 30 | Height of bottom prompt bar |
| | `minPromptBarHeight` | 25 | Minimum prompt bar height when resizing |
| | `widgetMargin` | 2 | Margin around widgets in docks |
| **Tabs** |
| | `tabBarHeight` | 22 | Height of tab button bar |
| | `tabPadding` | 5 | Horizontal padding inside tab buttons |
| **Menus** |
| | `menuItemHeight` | 28 | Height of dropdown menu items |
| | `menuPadding` | 8 | Vertical padding inside dropdown menus |
| | `menuPaddingLeft` | 10 | Left padding for menu items (px) |
| | `headerButtonPadding` | 12 | Right-side padding for header menu buttons |
| | `menuWidth` | 150 | Width of Sidebars and Widgets dropdown menus |
| | `layoutMenuWidth` | 250 | Width of Font Size dropdown menu |
| | `themeMenuWidth` | 120 | Width of Theme dropdown menu |
| | `menuOverlap` | 4 | Overlap between menu and header button border |
| **Margins** |
| | `contentPaddingLeft` | 5 | Left padding inside widget content area |
| | `contentPaddingTop` | 5 | Top padding inside widget content area |
| | `promptBarTopPadding` | 5 | Top padding inside prompt bar |
| | `floatingStartX` | 100 | Default X position for new floating widgets |
| | `floatingStartY` | 100 | Default Y position for new floating widgets |
| **Drag Behavior** |
| | `dragThreshold` | 5 | Pixels before click becomes drag |
| | `dockDropBuffer` | 200 | Detection area beyond dock bounds |
| | `snapThreshold` | 15 | Distance for height snap between widgets |
| | `sideBySideOffset` | 20 | Offset to trigger side-by-side docking |
| | `verticalInsertZone` | 0.1 | Top/bottom fraction of row for vertical insert |
| | `sideBySideZone` | 0.2 | Top/bottom fraction that disallows side-by-side |
| **Theme** |
| | `theme` | "gold" | Active color theme name |
| **Colors** (RGB tuples in `mdw.config.colors`) |
| | `colors.sidebar` | {26, 24, 21} | Sidebar background |
| | `colors.widgetBackground` | {30, 30, 30} | Widget content background |
| | `colors.widgetForeground` | {200, 200, 200} | Widget text color |
| | `colors.headerBackground` | {38, 38, 38} | Header/title bar background |
| | `colors.menuBackground` | {51, 51, 51} | Dropdown menu background |
| | `colors.menuBorder` | {85, 85, 85} | Menu border color |
| | `colors.controlBackground` | {40, 38, 35} | Font size menu +/- button background |
| | `colors.controlBorder` | {70, 65, 58} | Font size menu +/- button border |
| | `colors.controlHover` | {60, 56, 50} | Font size menu +/- button hover |
| | `colors.splitter` | {57, 53, 49} | Splitter/border color |
| | `colors.splitterHover` | {184, 134, 11} | Splitter hover color |
| | `colors.accent` | {184, 134, 11} | Accent color (drop indicators, highlights) |
| | `colors.accentDim` | {218, 165, 32} | Dimmed accent color |
| | `colors.tabActive` | {58, 52, 38} | Active tab background |
| | `colors.tabInactive` | {38, 38, 38} | Inactive tab background |
| | `colors.headerText` | {184, 134, 11} | Title/header text color |
| | `colors.menuText` | {250, 235, 215} | Menu item text color |
| | `colors.menuHighlight` | {189, 183, 107} | Menu item hover text color |
| | `colors.tabActiveText` | {189, 183, 107} | Active tab text color |
| | `colors.tabInactiveText` | {184, 134, 11} | Inactive tab text color |
| | `colors.dockHighlight` | {184, 134, 11} | Dock highlight when dragging (0.4 alpha) |
| **Typography** |
| | `fontFamily` | JetBrains Mono NL | Default font family |
| | `contentFontSize` | 11 | Base font size for widget content |
| | `mainFontSize` | 11 | Main Mudlet console font size |
| | `promptFontAdjust` | 0 | Prompt bar offset from contentFontSize |
| | `headerMenuFontSize` | 12 | Font size for header buttons and dropdown menus |
| | `tabFontSize` | 11 | Font size for tab buttons |
| | `widgetHeaderFontSize` | 12 | Font size for widget title bars |
| **Title Bar Buttons** |
| | `titleButtonSize` | 12 | Width/height of icon buttons (fill, lock) |
| | `titleButtonPadding` | 5 | Padding from left edge for fill/lock buttons |
| | `titleButtonGap` | 4 | Gap between fill and lock buttons |
| | `closeButtonPadding` | 4 | Padding from right edge for close button |
| **Buffering** |
| | `maxEchoBuffer` | 50 | Maximum echo buffer lines for widget reflow |
| **Sidebars Menu** |
| | `sidebarsMenuItems` | (table) | Items in the Sidebars dropdown menu |
