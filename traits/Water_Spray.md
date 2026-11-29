# Water Spray

[← traits](README.md)

## Water Spray

id `5101308` · JP 飛び散る水しぶき · internal 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 290 |

  <details><summary>raw data</summary>

  element `510130802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#290\|2#0`

  </details>

## Kibo with this trait

- [Bluda](../kibo/Bluda.md) — fixed trait
- [Blue Signa](../kibo/Blue_Signa.md) — fixed trait
- [Kaea](../kibo/Kaea.md) — fixed trait
