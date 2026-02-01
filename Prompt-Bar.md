# Prompt Bar

The prompt bar at the bottom of the screen displays your MUD's prompt with colors preserved. Drag the separator line above the prompt bar to resize it vertically. MDW includes a trigger (`MDW_PromptCapture`) that automatically captures prompts.

## Prompt Bar API

```lua
-- Capture current line and display in prompt bar (call from a trigger)
mdw.capturePrompt()           -- Captures line, displays in bar, deletes from main window
mdw.capturePrompt(false)      -- Same, but keeps line in main window

-- Set prompt bar text directly
mdw.setPrompt("<255,200,100>HP: 100")    -- decho format (RGB)
mdw.setPromptCecho("<green>HP: <white>100")  -- cecho format (named colors)

-- Clear the prompt bar
mdw.clearPrompt()
```

## Custom Prompt Trigger

If the default trigger doesn't work with your MUD, create your own:

1. Disable the `MDW_PromptCapture` trigger
2. Create a new trigger matching your MUD's prompt pattern
3. In the trigger script, call `mdw.capturePrompt()`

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
