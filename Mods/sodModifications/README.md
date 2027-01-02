# Modifications to SoD

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

Balance changes to the original factions, heroes, creatures and artifacts.

- Mod id: `h3evo.sodmodifications`
- Depends on: `hota.gamebalance`, `tides-of-war.alternative-creatures`
- Loads after the HotA balance submods (`softDepends`), so its values win

*Before* is the last value set by the game or by a mod that loads earlier. A new `requires` replaces the whole list of requirements. Values that are the same as in HotA or H3 are not set.

## Buildings
File: `content/config/buildingsChanges.json`. Prices are merged per resource: a resource that is not listed keeps its old price.

| Entity | Field | H3Evo | Before | Source |
|---|---|---|---|---|
| `core:castle` | `dwellingLvl3.requires` | `["dwellingLvl1"]` | `["dwellingLvl4"]` | VCMI core |
| `core:rampart` | `dwellingLvl4.cost.crystal` | `5` | `10` | H3 |
| `core:rampart` | `dwellingLvl6.cost.gems` | `5` | `10` | H3 |
| `core:rampart` | `special1.cost.gold` | `1500` | `2000` | H3 |
| `core:rampart` | `special3.cost.gold` | `2000` | `5000` | H3 |
| `core:inferno` | `special3.cost.gold` | `5000` | `10000` | H3 |
| `core:necropolis` | `special2.cost.gold` | `1500` | `1000` | H3 |
| `core:necropolis` | `special3.cost.gold` | `1500` | `1000` | H3 |
| `core:tower` | `dwellingLvl4.cost.mercury` | `1` | `5` | H3 |
| `core:tower` | `dwellingLvl4.cost.gems` | `1` | `5` | H3 |
| `core:tower` | `dwellingLvl4.cost.crystal` | `1` | `5` | H3 |
| `core:tower` | `dwellingLvl4.cost.sulfur` | `1` | `5` | H3 |
| `core:dungeon` | `special2.cost.gold` | `2500` | `1000` | H3 |
| `core:dungeon` | `dwellingLvl5.cost.gold` | `3000` | `4000` | H3 |
| `core:dungeon` | `dwellingLvl5.cost.ore` | `5` | `10` | H3 |
| `core:dungeon` | `dwellingLvl5.cost.gems` | `5` | `10` | H3 |
| `core:dungeon` | `dwellingLvl6.cost.gold` | `4000` | `5000` | H3 |
| `core:stronghold` | `dwellingLvl4.cost.wood` | `10` | `20` | H3 |
| `core:stronghold` | `dwellingLvl6.cost.ore` | `10` | `20` | H3 |
| `core:fortress` | `dwellingUpLvl5.cost.gold` | `3000` | `2000` | H3 |
| `core:fortress` | `dwellingUpLvl5.requires` | `["allOf", ["marketplace"], ["dwellingLvl4"]]` | `["resourceSilo"]` | VCMI core |
| `core:conflux` | `dwellingUpLvl1.requires` | `["horde1"]` | `["allOf", ["mageGuild1"], ["horde1"]]` | HotA |
| `core:conflux` | `dwellingLvl7.cost.gold` | `10000` | `15000` | HotA |
| `core:conflux` | `dwellingLvl7.cost.mercury` | `10` | `20` | HotA |

The Skeleton Transformer (`special3`) also has a new description, which says that living Dragons, Hydras and Sea Serpents become Bone Dragons.

## Creatures
File: `content/config/creaturesChanges.json`.

| Entity | Field | H3Evo | Before | Source |
|---|---|---|---|---|
| `core:hellHound` | `growth` | `6` | `5` | H3 |
| `core:orcChieftain` | `damage` | `3-6` | `2-5` | H3 |
| `core:zealot` | `castsBless`, `casts`, `castLength` | Advanced `bless`, 1 cast, 3 rounds | not set | H3 |

## Heroes
Skills, in `content/config/heroesChanges.json`:

| Hero | H3Evo | Before |
|---|---|---|
| `core:synca` | Advanced `leadership` | Basic `leadership`, Basic `scholar` |

Hero class, in `content/config/heroClassesChanges.json`: `core:heretic` starts with 1 attack, 1 defense, 2 spell power and 2 knowledge. Only knowledge changed, it was 1.

Starting armies, in the `*HeroesChanges.json` files:

