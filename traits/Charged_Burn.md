# Charged Burn

[← traits](README.md)

## Charged Burn

id `520168` · JP チャージ燃焼 · internal 蓄力燃烧

20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

> 20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - main element — Trigger on battle start*
  - then applies element `520168002`
  - then applies element `520168004`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520168001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - trigger 1 — Triggers at 20s*
  - then applies element `520168003`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520168002` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn-Effect 1 — Crit rate increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `520168003` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - trigger 2 — Triggers at 40s*
  - then applies element `520168005`
  - then applies element `520168006`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520168004` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - Effect 2 — Crit rate increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1000 |

  <details><summary>raw data</summary>

  element `520168005` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - clear effect*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `520168006` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Kibo with this trait

- [Bomark](../kibo/Bomark.md) — fixed trait
- [Maelshark](../kibo/Maelshark.md) — fixed trait
- [Rageshark](../kibo/Rageshark.md) — fixed trait
