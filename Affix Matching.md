# Affix Matching

Target affixes are matched against a copied item by **structural template** plus optional
**exact tier range**.

## Normalization

Affix text is normalized to a canonical shape before comparison:

- `[key|display]` → `display` (and `[key]` → `key`).
- `value(range)` and bare `(min-max)` and any numbers → `#`.
- Lowercased and whitespace-collapsed.

So RePoE's `+(15-18) to maximum Mana` and the in-game roll `+17(15-18) to maximum Mana` both
normalize to `+# to maximum mana`.

## Tier matching

If the target carries a tier range (e.g. `(15-18)`), the item's range must match **exactly** —
a `(15-18)` target stops only on that tier, not on `(12-14)`. Without a range, a structural
match is enough.

## Defence compatibility

Affixes are also filtered by defence type: an affix with defence tags (str/dex/int) only
rolls on an item whose defence components are a superset.

This is why the parser must not leak trailing `Corrupted`/`Mirrored` lines into the last
affix body — they would break the normalized comparison. See [[Item Parsing]].
