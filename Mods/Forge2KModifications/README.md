# Modifications to Forge2K

Part of [H3Evo](../../README.md). The main README describes the same changes for players.

Balance changes to the Heavenly Forge faction.

- Mod id: `h3evo.forge2kmodifications`
- Depends on: `forge2k`

*Before* is the last value set by the game or by a mod that loads earlier. `requires#override` replaces the whole list of requirements.

## Creatures
File: `content/config/creaturesChanges.json`

| Entity | Field | H3Evo | Before | Source |
|---|---|---|---|---|
| `forge2k:gruntSoldier2k` | `cost.gold` | `70` | `80` | Forge2K |
| `forge2k:gruntSoldier2k` | `growth` | `12` | `10` | Forge2K |
| `forge2k:gruntSoldier2k` | `aiValue` | `90` | `100` | Forge2K |
| `forge2k:footSoldier2k` | `cost.gold` | `100` | `120` | Forge2K |
| `forge2k:footSoldier2k` | `growth` | `12` | `10` | Forge2K |
| `forge2k:footSoldier2k` | `aiValue` | `110` | `120` | Forge2K |
| `forge2k:pyro2k` | `growth` | `5` | `6` | Forge2K |
| `forge2k:pyro2k` | `aiValue` | `360` | `410` | Forge2K |
| `forge2k:pyromaniac2k` | `growth` | `5` | `6` | Forge2K |
| `forge2k:pyromaniac2k` | `aiValue` | `400` | `475` | Forge2K |
| `forge2k:stringer2k` | `hitPoints` | `40` | `50` | Forge2K |
| `forge2k:stringer2k` | `cost.gold` | `500` | `550` | Forge2K |
| `forge2k:stringer2k` | `aiValue` | `800` | `650` | Forge2K |
| `forge2k:bruiser2k` | `hitPoints` | `50` | `70` | Forge2K |
| `forge2k:bruiser2k` | `cost.gold` | `650` | `700` | Forge2K |
| `forge2k:bruiser2k` | `aiValue` | `900` | `1100` | Forge2K |
| `forge2k:jumpSoldier2k` | `aiValue` | `1300` | `1220` | Forge2K |
| `forge2k:heavystringer2k` | `special` | `true` | not set |  |
| `forge2k:nagaHeavy2k` | `aiValue` | `3000` | `3550` | Forge2K |
| `forge2k:jumpTrooper2k` | `hitPoints` | `70` | `60` | Forge2K |
| `forge2k:jumpTrooper2k` | `aiValue` | `1600` | `1570` | Forge2K |
| `forge2k:juggernaut2k` | `damage.min` | `45` | `45` | Forge2K |
| `forge2k:juggernaut2k` | `damage.max` | `60` | `70` | Forge2K |
| `forge2k:juggernaut2k` | `aiValue` | `7200` | `8500` | Forge2K |
| `forge2k:dreadnought2k` | `hitPoints` | `400` | `400` | Forge2K |
| `forge2k:dreadnought2k` | `speed` | `10` | `13` | Forge2K |
| `forge2k:dreadnought2k` | `attack` | `35` | `40` | Forge2K |
| `forge2k:dreadnought2k` | `defense` | `35` | `40` | Forge2K |
| `forge2k:dreadnought2k` | `damage.min` | `45` | `45` | Forge2K |
| `forge2k:dreadnought2k` | `damage.max` | `60` | `70` | Forge2K |
| `forge2k:dreadnought2k` | `fightValue` | `7635` | `16000` | Forge2K |
| `forge2k:dreadnought2k` | `aiValue` | `12000` | `20000` | Forge2K |

`abilities#override` replaces all abilities of these creatures. Compared with Forge2K, it removes:

| Creature | Removed |
|---|---|
| `forge2k:bruiser2k` | `canShoot` (`SHOOTER`), `missileRain` (20% chance of `meteorShower`), `missilePower` |
| `forge2k:juggernaut2k` | `unlimited` (`UNLIMITED_RETALIATIONS`) |
| `forge2k:dreadnought2k` | `onePunch` (`destruction`, 50% chance to kill 1 creature) |

## Heroes
File: `content/config/heroesChanges.json`

| Hero | Field | H3Evo | Before |
|---|---|---|---|
| `forge2k:cyb_deckard2k` | `specialty` | Armorer, 5% per level | 7% |
| `forge2k:tp_charity2k` | `specialty` | Sorcery, 5% per level | 7% |
| `forge2k:tp_sheikleen2k` | `specialty` | Intelligence, 5% per level | 10% |
| `forge2k:tp_everest2k` | `spellbook` | `shield`, `bloodlust` | `assumeControl2k` |
| `forge2k:cyb_flamius2k` | `skills` | Basic `logistics`, Basic `offence` | Basic `logistics`, Basic `estates` |
| `forge2k:cyb_singhell2k` | `skills` | Advanced `tactics` | Basic `tactics`, Basic `intelligence` |
| `forge2k:tp_agar2k` | `skills` | Advanced `wisdom` | Basic `wisdom`, Basic `earthMagic` |

Starting armies:

| Army | Heroes |
|---|---|
| 16-22 `gruntSoldier2k` + 4-6 `cyberDead2k` + 2-3 `pyro2k` | `forge2k:cyb_deckard2k`, `forge2k:cyb_flamius2k`, `forge2k:cyb_jules2k`, `forge2k:cyb_null2k`, `forge2k:cyb_sprinter2k`, `forge2k:cyb_sturm2k`, `forge2k:cyb_sunnith2k`, `forge2k:tp_agar2k`, `forge2k:tp_charity2k`, `forge2k:tp_cistrict2k`, `forge2k:tp_elthas2k`, `forge2k:tp_everest2k`, `forge2k:tp_kastore2k`, `forge2k:tp_leanne2k`, `forge2k:tp_sheikleen2k` |
| 16-22 `gruntSoldier2k` + 4-6 `cyberDead2k` + 2 `stringer2k` | `forge2k:cyb_rengust2k` |
| 4-6 `cyberDead2k` + 4-6 `cyberDead2k` + 4-6 `cyberDead2k` | `forge2k:cyb_singhell2k` |

The specialty texts are translated in `content/translation/h3evo-specialties`.

## Nanomedic
File: `content/config/factionsChanges.json`. The building `special2` gives `HP_REGENERATION` 3 per creature level until the end of the week. Before, it was 7.

## Spells
File: `content/config/spellsChanges.json`

| Spell | H3Evo | Before |
|---|---|---|
| `forge2k:cyberBloodlust` | +3 attack | +10 attack |
| `forge2k:assumeControl2k` | Level 0, no chance to appear in towns, no effect | Level 4 combat spell |
