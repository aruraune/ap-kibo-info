# Heavy Wave

[← traits](README.md)

## Heavy Wave

id `5101607` · JP 重波 · internal 层浪

Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

> Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510160702` **ChangeProperty** — 全队水属性的队友伤害提升 (0.7%，最高7%) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `70` | `1#70\|2#0` |

- `510160703` **ChangeProperty** — 全队光属性的队友伤害提升 (0.7%，最高7%) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `70` | `1#70\|2#0` |

## Kibo with this trait

- [Amalteia](../kibo/Amalteia.md) — fixed trait
