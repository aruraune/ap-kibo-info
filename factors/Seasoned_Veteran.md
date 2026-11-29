# Seasoned Veteran

[← factors](README.md)

JP 百戦錬磨 · id `533820` · rarity 6 · type Damage Boost

## Seasoned Veteran

id `533820` · JP 百戦錬磨 · internal 越战越勇

When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

> When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Using a skill grants the character Crit DMG +1.2% for 10s, stacking up to 5 times — Flash*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - condition 11 with param 13
  - then applies element `533820002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `533820001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Character crit damage +1.2%, lasts 10s, stacks up to 5 times — Flash*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 120 |

  <details><summary>raw data</summary>

  element `533820002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#120\|2#0`

  </details>

