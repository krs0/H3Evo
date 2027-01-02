# Modifications to Initiative

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

The [Initiative](https://github.com/krs0/Initiative) mod sets the initiative of original creatures only. This submod sets it for the creatures of the other mods in H3Evo. Without a value of their own, they would act by their speed and ignore all initiative bonuses.

- Mod id: `h3evo.initiativemodifications`
- Depends on: `initiative`, `forge2k`, `tides-of-war.alternative-creatures`, `tides-of-war.neutral-creatures`, `wake-of-gods.creatures`, `andruids-expansion.plaguetent`
- Optional: `hota.cove`, `hota.factory`, `hota.bulwark`, `hota.neutralcreatures`, `hota.cannon`

It is active only if the Initiative mod is enabled.

## Creatures
File: `content/config/initiative.json`

Units with higher initiative act first. Speed is listed for comparison, with the changes of H3Evo. This submod does not change it.

### Cove

| Creature | Speed | Initiative | Upgrade | Speed | Initiative |
|---|---|---|---|---|---|
| Nymph | 6 | 8 | Oceanid | 8 | 9 |
| Crew Mate | 5 | 6 | Seaman | 6 | 7 |
| Pirate | 6 | 7 | Corsair | 7 | 8 |
| Sea Dog | 8 | 9 | | | |
| Stormbird | 9 | 9 | Ayssid | 11 | 10 |
| Sea Witch | 6 | 7 | Sorceress | 7 | 8 |
| Nix | 6 | 7 | Nix Warrior | 7 | 8 |
| Sea Serpent | 9 | 9 | Haspid | 12 | 11 |

### Factory

| Creature | Speed | Initiative | Upgrade | Speed | Initiative |
|---|---|---|---|---|---|
| Halfling Grenadier | 6 | 8 | | | |
| Mechanic | 6 | 6 | Engineer | 7 | 7 |
| Armadillo | 4 | 5 | Bellwether Armadillo | 6 | 6 |
| Automaton | 8 | 7 | Sentinel Automaton | 9 | 8 |
| Sandworm | 8 | 8 | Olgoi-Khorkhoi | 10 | 10 |
| Gunslinger | 7 | 9 | Bounty Hunter | 8 | 10 |
| Couatl | 11 | 11 | Crimson Couatl | 15 | 12 |
| Dreadnought | 6 | 6 | Juggernaut | 7 | 7 |
| Sandworm Larva | 18 | 12 | | | |

### Bulwark

| Creature | Speed | Initiative | Upgrade | Speed | Initiative |
|---|---|---|---|---|---|
| Kobold | 3 | 5 | Kobold Foreman | 5 | 6 |
| Mountain Ram | 7 | 8 | Argali | 8 | 9 |
| Snow Elf | 6 | 7 | Steel Elf | 7 | 8 |
| Yeti | 6 | 7 | Yeti Runemaster | 7 | 8 |
| Shaman | 5 | 6 | Great Shaman | 6 | 7 |
| Mammoth | 5 | 5 | War Mammoth | 6 | 6 |
| Jotunn | 8 | 8 | Jotunn Warlord | 10 | 10 |

### Heavenly Forge

| Creature | Speed | Initiative | Upgrade | Speed | Initiative |
|---|---|---|---|---|---|
| Grunt | 5 | 6 | Trooper | 6 | 7 |
| Cyber Dead | 5 | 4 | Cyber Zombie | 6 | 5 |
| Pyro | 6 | 6 | Pyromaniac | 8 | 7 |
| Stinger | 4 | 5 | Bruiser | 5 | 6 |
| Jump Cadet | 8 | 9 | Jump Soldier | 10 | 10 |
| Tank | 6 | 6 | Heavy Tank | 8 | 7 |
| Juggernaut | 8 | 7 | Dreadnought | 10 | 9 |

### Alternative upgrades

| Faction | Creature | Speed | Initiative | Upgrade | Speed | Initiative |
|---|---|---|---|---|---|---|
| Castle | Templar | 5 | 6 | Paladin | 7 | 8 |
| Rampart | Dryad | 6 | 8 | Oak Dryad | 8 | 9 |
| Tower | Drake Golem | 9 | 8 | Dragon Golem | 12 | 10 |
| Inferno | Succubus | 7 | 8 | Lilim | 11 | 10 |
| Necropolis | Werewolf | 5 | 7 | Dire Werewolf | 7 | 9 |
| Dungeon | Illithid | 5 | 7 | Alhoon | 6 | 8 |
| Stronghold | Couatl | 10 | 10 | Quetzalcouatl | 12 | 11 |
| Fortress | Troll Hag | 6 | 6 | Troll Witch | 7 | 7 |
| Conflux | Triton | 6 | 7 | Abyssal Triton | 8 | 8 |

### Neutral

| Creature | Speed | Initiative | Upgrade | Speed | Initiative |
|---|---|---|---|---|---|
| Satyr | 7 | 8 | | | |
| Fangarm | 6 | 6 | | | |
| Leprechaun | 5 | 8 | | | |
| Steel Golem | 6 | 7 | | | |
| Mermaid | 5 | 7 | | | |
| Ghost | 7 | 7 | | | |
| Dread Skipper | 6 | 7 | | | |
| Santa Gremlin | 5 | 6 | | | |
| Sylvan Centaur | 8 | 9 | | | |
| Arctic Sharpshooter | 9 | 10 | | | |
| Lava Sharpshooter | 9 | 10 | | | |
| Hell Steed | 8 | 9 | Nightmare | 9 | 10 |
| Arcane Sorceress | 8 | 9 | | | |
| War Zealot | 8 | 8 | | | |
| Gorynych | 8 | 8 | | | |
| Dracolich | 16 | 12 | | | |

The Halfling of Factory is an original creature, so its initiative is in the Initiative mod.

## War machines
Cannon, Booster Cart and Plague Tent have 0 initiative, same as their speed. The Poison Tent has it in its own [submod](../poisonTent/README.md).
