# Holy Punishment

[← traits](README.md)

## Holy Punishment

id `520171` · JP 聖なる懲戒 · internal 神圣惩戒

Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

> Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **LIGHT_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Reduce light resistance of enemies hit by exclusive skill by 4.3%, stacks up to 10 times, lasts 5s,*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | -140 |

  <details><summary>raw data</summary>

  element `520171002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-140\|2#0`

  </details>

## Kibo with this trait

- [Royle](../kibo/Royle.md) — fixed trait
