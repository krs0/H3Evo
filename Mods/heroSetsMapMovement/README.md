# Hero Sets Map Movement

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

- Mod id: `h3evo.herosetsmapmovement`
- Depends on: `forge2k`. It can be turned off in the launcher without affecting the rest of H3Evo.
- Cove, Factory and Bulwark are in the submod `h3evo.herosetsmapmovement.herosetsmapmovementhota`. It needs `hota.cove`, `hota.factory` and `hota.bulwark`. Without it these factions are average.

Movement of a hero on land and at sea depends on the **faction and level of the hero** instead of the speed of the slowest creature in the army.

Difference of each faction from the base movement. At level 1 the base is 1550 points per day on land and 1500 at sea:

| Faction | Land | Sea |
| --- | ---: | ---: |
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
| Other mods | 0 | 0 |

- The faction is that of the hero class, not of the army or of the towns of the player.
- Every hero level adds 15 movement points. There is no upper limit.
- Slow creatures no longer slow the hero down, and fast creatures no longer speed the hero up.
- Logistics, Navigation, artifacts, Stables, Lighthouses and other movement bonuses work as before and are added to these values.
- Fly and Water Walk use the movement points on land.
- Movement of airships from other mods is not changed.
- Terrain penalties are not changed: an army with only native creatures still has no penalty on its terrain.
- Speed of creatures in battle is not changed.

Start a new game after enabling or disabling the submod: heroes in existing saves keep their old bonuses.

## Level progression

Movement points per day on land and at sea at hero levels 1, 10, 20 and 30:

| Faction | Land 1 | Land 10 | Land 20 | Land 30 | Sea 1 | Sea 10 | Sea 20 | Sea 30 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Stronghold | 1650 | 1785 | 1935 | 2085 | 1400 | 1535 | 1685 | 1835 |
| Dungeon | 1600 | 1735 | 1885 | 2035 | 1450 | 1585 | 1735 | 1885 |
| Conflux | 1600 | 1735 | 1885 | 2035 | 1550 | 1685 | 1835 | 1985 |
| Factory | 1600 | 1735 | 1885 | 2035 | 1450 | 1585 | 1735 | 1885 |
| Heavenly Forge | 1600 | 1735 | 1885 | 2035 | 1400 | 1535 | 1685 | 1835 |
| Castle | 1550 | 1685 | 1835 | 1985 | 1550 | 1685 | 1835 | 1985 |
| Rampart | 1550 | 1685 | 1835 | 1985 | 1500 | 1635 | 1785 | 1935 |
| Inferno | 1550 | 1685 | 1835 | 1985 | 1400 | 1535 | 1685 | 1835 |
| Tower | 1500 | 1635 | 1785 | 1935 | 1500 | 1635 | 1785 | 1935 |
| Fortress | 1500 | 1635 | 1785 | 1935 | 1600 | 1735 | 1885 | 2035 |
| Cove | 1500 | 1635 | 1785 | 1935 | 1650 | 1785 | 1935 | 2085 |
| Bulwark | 1500 | 1635 | 1785 | 1935 | 1500 | 1635 | 1785 | 1935 |
| Necropolis | 1450 | 1585 | 1735 | 1885 | 1500 | 1635 | 1785 | 1935 |
| Other mods | 1550 | 1685 | 1835 | 1985 | 1500 | 1635 | 1785 | 1935 |

## Changing the values

All values are in `mod.json`. Values of Cove, Factory and Bulwark are in `Mods/heroSetsMapMovementHotA/mod.json`.

- `movementPointsLand` and `movementPointsSea` are the bases for all heroes on land and at sea, before the points for levels are added.
- `val` of `levelMovement` and `levelMovementSea` is the number of points for each hero level.
- `val` of each faction bonus is the difference from the base.
- Bonuses with names ending in `Sea` are for movement at sea, the others are for movement on land.
