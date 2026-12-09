# Humanization

The bot tries to look like a human so it is less detectable and less likely to trip anti-cheat.

## Techniques

- **Lognormal delays** — most pauses cluster near a median (~150ms) with occasional long
  "thinking" pauses (clamped to 50ms–1.5s).
- **Bezier mouse movement** — the cursor moves along a curve with random duration instead of
  teleporting.
- **Random click points** — clicks land at a random point inside a region.
- **Micro-breaks** — the crafting loop pauses 0.5–2s every 10–15s.
- **Failsafe** — if the game loses focus, Shift is released and setup restarts.

## Planned

More humanization is on the roadmap: mouse jitter, extra hesitation, varied pause lengths.
