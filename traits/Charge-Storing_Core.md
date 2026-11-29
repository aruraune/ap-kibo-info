# Charge-Storing Core

[← traits](README.md)

## Charge-Storing Core

id `5101516` · JP 蓄電する芯 · internal 蓄变电芯

After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

> After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510151602` **ChangeProperty** — 全队电属性友军暴击伤害提高15% · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `2200` | `1#2200\|2#0` |

## Kibo with this trait

- [Larappo](../kibo/Larappo.md) — fixed trait
- [Larati](../kibo/Larati.md) — fixed trait
