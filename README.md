# Heralds of Ruin – 8th Edition

New Recruit / BattleScribe-compatible data for Heralds of Ruin 8th Edition.

## Corsairs

Initial faction implementation based on the supplied *Corsairs 9.2.2* opus (23 pages). This first iteration covers faction structure, Coteries, Philosophies, unit selections, points and unit stat profiles. Wargear selection and its costs are intentionally deferred.

### Data layout

- `data/corsairs/corsairs.catalogue` – Corsairs catalogue and unit profiles.
- `data/corsairs/corsairs.json` – normalized source data for validation and future tooling.
- `data/heralds-of-ruin.gst` – game-system definition.

### Army construction

Select faction and points limit, then choose one Coterie, one Philosophy, one Team Leader, 1–20 Core models and 0–5 Special models. Unit-specific caps are represented in the catalogue where supported.

### Important scope notes

- Equipment is shown as each unit's default loadout only; no selectable wargear or wargear costs are implemented yet.
- The opus refers to *Imperial Armour Index: Xenos* for rules and profiles not reproduced in the opus. Those external rules are not duplicated here.
- This is an initial data implementation; validate the catalogue in New Recruit and report any importer-specific schema adjustments.