| Army | Heroes |
|---|---|
| 14-20 `pikeman` + 5-7 `archer` + 4-5 `griffin` | `core:orrin`, `core:sylvia`, `core:lordHaart`, `core:sorsha`, `core:tyris`, `core:adela`, `core:cuthbert`, `core:adelaide`, `core:ingham`, `core:sanya`, `core:loynis`, `core:caitlin` |
| 5-7 `archer` + 5-7 `archer` + 5-7 `archer` | `core:valeska` |
| 14-20 `pikeman` + 4-5 `griffin` + 4-5 `griffin` | `core:edric` |
| 14-20 `pikeman` + 1 `ballista` + 4-5 `griffin` | `core:christian` |
| 14-20 `pikeman` + 1 `firstAidTent` + 4-5 `griffin` | `core:rion` |
| 16-22 `centaur` + 5-7 `dwarf` + 3-4 `woodElf` | `core:aeris`, `core:alagar`, `core:clancy`, `core:coronius`, `core:elleshar`, `core:jenova`, `core:kyrre`, `core:malcom`, `core:melodia`, `core:mephala`, `core:ryland`, `core:thorgrim`, `core:uland` |
| 16-22 `centaur` + 1 `firstAidTent` + 3-4 `woodElf` | `core:gem` |
| 16-22 `centaur` + 3-4 `woodElf` + 3-4 `woodElf` | `core:ivor` |
| 18-24 `gnoll` + 5-7 `lizardman` + 4-5 `serpentFly` | `hota.heroes:kinkeria`, `core:adrienne`, `core:alkin`, `core:andra`, `core:broghild`, `core:merist`, `core:mirlanda`, `core:rosic`, `core:styg`, `core:tazar`, `core:tiva`, `core:voy` |
| 18-24 `gnoll` + 3-4 `basilisk` + 4-5 `serpentFly` | `core:bron` |
| 18-24 `gnoll` + 18-24 `gnoll` + 18-24 `gnoll` | `core:drakon` |
| 18-24 `gnoll` + 1 `ballista` + 4-5 `serpentFly` | `core:gerwulf` |
| 18-24 `gnoll` + 4-5 `serpentFly` + 4-5 `serpentFly` | `core:korbac` |
| 18-24 `gnoll` + 1 `firstAidTent` + 4-5 `serpentFly` | `core:verdish` |
| 5-7 `lizardman` + 5-7 `lizardman` + 5-7 `lizardman` | `core:wystan` |
| 15-25 `pixies` + 3-5 `waterElemental` + 3-4 `waterElemental` | `core:lacus`, `core:kalt` |
| 7-9 `stoneGargoyle` + 7-9 `stoneGargoyle` + 7-9 `stoneGargoyle` | `core:piquedram` |

The Inferno and Stronghold heroes, `core:fiur`, `core:ignissa`, `core:ufretin` and `core:straker` are not in the list. They keep the armies from `hota.gamebalance.startingsarmies`.

The [Poison Tent](../poisonTent/README.md) submod loads later and replaces the First Aid Tent of `core:verdish`.

## Artifacts
File: `content/config/artifactsChanges.json`

| Artifact | Class | Before |
|---|---|---|
| `core:bootsOfSpeed` | `MAJOR` | `MINOR` |
| `core:pendantOfSecondSight` | `MINOR` | `MAJOR` |

`core:recantersCloak` and `core:orbOfInhibition` are not set here, HotA bans them (`hota.gamebalance.artifacts.bannedartifacts`).

## Spells
File: `content/config/spellsChanges.json`. The descriptions are updated too.

| Spell | Field | H3Evo | Before |
|---|---|---|---|
| `core:fireball`, `core:frostRing`, `core:inferno` | `power` | 15 | 10 |
| `core:fireball` | `cost` (none / basic, advanced, expert) | 12 / 9 | 15 / 12 |

## Creature banks
File: `content/config/creatureBanksChances.json`. Only the chance of each size changes, guards and rewards are the same:

| Size | H3Evo | Before |
|---|---|---|
| 1 (smallest) | 15% | 30% |
| 2 | 35% | 30% |
| 3 | 35% | 30% |
| 4 (biggest) | 15% | 10% |

Banks: `cyclopsStockpile`, `dwarvenTreasury`, `griffinConservatory`, `impCache`, `medusaStore`, `nagaBank`, `dragonFlyHive`, `shipwreck`, `derelictShip`, `crypt`, `dragonUtopia`. The HotA banks are in [Modifications to HotA](../hotaModifications/README.md).

## Terrain
File: `content/config/terrainsChanges.json`. `core:lava` has `moveCost` 125 instead of 100.
