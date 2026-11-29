# Little Rascal

[← factors](README.md)

JP 悪戯っ子 · id `533802` · rarity 6 · type Target Debuffs

## Little Rascal

id `533802` · JP 悪戯っ子 · internal 捣蛋鬼

Every 10s, randomly applies a debuff to enemies for 16s: DEF -480, ATK -260, or All Elemental DMG Taken +10%.

> Every 10s, randomly applies a debuff to enemies for 16s: DEF -480, ATK -260, or All Elemental DMG Taken +10%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mischief — Every 10s, randomly apply one debuff to the target: Defense -70; Attack -200; All-Type Damage Reduction -1.0%*
  - then applies element `533802005`

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `533802001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Conditional Selection** · re-apply: coexist (共存)
  *Developer note (machine-translated): Random trigger*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |

  <details><summary>raw data</summary>

  element `533802005` (ConfigTConditionalSelectionElementParams) · combineType Coexist, exitBattleClear True, elementType ConditionalSelectionElement

  Lv1: valueParam `1#-100\|2#0`

  </details>

- **DEF flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Physical defense - 70*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -70 |

  <details><summary>raw data</summary>

  element `533802003` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-70\|2#0`

  </details>

- **DEF flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Attack - 200*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -200 |

  <details><summary>raw data</summary>

  element `533802004` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-200\|2#0`

  </details>

