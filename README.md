# H3Evo
### VCMI based expansion for Heroes of Might and Magic 3

Scope of the project is to make an even better and rich in content Heroes III, based on VCMI engine, starting from the good ideas already present in HotA, WoG, Alternative Upgrades Mod or others.
As a general rule, the scope of the expansion is to improve on existing style and not to introduce radical changes.

The expansion will be built from self contained mods. Each individual change, will be a standalone, independent mod, that can be reused either by itself, or as a submod within other projects.
Where possible, existing mods will be reused.

The release will be done incrementally. Once a submod is ready and can be integrated with the rest, it will be added to the expansion.

Suggestions and help is more than welcome. There is a huge list of thigs to be done. See the Projects section for a full list of changes taken into consideration.

These starting ideas are mine or were gathered over the years from various sources. The main source of inspiration is player posts on: [heroescommunity.com forums](http://heroescommunity.com/forumdisplay.php3?FID=12)

## Player's manual

H3Evo is built on Horn of the Abyss (HotA). This page lists everything that H3Evo changes on top of it, with exact values. Only the ratings that the computer player uses to judge creatures are left out. They are in the detailed READMEs. In the tables, *Before* is the value from HotA, or from the mod that the creature or building comes from.

Each submod also has its own [detailed README](#submods-and-details) with ids and technical details for modders. More pictures and background are in the [wiki](https://github.com/krs0/H3Evo/wiki).

### Requirements
VCMI 1.8 and these mods: Horn of the Abyss, Tides of War, Heavenly Forge 2000, Wake of Gods (neutral creatures), Andruids' Expansion (Plague Tent) and Asphalt Terrain.

## General rules
- Neutral creatures never join for free. When they join for gold, only 50% of the stack joins.
- **Dimension Door:**
  - Once per day, or twice per day with Expert Air Magic. On XL maps with underground, and bigger ones, always twice per day.
  - Cannot be cast into the Fog of War
  - Shows when the target has the wrong terrain type (water or land). Trying it anyway costs no mana, movement or daily cast.
  - Landing next to a neutral creature starts a fight
- **Fireball, Frost Ring and Inferno** deal 15 damage per spell power instead of 10. Fireball costs 9 mana with Basic Fire Magic or better (before: 12), and 12 without it (before: 15).
- **Lava** slows heroes down: movement cost is 125% instead of 100%

## War machines
| | Poison Tent (Fortress) | Plague Tent (Necropolis) |
|---|---|---|
| Replaces | First Aid Tent in the Blacksmith | First Aid Tent in the Blacksmith |
| Price | 1500 gold | 1500 gold |
| Effect | Maximum health of the target drops by 10%, and by more every round, up to 30% | Attack and defense of the target drop by 2. Repeated casts add up. |
| Lasts | 3 rounds | 3 rounds |
| Casts per battle | 6 (9 with Verdish) | 12 |

Both work only on living creatures. The Plague Tent from Andruids' mod also had a 30% chance to cast poison. In H3Evo it casts only plague.

![Poison Tent](Mods/poisonTent/Screenshots/Animations.png)

## Heroes

### Starting armies
All heroes of a faction start with the same three stacks:

| Faction | Now | Before |
|---|---|---|
| Castle | 14-20 Pikemen, 5-7 Archers, 4-5 Griffins | 10-20, 4-7, 4-5 |
| Rampart | 16-22 Centaurs, 5-7 Dwarves, 3-4 Wood Elves | 12-24, 5-7, 2-4 |
| Inferno | 20-30 Imps, 5-7 Gogs, 4-5 Hell Hounds | same as HotA |
| Stronghold | 20-30 Goblins, 5-7 Wolf Riders, 5-6 Orcs | same as HotA |
| Fortress | 18-24 Gnolls, 5-7 Lizardmen, 4-5 Serpent Flies | 15-25, 4-7, 3-4 |
| Heavenly Forge | 16-22 Grunts, 4-6 Cyber Dead, 2-3 Pyros | 15, 7, 4 |

Exceptions:
- Three stacks of the same creature, in the amounts above: Valeska (Archers), Calh (Gogs), Ignatius (Imps), Gretchin (Goblins), Drakon (Gnolls), Wystan (Lizardmen), Singhell (Cyber Dead)
- Ufretin: three stacks of 5-7 Dwarves
- Piquedram: three stacks of 7-9 Stone Gargoyles (before: 5-7)
- Straker: three stacks of 6-8 Walking Dead (same as HotA)
- A second stack of their creature instead of the middle stack: Edric (Griffins), Ivor (Wood Elves), Fiona and Xeron (Hell Hounds), Korbac (Serpent Flies)
- Giselle: 4-6 Dwarves
- Jabarkas: 20-30 Goblins and two stacks of 5-6 Orcs (same as HotA)
- Bron: 3-4 Basilisks instead of Lizardmen (before: 4-7)
- Rengust: 2 Stingers instead of Pyros
- A war machine instead of the middle stack: Christian, Pyre, Gerwulf and Gurnisson (Ballista), Rion and Gem (First Aid Tent), Verdish (Poison Tent)
- Bubonic: two stacks of 3-5 Zombies and a Plague Tent (before: 20-30 Skeletons, 4-6 Wights and a Plague Tent)
- Conflux, only Lacus and Kalt: 15-25 Pixies, 3-5 Water Elementals, 3-4 Water Elementals

### Skills and specialties
| Hero | Now | Before |
|---|---|---|
| Verdish | Specialty Poison Tent (9 casts instead of 6), Basic Sorcery | Specialty First Aid, Basic First Aid |
| Synca | Advanced Leadership | Basic Leadership, Basic Scholar |
| Heretics (all) | Start with 2 Knowledge | 1 Knowledge |
| Flamius | Basic Offense | Basic Estates |
| Singhell | Advanced Tactics | Basic Tactics, Basic Intelligence |
| Agar | Advanced Wisdom | Basic Wisdom, Basic Earth Magic |
| Everest | Starts with Shield and Bloodlust | Starts with Assume Control |
| Deckard (Armorer), Charity (Sorcery) | Specialty gives 5% per level | 7% per level |
| Sheikleen (Intelligence), Everest (Mysticism) | Specialty gives 5% per level | 10% per level |

Skills that are not listed stay as they were.

### Map movement
Movement of a hero on the map depends on the faction and level of the hero instead of the speed of the slowest creature in the army. At level 1 the base is 1550 points per day on land and 1500 at sea. Every level adds 15 points. Each faction differs from the base:

| Faction | Land | Sea |
|---|---|---|
| Stronghold | +100 | -100 |
| Dungeon | +50 | -50 |
| Conflux | +50 | +50 |
| Factory | +50 | -50 |
| Heavenly Forge | +50 | -100 |
| Castle | 0 | +50 |
| Rampart | 0 | 0 |
| Inferno | 0 | -100 |
| Tower | -50 | 0 |
| Fortress | -50 | +100 |
| Cove | -50 | +150 |
| Bulwark | -50 | 0 |
| Necropolis | -100 | 0 |
| Other factions | 0 | 0 |

Logistics, Navigation, artifacts, Stables and other movement bonuses are added as before. Start a new game for this to work: heroes in existing saves keep their old bonuses.

## Towns
Only the changed parts of the price are listed. The rest of the price stays.

| Town | Building | Now | Before |
|---|---|---|---|
| Castle | Griffin Tower | Needs Guardhouse | Needs Barracks |
| Castle | Upg. Cathedral (Paladins) | 10000 gold, 10 gems | 5000 gold, 5 gems |
| Rampart | Enchanted Spring | 5 crystal | 10 crystal |
| Rampart | Unicorn Glade | 5 gems | 10 gems |
| Rampart | Mystic Pond | 1500 gold | 2000 gold |
| Rampart | Treasury | 2000 gold | 5000 gold |
| Tower | Mage Tower | 1 each of mercury, sulfur, crystal and gems | 5 each |
| Tower | Dragon Factory (Drake Golems) | Also needs Mage Tower | |
| Inferno | Castle Gate | 5000 gold | 10000 gold |
| Necropolis | Necromancy Amplifier | 1500 gold | 1000 gold |
| Necropolis | Skeleton Transformer | 1500 gold | 1000 gold |
| Dungeon | Mana Vortex | 2500 gold | 1000 gold |
| Dungeon | Labyrinth | 3000 gold, 5 ore, 5 gems | 4000 gold, 10 ore, 10 gems |
| Dungeon | Primeval Maw (Illithids) | 3000 gold | 1000 gold |
| Dungeon | Manticore Lair | 4000 gold | 5000 gold |
| Stronghold | Ogre Fort | 10 wood | 20 wood |
| Stronghold | Cyclops Cave | 10 ore | 20 ore |
| Fortress | Upg. Gorgon Lair | 3000 gold. Needs Marketplace and Basilisk Pit. | 2000 gold. Needs Resource Silo. |
| Conflux | Upg. Magic Lantern | Needs only Garden of Life | Also needs Mage Guild level 1 |
| Conflux | Pyre | 10000 gold, 10 mercury | 15000 gold, 20 mercury |
| Heavenly Forge | Nanomedic | Heals 3 health per creature level | 7 per creature level |

## Creatures

### Original creatures
| Creature | | Now | Before |
|---|---|---|---|
| Hell Hound | Weekly growth | 6 | 5 |
| Orc Chieftain | Damage | 3-6 | 2-5 |
| Zealot | Advanced Bless | 1 cast on a chosen ally, for 3 rounds | none |

### Tides of War
Only creatures are used. Every original faction has one alternative creature with its upgrade:

| Castle | Rampart | Tower | Inferno | Necropolis | Dungeon | Stronghold | Fortress | Conflux |
|---|---|---|---|---|---|---|---|---|
| Templar, Paladin | Dryad, Oak Dryad | Drake Golem, Dragon Golem | Succubus, Lilim | Werewolf, Dire Werewolf | Illithid, Alhoon | Couatl, Quetzalcouatl | Troll Witch, Troll Hag | Triton, Abyssal Triton |

New neutral creatures: Dread Skipper, Mermaid, Ghost. The Demilich is disabled.

Pictures are in the wiki: [alternative creatures](https://github.com/krs0/H3Evo/wiki/ToW-Alternative-Creatures), [neutral creatures](https://github.com/krs0/H3Evo/wiki/ToW-Neutral-Creatures).

| Creature | | Now | Before |
|---|---|---|---|
| Templar, Paladin | Weekly growth | 1 | 2 |
| Templar, Paladin | Morale | +1 for the whole army, like Angels | none |
| Templar | Destroy Undead | Cast automatically when the battle starts, spell power 50 | Cast once on a chosen target, spell power 30 |
| Paladin | Destroy Undead | Cast automatically when the battle starts, spell power 50 | Holy Punishment on a chosen target, spell power 50 |
| Paladin | Prayer | Cast 2 times on a chosen ally, for 5 rounds | Cast automatically when the battle starts |
| Drake Golem | Price | 2500 gold | 2000 gold |
| Drake Golem | Magic | Spell damage reduced by 25% | 20% magic resistance |
| Dragon Golem | Price | 5000 gold | 4000 gold |
| Dragon Golem | Speed | 12 | 15 |
| Dragon Golem | Magic | Spell damage reduced by 50% | 40% magic resistance |
| Illithid | Hypnotize | Advanced, 1 cast, spell power 100 | Basic, 3 casts, spell power 80 |
| Alhoon | Hypnotize | Advanced, 2 casts, spell power 100 | Basic, 5 casts, spell power 160 |
| Quetzalcouatl | Speed | 12 | 14 |
| Triton | Price | 250 gold | 230 gold |
| Triton | Damage | 3-6 | 2-5 |
| Abyssal Triton | Price | 350 gold | 275 gold |
| Abyssal Triton | Damage | 3-7 | 4-5 |
| Abyssal Triton | Trawl (target cannot move) | 1 round | 3 rounds |

### Heavenly Forge
| Creature | | Now | Before |
|---|---|---|---|
| Grunt | Price | 70 gold | 80 gold |
| Trooper | Price | 100 gold | 120 gold |
| Grunt, Trooper | Weekly growth | 12 | 10 |
| Cyber Dead, Cyber Zombie | Attack bonus from Cyber Bloodlust | 3 | 10 |
| Pyro, Pyromaniac | Weekly growth | 5 | 6 |
| Stinger | Health | 40 | 50 |
| Stinger | Price | 500 gold | 550 gold |
| Bruiser | Health | 50 | 70 |
| Bruiser | Price | 650 gold | 700 gold |
| Bruiser | Shooting | No longer shoots and no longer casts Meteor Shower | Shoots, 20% chance of Meteor Shower |
| Jump Soldier | Health | 70 | 60 |
| Juggernaut | Damage | 45-60 | 45-70 |
| Juggernaut | Retaliation | Once per round | Unlimited |
| Dreadnought | Attack, defense | 35, 35 | 40, 40 |
| Dreadnought | Speed | 10 | 13 |
| Dreadnought | Damage | 45-60 | 45-70 |
| Dreadnought | Instant kill | Removed | 50% chance to kill one more creature |

The Slugger no longer appears in the game, and the spell Assume Control cannot be learned.

### Wake of Gods
Only [neutral creatures](https://github.com/krs0/H3Evo/wiki/WoG-Neutral-Creatures) are used: Santa Gremlin, Sylvan Centaur, Arctic Sharpshooter, Lava Sharpshooter, Nightmare, Hell Steed, Sorceress, War Zealot, Gorynych, Dracolich.

The Werewolf with its dwelling and the Ghost are disabled, because Tides of War has them too.

### Initiative
Units with higher initiative act first, and speed only decides how far they move. Original creatures have the initiative from the Initiative mod. H3Evo adds it for the others:

| Faction | Initiative |
|---|---|
| Cove | Nymph 8, Oceanid 9, Crew Mate 6, Seaman 7, Pirate 7, Corsair 8, Sea Dog 9, Stormbird 9, Ayssid 10, Sea Witch 7, Sorceress 8, Nix 7, Nix Warrior 8, Sea Serpent 9, Haspid 11 |
| Factory | Halfling Grenadier 8, Mechanic 6, Engineer 7, Armadillo 5, Bellwether Armadillo 6, Automaton 7, Sentinel Automaton 8, Sandworm 8, Olgoi-Khorkhoi 10, Gunslinger 9, Bounty Hunter 10, Couatl 11, Crimson Couatl 12, Dreadnought 6, Juggernaut 7, Sandworm Larva 12 |
| Bulwark | Kobold 5, Kobold Foreman 6, Mountain Ram 8, Argali 9, Snow Elf 7, Steel Elf 8, Yeti 7, Yeti Runemaster 8, Shaman 6, Great Shaman 7, Mammoth 5, War Mammoth 6, Jotunn 8, Jotunn Warlord 10 |
| Heavenly Forge | Grunt 6, Trooper 7, Cyber Dead 4, Cyber Zombie 5, Pyro 6, Pyromaniac 7, Stinger 5, Bruiser 6, Jump Cadet 9, Jump Soldier 10, Tank 6, Heavy Tank 7, Juggernaut 7, Dreadnought 9 |
| Alternative upgrades | Templar 6, Paladin 8, Dryad 8, Oak Dryad 9, Drake Golem 8, Dragon Golem 10, Succubus 8, Lilim 10, Werewolf 7, Dire Werewolf 9, Illithid 7, Alhoon 8, Couatl 10, Quetzalcouatl 11, Troll Hag 6, Troll Witch 7, Triton 7, Abyssal Triton 8 |
| Neutral | Satyr 8, Fangarm 6, Leprechaun 8, Steel Golem 7, Mermaid 7, Ghost 7, Dread Skipper 7, Santa Gremlin 6, Sylvan Centaur 9, Arctic Sharpshooter 10, Lava Sharpshooter 10, Hell Steed 9, Nightmare 10, Arcane Sorceress 9, War Zealot 8, Gorynych 8, Dracolich 12 |

Speed of these creatures is not changed by this. It is listed next to the initiative in the [detailed README](Mods/initiativeModifications/README.md).

## Artifacts

### Fused artifacts
These combined artifacts take up only one slot. They cannot be taken apart anymore, and they keep the bonuses of all their parts:

| Artifact | Total effect |
|---|---|
| Bow of the Sharpshooter | +30% Archery, no range or wall penalty, can shoot when enemies are adjacent |
| Cloak of the Undead King | +30% Necromancy, raises better undead. HotA does not allow assembling it. |
| Cornucopia | +4 mercury, sulfur, crystal and gems per day |
| Elixir of Life | +4 health and +25% health, heals 50 health per round |
| Ring of the Magi | Spells last 56 rounds longer |
| Statue of Legion | +50% creature growth, and +5, +4, +3, +2, +1 growth for levels 2 to 6 |
| Wizard's Well | Restores all spell points every day |
| Golden Goose (HotA) | +7000 gold per day |
| Ironfist of the Ogre (HotA) | +5 attack, +5 defense, +4 power, +4 knowledge. Casts Haste, Bloodlust, Fire Shield and Counterstrike when the battle starts. |
| Pendant of Reflection (HotA) | +50% magic resistance |
| Diplomat's Cloak (HotA) | Surrendering costs 30% less. The hero can surrender to an enemy without a hero, and can retreat or surrender when defending a town or after casting a spell in the first round. Neutral creatures see the hero's army as 3 times stronger. |

### Rarity
- Boots of Speed: Major instead of Minor
- Pendant of Second Sight: Minor instead of Major
- Recanter's Cloak and Orb of Inhibition do not appear in the game, as in HotA

## Map objects

![Demon Domain and lamp](Mods/MapObjects/Screenshots/Map%20Objects.png)

- **Cursed Lamp** (new, on lava): sells 1, 2 or 3 Efreet Sultans, once, for 1100 gold each
- **Mirage Lamp** (new, on sand): sells either 4-7 Master Genies for 600 gold each, or 1-3 Efreet Sultans for 1100 gold each, once
- **Ancient Lamp** (HotA): appears only on snow
- **Demon Domain** (new creature bank, on lava, sand and asphalt): defeat an Inferno army to get Efreeti

| Chance | Guards | Reward |
|---|---|---|
| 30% | 10 Pit Fiends, 14 Demons (some may be Horned Demons), 10 Hell Hounds | 4 Efreeti |
| 30% | 14 Pit Fiends, 20 Horned Demons, 14 Hell Hounds | 6 Efreeti |
| 30% | 20 Pit Lords, 30 Horned Demons, 20 Cerberi | 8 Efreeti |
| 10% | 28 Pit Lords, 40 Horned Demons, 28 Cerberi | 10 Efreeti |

- **Creature banks** are bigger on average. Chances from the smallest to the biggest size are 15/35/35/15% instead of 30/30/30/10%. This applies to Cyclops Stockpile, Dwarven Treasury, Griffin Conservatory, Imp Cache, Medusa Stores, Naga Bank, Dragon Fly Hive, Shipwreck, Derelict Ship, Crypt, Dragon Utopia, and from HotA to Experimental Shop, Red Tower and Wolf Raider Picket.
- **Experimental Shop** (HotA): rewards 1 to 4 Drake Golems instead of Giants
- **Warehouses** (HotA) give a random amount every week:
  - Wood and Ore: 7-14 instead of 10
  - Mercury, Sulfur, Crystal and Gems: 5-9 instead of 6

## Submods and details
| Submod | What is in it |
|---|---|
| [Poison Tent](Mods/poisonTent/README.md) | Fortress war machine, Verdish |
| [Plague Tent](Mods/plagueTent/README.md) | Necropolis war machine, Bubonic |
| [Hero Sets Map Movement](Mods/heroSetsMapMovement/README.md) | Hero movement by faction and level |
| [Map Objects](Mods/MapObjects/README.md) | Cursed Lamp, Mirage Lamp, Demon Domain |
| [Fused Artifacts](Mods/FusedArtifacts/README.md) | One-slot combined artifacts |
| [Modifications to SoD](Mods/sodModifications/README.md) | Original heroes, towns, creatures and artifacts |
| [Modifications to HotA](Mods/hotaModifications/README.md) | Warehouses, Experimental Shop, HotA creature banks |
| [Modifications to ToW](Mods/ToWModifications/README.md) | Tides of War creatures |
| [Modifications to Forge2K](Mods/Forge2KModifications/README.md) | Heavenly Forge |
| [Modifications to Initiative](Mods/initiativeModifications/README.md) | Initiative of HotA, Heavenly Forge, Tides of War and Wake of Gods creatures |
| [Modifications to WoG](Mods/wogModifications/README.md) | Disabled Wake of Gods creatures |

## Plans

> Continuously consolidating all the seemingly separate ideas, into a cohesive expansion  
> Implementing some of the no-brainers. (Things that are obvious to add and some of the low-hanging fruits)  
> Refining the skills and spells  
> Looking for collaborators  
and last but not least  
Helping VCMI get closer to end product
