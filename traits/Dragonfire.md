# Dragonfire

[← traits](README.md)

## Dragonfire

id `520169` · JP 竜炎 · internal 龙炎

At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

> At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `520169002` **ChangeProperty** — 专属技能伤害增加60% · maxCount -1, combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `5400` | `1#5400\|2#0` |

- `520169004` **ChangeProperty** — -18增伤 · maxCount -1, combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1800` | `1#-1800\|2#0` |

## Kibo with this trait

- [Drablaze](../kibo/Drablaze.md) — fixed trait
- [Draforg](../kibo/Draforg.md) — fixed trait
- [Draphy](../kibo/Draphy.md) — fixed trait
- [Seaclid](../kibo/Seaclid.md) — fixed trait
