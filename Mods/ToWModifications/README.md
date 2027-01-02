# Modifications to ToW

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

Balance changes to the creatures of Tides of War. Only its alternative and neutral creatures are used.

- Mod id: `h3evo.towmodifications`
- Depends on: `tides-of-war`, `tides-of-war.alternative-creatures`, `tides-of-war.neutral-creatures`

*Before* is the last value set by the game or by a mod that loads earlier. A new `requires` replaces the whole list of requirements. Abilities that are not listed stay as in ToW.

## Creatures
File: `content/config/creaturesChanges.json`

| Entity | Field | H3Evo | Before | Source |
|---|---|---|---|---|
| `tides-of-war.alternative-creatures:mdtTemplar` | `growth` | `1` | `2` | ToW |
| `tides-of-war.alternative-creatures:mdtPaladin` | `growth` | `1` | `2` | ToW |
| `tides-of-war.alternative-creatures:mdtDrakeGolem` | `cost.gold` | `2500` | `2000` | ToW |
| `tides-of-war.alternative-creatures:mdtDragonGolem` | `cost.gold` | `5000` | `4000` | ToW |
| `tides-of-war.alternative-creatures:mdtDragonGolem` | `speed` | `12` | `15` | ToW |
| `tides-of-war.alternative-creatures:mdtQuetzalcouatl` | `speed` | `12` | `14` | ToW |
| `tides-of-war.alternative-creatures:mdtQuetzalcouatl` | `aiValue` | `2050` | `1829` | ToW |
| `tides-of-war.alternative-creatures:mdtTriton` | `cost.gold` | `250` | `230` | ToW |
| `tides-of-war.alternative-creatures:mdtTriton` | `damage.min` | `3` | `2` | ToW |
| `tides-of-war.alternative-creatures:mdtTriton` | `damage.max` | `6` | `5` | ToW |
| `tides-of-war.alternative-creatures:mdtAbyssalTriton` | `cost.gold` | `350` | `275` | ToW |
| `tides-of-war.alternative-creatures:mdtAbyssalTriton` | `damage.min` | `3` | `4` | ToW |
| `tides-of-war.alternative-creatures:mdtAbyssalTriton` | `damage.max` | `7` | `5` | ToW |

Abilities:

| Creature | Ability | H3Evo | Before |
|---|---|---|---|
| `mdtTemplar` | `castsDestroyUndead` | `OPENING_BATTLE_SPELL`, `spell.destroyUndead` | `SPELLCASTER`, `destroyUndead`, 1 cast |
| `mdtTemplar` | `destroyPower` | 50 | 30 |
| `mdtPaladin` | `castsDestroyUndead` | `OPENING_BATTLE_SPELL`, `spell.destroyUndead` | `SPELLCASTER`, `holyPunishment` |
| `mdtPaladin` | `castsPrayer` | `SPELLCASTER`, 2 casts | `OPENING_BATTLE_SPELL` |
| `mdtPaladin` | `castLength` | 5 | not set |
| `mdtTemplar`, `mdtPaladin` | `raisesMorale` | `MORALE` +1 for the hero, stacking group `Angels` | not set |
| `mdtDrakeGolem` | `magicResistance` | `SPELL_DAMAGE_REDUCTION` 25 | `MAGIC_RESISTANCE` 20 |
| `mdtDragonGolem` | `magicResistance` | `SPELL_DAMAGE_REDUCTION` 50 | `MAGIC_RESISTANCE` 40 |
| `mdtIllithid` | `castsHypnotize`, `castsCount`, `spellpower` | 2 (Advanced), 1, 100 | 1 (Basic), 3, 80 |
| `mdtAlhoon` | `castsHypnotize`, `castsCount`, `spellpower` | 2 (Advanced), 2, 100 | 1 (Basic), 5, 160 |

`tides-of-war.neutral-creatures:mdtDemilich` is already disabled (`special`) in ToW.

## Spells
File: `content/config/spellsChanges.json`. Trawl (`mdtTrawl`) lasts 1 round instead of 3.

## Buildings
File: `content/config/factionsChanges.json`

| Entity | Field | H3Evo | Before | Source |
|---|---|---|---|---|
| `core:castle` | `dwellingUpLvl7B.cost.gold` | `10000` | `5000` | ToW |
| `core:castle` | `dwellingUpLvl7B.cost.gems` | `10` | `5` | ToW |
| `core:tower` | `dwellingLvl7B.requires` | `["allOf", ["dwellingLvl3"], ["dwellingLvl4"], ["blacksmith"], ["noneOf", ["dwellingLvl7"]]]` | `["allOf", ["dwellingLvl3"], ["blacksmith"], ["noneOf", ["dwellingLvl7"]]]` | ToW |
| `core:dungeon` | `dwellingLvl5B.cost.gold` | `3000` | `1000` | ToW |
