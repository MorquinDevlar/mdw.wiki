# Prompt Bar

The prompt bar at the bottom of the screen displays your MUD's prompt with colors preserved. Drag the separator line above the prompt bar to resize it vertically. MDW includes a trigger (`MDW_PromptCapture`) that automatically captures prompts.

## Prompt Bar API

```lua
-- Capture the current prompt and display it in the prompt bar (call from a trigger)
mdw.capturePrompt()            -- Capture, display in bar, delete from main window
mdw.capturePrompt(false)       -- Same, but keep the line in the main window
mdw.capturePrompt(true, 2)     -- Capture 2 lines (delete from main); see multi-line below

-- Set prompt bar text directly
mdw.setPrompt("<255,200,100>HP: 100")        -- decho format (RGB)
mdw.setPromptCecho("<green>HP: <white>100")  -- cecho format (named colors)

-- Clear the prompt bar
mdw.clearPrompt()
```

`mdw.capturePrompt(deleteFromMain, lineCount)` - `deleteFromMain` defaults to `true`; `lineCount` defaults to `mdw.config.promptLineCount`. Background colors are stripped so the bar's own background shows through.

## Multi-line Prompts

Mudlet's prompt trigger only fires on the final (GA) line of a prompt, so by default MDW captures just that one line. If your prompt spans multiple lines, use one of these config options:

- **`promptPattern`** (recommended, no GMCP needed): a Lua pattern matching the upper line(s) of your prompt. When set, MDW captures lines above the GA line only while they match the pattern, so another game's single-line prompt or a disabled extra line is never swallowed.

  ```lua
  mdw = mdw or {}
  mdw.gameConfig = mdw.gameConfig or {}
  mdw.gameConfig.promptPattern = "^HP:"
  ```

- **`promptLineCount`**: a blind fallback used only when `promptPattern` is nil. A value greater than 1 always grabs that many lines and can swallow a line above a shorter prompt, so prefer `promptPattern` unless your prompt is always exactly that many lines.

  ```lua
  mdw = mdw or {}
  mdw.gameConfig = mdw.gameConfig or {}
  mdw.gameConfig.promptLineCount = 2
  ```

## Custom Prompt Trigger

If the default trigger doesn't suit your MUD, drive the prompt bar yourself. Disable MDW's built-in trigger with `usePromptTrigger`:

```lua
mdw = mdw or {}
mdw.gameConfig = mdw.gameConfig or {}
mdw.gameConfig.usePromptTrigger = false
```

Then either:

1. Create your own trigger matching your MUD's prompt and call `mdw.capturePrompt()` from it, or
2. Set the bar directly from a script with `mdw.setPrompt()` / `mdw.setPromptCecho()`.

`usePromptTrigger` is applied at setup and whenever you change it through `mdw.configure()`.

## GMCP-Based Prompt

You can also build a custom prompt from GMCP data:

```lua
-- In a script handling gmcp.Char.Vitals event
local v = gmcp.Char.Vitals
mdw.setPromptCecho(string.format(
  "<green>HP:<white>%d/%d <blue>MP:<white>%d/%d",
  v.health, v.health_max, v.mana, v.mana_max
))
```
