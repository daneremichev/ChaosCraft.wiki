# Crafting Loop

`CraftingService.run()` is the main automation loop.

1. Sleeps 3s (so the user can switch to the game), then focuses the game window.
2. Repeats until a stop condition:
   - Poll the global stop hotkey (**F9**) each iteration.
   - If the game loses focus, release Shift and wait (failsafe).
   - **Setup** (once): hold Shift, right-click the stash region, humanized delays.
   - **Micro-breaks**: random 0.5–2s pauses every 10–15s.
   - **Attempt**: left-click the item region, increment the attempt counter, check the orb
     limit, `Ctrl+C` the item, read the clipboard, parse it.
   - `decide_stop(...)` returns a stop reason or `None`.
3. Always releases Shift in a `finally` block.

## Stop conditions (priority)

1. User stop (F9 hotkey).
2. Out of currency (orb limit reached).
3. Target affix found.

## Failure handling

- A clipboard read that returns unchanged text increments a failure counter; 10 in a row
  triggers stuck-detection and aborts with an error.
- Read/parse errors are logged and the loop continues.

See [[Affix Matching]] and [[Item Parsing]] for the matching/parsing details, and
[[Humanization]] for the timing behavior.
