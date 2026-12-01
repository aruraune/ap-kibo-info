# Charged Burn

[← traits](README.md)

## Charged Burn

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520168` · JP チャージ燃焼 · internal 蓄力燃烧

20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

> 20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - main element — Trigger on battle start*
  - then applies element `520168002`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - trigger 1 — Triggers at 20s*
  - then applies element `520168004`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - trigger 2 — Triggers at 40s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520168001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - trigger 1 — Triggers at 20s*
  - then applies element `520168003`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn-Effect 1 — Crit rate increased*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520168002` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn-Effect 1 — Crit rate increased*

  duration: -1 (as stored) · amount: 500

  <details><summary>raw data</summary>

  element `520168003` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - trigger 2 — Triggers at 40s*
  - then applies element `520168005`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - Effect 2 — Crit rate increased*
  - then applies element `520168006`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - clear effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520168004` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - Effect 2 — Crit rate increased*

  duration: -1 (as stored) · amount: 1000

  <details><summary>raw data</summary>

  element `520168005` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - clear effect*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `520168006` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Kibo with this trait

- [Maelshark](../kibo/Maelshark.md) — fixed trait
- [Puffershark](../kibo/Puffershark.md) — fixed trait
- [Rageshark](../kibo/Rageshark.md) — fixed trait
