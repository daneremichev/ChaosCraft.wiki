# Item Parsing

`parse_item_text()` turns the text copied from a PoE2 item (`Ctrl+C`) into an `Item` model.

## Steps

1. Reject text without a `Rarity:` header.
2. Split on the `--------` separators into header + sections.
3. From the header: `rarity`, `item_class`, item `name`, `base_type`.
4. Scan sections for `Item Level:` and defence stats (`Armour:`, `Evasion Rating:`,
   `Energy Shield:`) → defence components (`str`/`dex`/`int`).
5. Walk modifier marker lines (`{ Prefix Modifier "..." ... }`) to collect explicit vs
   fractured affixes. `Fractured Item`, `Corrupted`, `Mirrored`, and rune lines are skipped.

## Notes

- `item_class_to_tag()` maps plural class names to internal tags (e.g. "Body Armours" →
  `body_armour`, "Quarterstaves" → `warstaff`); one/two-hand weapon variants collapse to one
  tag (`sword`, `axe`, `mace`).
- Item level is in `Item Level: N` (distinct from `Requires: Level N`).
- If a Rare/Magic item yields no affixes, parsing raises — the user must enable
  "Show Advanced Item Description" in the game.

See [[Affix Matching]] for how the parsed affixes are matched.
