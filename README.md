# Heralds of Ruin – 8th Edition

New Recruit / BattleScribe-compatible data for Heralds of Ruin 8th Edition.

## Add to New Recruit

1. Open **Add or Remove games**.
2. Choose **Add from GitHub**.
3. Enter this repository: `pheasant-peasant/Heralds-of-ruin-8th-edition-private`.
4. Add **Heralds of Ruin 8th Edition**, then select the **Corsairs** catalogue.

The `.gst` game-system file and `.cat` faction catalogue are in the repository root, as expected by New Recruit's GitHub importer.

## Corsairs – initial implementation

Based on the supplied *Corsairs 9.2.2* opus (23 pages).

Army construction exposes separate categories for:
- Coterie (one choice)
- Philosophy (one choice)
- Leader (one model)
- Core (1–20 models)
- Special (0–5 models)

The catalogue includes all six Leader variants, the five Core unit types and their Felarch variants, and all three Special entries, with points and the nine characteristics M, WS, BS, S, T, W, A, Ld and Sv.

### Files

- `Heralds of Ruin.gst` – game-system definition and stat profile.
- `Corsairs.cat` – New Recruit/BattleScribe catalogue.
- `corsairs.json` – normalized faction source data for validation and future tooling.

### Current scope and known limitations

- Equipment is represented as default loadout in the JSON source only; selectable wargear and wargear costs are intentionally deferred.
- Unit-specific caps (Skyreaver, Cloud Dancer, Balestrike) and the Wasp's two-Special-slot cost are documented in the JSON source but are not yet enforced as roster validation constraints.
- Coterie and Philosophy choices are separated into their own selection categories.
- The opus refers to *Imperial Armour Index: Xenos* for rules and profiles not reproduced in the opus. Those external rules are not duplicated here.
- This is the first importable data iteration. Please validate it in New Recruit; importer-specific adjustments may be needed.
