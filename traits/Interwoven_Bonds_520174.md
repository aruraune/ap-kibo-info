# Interwoven Bonds

[← traits](README.md)

## Interwoven Bonds

id `520174` · JP 繋がる縁 · internal 结缘

Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

> Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `520174002` **ChangeProperty** — 结缘-【缘】效果-火属性伤害提升 (0.3%+（每100自身调谐强度+0.18%），不超过3%) · combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `F_MIN(300,(source.MASTERY[4]*1800)/10000+30)` | `1#1800\|2#300\|7#10000\|8#30` |

- `520174003` **ChangeProperty** — 结缘-【缘结成！】效果-火属性伤害提升 (5%) · maxCount -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0\|7#10000\|8#500` |

## Kibo with this trait

- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — fixed trait
- [Tushan Xiaoyu](../kibo/Tushan_Xiaoyu.md) — fixed trait
