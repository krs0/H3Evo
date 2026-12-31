# Poison Tent

Part of [H3Evo](../../README.md).

A new war machine for Fortress, and a hero who specialises in it. It replaces the First Aid Tent in the Fortress Blacksmith.

![Poison Tent animations](Screenshots/Animations.png)

## How it works

| | |
|---|---|
| Sold by | Blacksmith in Fortress |
| Price | 1500 gold |
| Health | 125 |
| Slot | Same as the First Aid Tent, so a hero can carry only one of them |
| Casts per battle | 6 (9 with Verdish) |
| Poison lasts | 3 rounds |

- The tent casts Poison on one enemy stack. No secondary skill is needed to choose the target.
- Poison lowers the maximum health of every creature in the stack: first by 10%, then by more each round, up to 30%. Health returns to normal when the poison ends.
- It works only on living creatures. Undead, golems and war machines are immune.
- It is best against creatures with a lot of health, and makes almost no difference against very weak ones.
- The tent cannot move or attack.

## Verdish

Verdish now specialises in the Poison Tent instead of First Aid.

| | Before | Now |
|---|---|---|
| Specialty | First Aid | Poison Tent: 9 casts per battle instead of 6 |
| Skills | Basic Wisdom, Basic First Aid | Basic Wisdom, Basic Sorcery |
| Starts with | First Aid Tent | Poison Tent |

Her starting creatures are 18-24 Gnolls and 4-5 Serpent Flies, as before.

## Graphics

All graphics are based on the Plague Tent by Andruids. The Poison Tent is green, with venom dripping from the roof, a purple flag and a cauldron. The top row shows the original, the bottom row the Poison Tent.

![Plague Tent and Poison Tent graphics compared](Screenshots/Graphics.png)

- **Casting:** a toxic cloud rises from the cauldron.
- **Destroyed:** the tent collapses and the venom spills on the ground.

## For modders
- Mod id: `h3evo.poisontent`

| File | Entity | Content |
|---|---|---|
| `poisonTentCreature.json` | `poisonTent` | `SPELLCASTER` with `spell.poison`, `CASTS` 6, `CREATURE_ENCHANT_POWER` 3, `SIEGE_WEAPON` |
| `poisonTentArtifact.json` | `poisonTent` | War machine artifact, slot `MACH3`, value 1500 |
| `poisonTentFortress.json` | `core:fortress` | Blacksmith sells `poisonTent` |
| `poisonTentSpells.json` | `core:poison` | `targetType` is `CREATURE`, so that the tent can cast it on a target |
| `poisonTentHeroes.json` | `core:verdish` | Army, skills, icons and specialty (`CASTS` +3 for `poisonTent`) |

The tent uses the original Poison spell on purpose. VCMI makes poison worse every round only for `core:poison`, not for custom spells.

## Requirements

VCMI 1.8 or newer. The Poison Tent is part of H3Evo.

## Credits

Made by Krs, based on the Plague Tent mod and its graphics by Andruids and Trith.
