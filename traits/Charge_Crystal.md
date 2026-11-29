# Charge Crystal

[← traits](README.md)

## Charge Crystal

id `5101304` · JP チャージ結晶 · internal 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 30 s | 1.3% |

  <details><summary>raw data</summary>

  element `510130402` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#130\|2#0`

  </details>

## Kibo with this trait

- [Cobaltag](../kibo/Cobaltag.md) — fixed trait
- [Crimzol](../kibo/Crimzol.md) — fixed trait
- [Rubeetle](../kibo/Rubeetle.md) — fixed trait
- [Rubitz](../kibo/Rubitz.md) — fixed trait
- [Sapitz](../kibo/Sapitz.md) — fixed trait
- [Sapphiras](../kibo/Sapphiras.md) — fixed trait
