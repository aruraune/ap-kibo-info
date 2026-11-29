# Forest Blessing

[← traits](README.md)

## Forest Blessing

id `5101307` · JP 森の祝福 · internal 森林祝福

Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

> Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 20 s | 700 |

  <details><summary>raw data</summary>

  element `510130702` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

## Kibo with this trait

- [Browdy](../kibo/Browdy.md) — fixed trait
- [Foundy](../kibo/Foundy.md) — fixed trait
- [Kinoka](../kibo/Kinoka.md) — fixed trait
