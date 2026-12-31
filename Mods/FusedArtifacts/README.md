# Fused Artifacts

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

Turns combined artifacts into fused ones. A fused artifact takes up one slot and cannot be taken apart.

- Mod ids: `h3evo.fusedartifacts`, with the submods `fusedartifactssod` and `fusedartifactshota`
- The HotA part depends on `hota.artifacts`

## How it works
Each artifact sets `"fusedComponents" : true`. The game then ignores the bonuses of the parts, so `bonuses#override` lists the bonuses of the artifact and of all its parts together.

| Artifact | Bonuses added from the parts |
|---|---|
| `core:bowOfTheSharpshooter` | Archery +30% |
| `core:cloakOfTheUndeadKing` | Necromancy +30% |
| `core:cornucopia` | 4 mercury, sulfur, crystal and gems per day |
| `core:elixirOfLife` | +4 health |
| `core:ringOfTheMagi` | Spell duration 56 instead of 50 |
| `core:statueOfLegion` | Creature growth +5, +4, +3, +2, +1 for levels 2 to 6 |
| `core:wizardsWell` | nothing, the artifact already restores all mana |
| `hota.artifacts:goldenGoose` | 7000 gold per day instead of 4750 |
| `hota.artifacts:ironfistOfTheOgre` | Attack +5, defense +5, power +4, knowledge +4 |
| `hota.artifacts:pendantOfReflection` | Magic resistance 50% instead of 20% |
| `hota.artifacts:diplomatsCloak` | Surrender discount 30% |

HotA forbids assembling `core:cloakOfTheUndeadKing` (submod `bannedCotUK`), so players normally cannot get it.

## Known problems
- `hota.artifacts:diplomatsCloak` loses the bonuses that it has in HotA, because `bonuses#override` does not list them: `BATTLE_CAN_FLEE`, `BATTLE_CAN_SURRENDER` and `DIPLOMACY_ARMY_STRENGTH_MULTIPLIER` 300 (army counts as three times stronger for diplomacy).
