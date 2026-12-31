# Plague Tent

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

Changes to the Plague Tent of Andruids. The tent, its graphics and the hero Bubonic come from `andruids-expansion.plaguetent`.

- Mod id: `h3evo.plaguetent`
- Depends on: `andruids-expansion.plaguetent`

The top row shows its graphics. The bottom row is the [Poison Tent](../poisonTent/README.md):

![Plague Tent and Poison Tent graphics](../poisonTent/Screenshots/Graphics.png)

| File | Entity | Change |
|---|---|---|
| `plagueTentCreature_.json` | `plagueTent` | Removes `poisonCasting` (30% chance of `spell.poison`), so the tent casts only `plagueTentPlague` |
| `plagueTentArtifact_.json` | `plagueTent` | New description without poison |
| `plagueTentHeroes_.json` | `bubonic` | Army: 3-5 `zombieLord`, 1 `plagueTent`, 3-5 `zombieLord`. Before: 20-30 `skeleton`, 1 `plagueTent`, 4-6 `wight`. |

Not changed: 12 casts, plague lasts 3 rounds, attack and defense -2 for each cast.
