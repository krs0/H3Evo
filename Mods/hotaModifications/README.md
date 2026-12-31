# Modifications to HotA

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

- Mod id: `h3evo.hotamodifications`
- Depends on: `hota.mapobjects`, `hota.neutralcreatures`, `tides-of-war.alternative-creatures`

## Warehouses
File: `content/config/warehousesWithRandomQuantities.json`

| Type | H3Evo | HotA |
|---|---|---|
| `woodWarehouse`, `oreWarehouse` | 7-14 | 10 |
| `mercuryWarehouse`, `sulfurWarehouse`, `crystalWarehouse`, `gemsWarehouse` | 5-9 | 6 |

They reset every week (`resetParameters`), including the amount.

## Experimental Shop
File: `content/config/experimentalShop.json`. The reward is `mdtDrakeGolem` instead of `giant`. The guards and amounts are the same as in HotA:

| Chance | Guards | Reward |
|---|---|---|
| 0-30 | 5 stacks of 4 `steelGolem` | 1 |
| 30-60 | 5 stacks of 8 `steelGolem` | 2 |
| 60-90 | 5 stacks of 12 `steelGolem` | 3 |
| 90-100 | 5 stacks of 16 `steelGolem` | 4 |

At most 3 shops appear in a zone on random maps.

## Heroes
File: `content/config/heroesChanges.json`

| Army | Heroes |
|---|---|
| 14-20 `pikeman` + 5-7 `archer` + 4-5 `griffin` | `hota.heroes:beatrice` |
| 16-22 `centaur` + 4-6 `dwarf` + 3-4 `woodElf` | `hota.interference:giselle` |

## Creatures
File: `content/config/creaturesChanges.json`. The Leprechaun has 190 fight value and 190 AI value, the same as in HotA.
