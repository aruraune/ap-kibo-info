# Charge-Storing Core

[← traits](README.md)

## Charge-Storing Core

id `5101516` · JP 蓄電する芯 · internal 蓄变电芯

After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

> After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2200 |

  <details><summary>raw data</summary>

  element `510151602` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2200\|2#0`

  </details>

## Kibo with this trait

- [Larappo](../kibo/Larappo.md) — fixed trait
- [Larati](../kibo/Larati.md) — fixed trait
