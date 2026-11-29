# Crucible

Brings back the **Crucible (3.21)** league as a selectable league (`Crucible`) with Weapon Passive Skill Trees, in-zone Crucible Forges, Magmatic Ore, Igneous/Crystalline Geodes, Primeval/Primordial Remnants, and the Forge of the Titans.

## Features

- **Crucible League**: Adds the `Crucible` league alongside standard leagues (without affecting Standard or other leagues).
- **Weapon Passive Skill Trees**: 5-column branching triangular trees on weapons, shields, and special Crucible uniques, serialized natively via the `Mods` component bit-7 record (`GameEvents.ItemModsWire`) and persisted in `Item.ContentData["crucible.tree"]`.
  - Allocated nodes apply local/global stats, weapon tooltip DPS, level/attribute requirements, granted skills/supports, Heist magnitude scaling (`GameEvents.ItemExtraMods`), and granted passive tree notables/keystones (`GameEvents.GrantedPassives`).
  - Orb of Scouring unallocates the deepest allocated node (`C→S 0x0116`), refunding back to the prior column's bar threshold.
  - Sell-bonus nodes (`SellBonus` `Type = 2`) award bonus currency, Geodes, Magmatic Ore, or specific Uniques when sold to vendors (`GameEvents.VendorRecipe`).
  - Trees survive reforges such as Ancient Orb (`GameEvents.CurrencyCrafted`) when the result can still carry a tree.
- **In-Zone Crucible Forges**: Areas roll `Crucible` rooms (`map_crucible_league`) with `CrucibleDevice`, fissure arms, molten pools, stasis-frozen monsters (`crucible_frozen`), tier merging, breakout combat, completion VFX (`CrucibleCompletePlayer` / `CrucibleCompletePlayerLevelUp`), and XP progression on completion.
- **Native Forge Popup Restoration (LECE 1.2.3+ optional client plugin)**: When running with LocalExile Client Extender (LECE), `crucible.Client.dll` restores the full 3.21 Crucible Forge popup on 3.29.3c/d without altering vanilla clients:
  - Weapon selector page (equipped weapon sets, unique Crucible helmet, and the Page 0 `MainInventory` slot) and Back button.
  - Interactive passive-tree branch picker and native popup click-and-hold channelling (no action-bar `crucible_channel` slot clutter).
  - Live potential-XP preview bar and node fill glow while channelling.
  - Inventory item highlight on reveal/node allocation (`CrucibleRulesListener::OnCompleted`).
  - KB/M Orb of Scouring node unallocation directly inside the Forge popup (`C→S 0x0116` confirmation dialog).
  - Vanilla clients without LECE continue to work seamlessly via automatic target selection and action-bar `crucible_channel`.
- **Magmatic Ore**: Applies stored Crucible XP directly to eligible items (`GameEvents.CurrencyUse`), including Hinekora's Lock foresight previews.
- **Geodes & Forge of the Titans**: Right-click `Igneous Geode` / `Crystalline Geode` to roll `Primeval Remnant` / `Primordial Remnant`, open normal or Uber Forge of the Titans in the Map Device, fight Crucible monster packs, and combine two weapon/shield trees at the Combining Bench (`C→S 0x0299` → `S→C 0x029a`).

## Settings

Configured via `settings.json`:

- `experienceMultiplier` (default `1`): Multiplier applied to Crucible weapon tree experience awarded on Forge completion.
- `geodeDropRate` (default `1`): Multiplier applied to Igneous/Crystalline Geode drop chance from completed map Forges.

## Compatibility

Requires LocalExile `0.7.1-beta` or later (includes the generic modding item hooks from `#1718`: `ItemModsWire`, `ItemExtraMods`, `GrantedPassives`, `CurrencyUse`, `CurrencyCrafted`).

Because this mod adds the `Crucible` league, installing, enabling, or disabling it requires restarting the LocalExile servers.
