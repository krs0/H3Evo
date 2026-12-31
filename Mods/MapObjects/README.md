# H3Evo Map Objects

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

Three new objects for the adventure map. Each one is a submod of `h3evo.mapobjects`.

![Demon Domain and lamp](Screenshots/Map%20Objects.png)

| Object | Mod id | Terrain | Value | Rarity | Limit per zone |
|---|---|---|---|---|---|
| Cursed Lamp | `h3evo.mapobjects.cursedlamp` | lava | 5000 | 200 | 1 |
| Mirage Lamp | `h3evo.mapobjects.miragelamp` | sand | 5000 | 200 | 1 |
| Demon Domain | `h3evo.mapobjects.demondomain` | lava, sand, asphalt | 4000 | 80 | 3 |

*Value*, *rarity* and *limit* are the `rmg` settings for random maps.

## Lamps
Both lamps use the picture and sound of the Ancient Lamp from HotA (`hota/ancientLamp/avtglam`), so they depend on `hota.mapobjects`. The object is removed after the hero buys the creatures.

Cursed Lamp:

| Chance | Creatures | Gold |
|---|---|---|
| 0-33 | 1 `efreetSultan` | 1100 |
| 33-66 | 2 `efreetSultan` | 2200 |
| 66-100 | 3 `efreetSultan` | 3300 |

Mirage Lamp:

| Chance | Creatures | Gold |
|---|---|---|
| 0-15 | 4 `masterGenie` | 2400 |
| 15-30 | 5 `masterGenie` | 3000 |
| 30-45 | 6 `masterGenie` | 3600 |
| 45-50 | 7 `masterGenie` | 4200 |
| 50-67 | 1 `efreetSultan` | 1100 |
| 67-83 | 2 `efreetSultan` | 2200 |
| 83-100 | 3 `efreetSultan` | 3300 |

`mirageLamp.json` also moves the other lamps away from sand: `hota.mapobjects:ancientLamp` appears only on snow, and the Cursed Lamp only on lava. Without the Mirage Lamp, the Cursed Lamp appears on lava and sand.

## Demon Domain
A creature bank with its own picture, `content/sprites/demonDomain.def`. It depends on `asphalt-terrain`.

| Chance | Guards | Reward |
|---|---|---|
| 0-30 | 5 `pitFiend`, 7 `demon`, 7 `demon`, 5 `pitFiend`, 10 `hellHound` | 4 `efreet` |
| 30-60 | 7 `pitFiend`, 10 `hornedDemon`, 10 `hornedDemon`, 7 `pitFiend`, 14 `hellHound` | 6 `efreet` |
| 60-90 | 10 `pitLord`, 15 `hornedDemon`, 15 `hornedDemon`, 10 `pitLord`, 20 `cerberus` | 8 `efreet` |
| 90-100 | 14 `pitLord`, 20 `hornedDemon`, 20 `hornedDemon`, 14 `pitLord`, 28 `cerberus` | 10 `efreet` |

The two stacks of `demon` have a 50% chance to be upgraded.

Based on the PvP mod by Wnukos. Graphics by Andruids.
