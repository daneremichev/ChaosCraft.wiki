# ChaosCraft

Automation for crafting in **Path of Exile 2** via chaos slam.

> ⚠️ **English client required.** The affix database and item parser only work with the
> English text of Path of Exile 2. Switch the game to English before using the app.

ChaosCraft calibrates two on-screen cells (the currency slot and the item), then repeatedly
applies an orb, copies the resulting item, and stops when a target affix appears (or the orb
limit is reached).

## Quick start

1. Run `ChaosCraft.exe` (Windows x64).
2. Click **Orb** and drag/resize the red square over the currency cell (scroll to resize,
   **middle-click** to confirm, **right-click** to cancel).
3. Click **Item** and do the same for the item cell — this auto-detects the item's class,
   level and defence type.
4. Pick a **Base Type** and one or more **Target Affixes** (the `+` button adds targets).
5. Set the **Orbs Limit**.
6. Click **Start** and switch to the game. The bot stops when a target affix is found, the
   orb limit is hit, or you press **F9**.

## Pages

- [[Architecture]] — how the code is layered.
- [[Crafting Loop]] — the main automation loop.
- [[Affix Matching]] — how target affixes are matched.
- [[Item Parsing]] — how a copied item is parsed.
- [[Calibration]] — cell calibration and auto-detect.
- [[Humanization]] — anti-detection techniques.
- [[UI Theming]] — the OpenCode-style dark theme.
- [[Packaging]] — building the exe.
- [[Release Process]] — CI and releases.

## Requirements

- Windows x64
- Path of Exile 2 (windowed/borderless, English client)
