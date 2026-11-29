# Little Rascal

[← factors](README.md)

JP 悪戯っ子 · id `533802` · rarity 6 · type Target Debuffs

## Little Rascal

id `533802` · JP 悪戯っ子 · internal 捣蛋鬼

Every 10s, randomly applies a debuff to enemies for 16s: DEF -480, ATK -260, or All Elemental DMG Taken +10%.

> Every 10s, randomly applies a debuff to enemies for 16s: DEF -480, ATK -260, or All Elemental DMG Taken +10%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533802003` **ChangeProperty** — 物防-70 · combineType Cover, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `-70` | `1#-70\|2#0` |

- `533802004` **ChangeProperty** — 攻击-200 · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `-200` | `1#-200\|2#0` |

- `533802005` **ConditionalSelection** — 随机触发器 · combineType Coexist, exitBattleClear True, elementType ConditionalSelectionElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | 10 s |  | `1#-100\|2#0` |

