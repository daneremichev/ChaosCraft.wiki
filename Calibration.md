# Calibration

Before crafting, the user calibrates two game cells: the **currency (Orb)** cell and the
**item** cell.

## Flow

1. Click **Orb** or **Item** → a red square overlay follows the cursor.
2. Position it over the cell.
3. **Mouse wheel** resizes (2px steps), **middle-click** confirms, **right-click** cancels.

On confirm, the cell coordinates/size are stored and the button turns green with a ✓. For the
item cell, confirm also triggers **auto-detect**: the bot hovers the cell, `Ctrl+C`s the item,
and parses rarity/class/level to pre-fill the base type and filter affixes.

## Why middle-click confirms

Left-click was the original confirm button, but the click "leaked" through into the game after
the overlay closed and picked up the item/orb under the cursor. Middle-click is not bound to
item pickup in PoE2, so it is the safe confirm button.

## Cancel

Right-click cancels calibration and restores the previously calibrated state (if any).
