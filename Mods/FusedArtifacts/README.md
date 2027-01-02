# Fused Artifacts

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

Turns combined artifacts into fused ones. A fused artifact takes up one slot and cannot be taken apart.

- Mod ids: `h3evo.fusedartifacts`, with the submods `fusedartifactssod` and `fusedartifactshota`
- The HotA part depends on `hota.artifacts`

## How it works
Each artifact sets `"fusedComponents" : true`. The game then ignores the bonuses of the parts, so the bonuses of the parts are added to the artifact. Its own bonuses stay and are not repeated.

| Artifact | Bonuses added from the parts |
|---|---|
| `core:bowOfTheSharpshooter` | Archery +30% |
| `core:cloakOfTheUndeadKing` | Necromancy +30% |
| `core:cornucopia` | nothing, the artifact already gives 4 mercury, sulfur, crystal and gems per day |
| `core:elixirOfLife` | +4 health |
| `core:ringOfTheMagi` | Spell duration 56 instead of 50 |
| `core:statueOfLegion` | Creature growth +5, +4, +3, +2, +1 for levels 2 to 6 |
| `core:wizardsWell` | nothing, the artifact already restores all mana |
| `hota.artifacts:goldenGoose` | 7000 gold per day instead of 4750 |
| `hota.artifacts:ironfistOfTheOgre` | Attack +5, defense +5, power +4, knowledge +4 |
| `hota.artifacts:pendantOfReflection` | Magic resistance 50% instead of 20% |
| `hota.artifacts:diplomatsCloak` | Surrender discount 30%. Its own bonuses stay: `BATTLE_CAN_FLEE` 50, `BATTLE_CAN_SURRENDER` 50, `DIPLOMACY_ARMY_STRENGTH_MULTIPLIER` 300. |

HotA forbids assembling `core:cloakOfTheUndeadKing` (submod `bannedCotUK`), so players normally cannot get it.
