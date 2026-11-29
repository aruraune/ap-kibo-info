# Charged Burn

[← traits](README.md)

## Charged Burn

id `520168` · JP チャージ燃焼 · internal 蓄力燃烧

20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

> 20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `520168003` **ChangeProperty** — 缓慢燃烧-效果1 (暴击率增加) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0` |

- `520168005` **ChangeProperty** — 缓慢燃烧-效果2 (暴击率增加) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000` | `1#1000\|2#0` |

## Kibo with this trait

- [Bomark](../kibo/Bomark.md) — fixed trait
- [Maelshark](../kibo/Maelshark.md) — fixed trait
- [Rageshark](../kibo/Rageshark.md) — fixed trait
