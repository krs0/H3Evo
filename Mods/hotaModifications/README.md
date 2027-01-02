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
File: `content/config/experimentalShop.json`. The reward is `mdtDrakeGolem` instead of `giant`. The guards and amounts are the same as in HotA, the chances are not (see [Creature banks](#creature-banks)):

| Chance | Guards | Reward |
|---|---|---|
| 0-15 | 5 stacks of 4 `steelGolem` | 1 |
| 15-50 | 5 stacks of 8 `steelGolem` | 2 |
| 50-85 | 5 stacks of 12 `steelGolem` | 3 |
| 85-100 | 5 stacks of 16 `steelGolem` | 4 |

At most 3 shops appear in a zone on random maps.

## Creature banks
File: `content/config/creatureBanksChances.json`. Only the chance of each size changes, guards and rewards are the same:

| Size | H3Evo | Before |
|---|---|---|
| 1 (smallest) | 15% | 30% |
| 2 | 35% | 30% |
| 3 | 35% | 30% |
| 4 (biggest) | 15% | 10% |

Banks: `experimentalShop`, `redTower`, `wolfRaiderPicket`.

## Heroes
File: `content/config/heroesChanges.json`

| Army | Heroes |
|---|---|
| 14-20 `pikeman` + 5-7 `archer` + 4-5 `griffin` | `hota.heroes:beatrice` |
| 16-22 `centaur` + 4-6 `dwarf` + 3-4 `woodElf` | `hota.interference:giselle` |
