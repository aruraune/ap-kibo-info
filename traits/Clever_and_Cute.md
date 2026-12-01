# Clever and Cute

[← traits](README.md)

## Clever and Cute

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): On entry, ATK increased by 30% for 5s.*
  - then applies element `510151401`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*
  - then applies element `510151402`: **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510151403` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*

  duration: 16 s · amount: 14%

  <details><summary>raw data</summary>

  element `510151401` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  duration: 16 s · amount: 1400

  <details><summary>raw data</summary>

  element `510151402` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

## Kibo with this trait

- [Foley](../kibo/Foley.md) — fixed trait
- [Lindy](../kibo/Lindy.md) — fixed trait
- [Phantomfly](../kibo/Phantomfly.md) — fixed trait
- [Sharbit](../kibo/Sharbit.md) — fixed trait
- [Snowbow](../kibo/Snowbow.md) — fixed trait
- [Snowmy](../kibo/Snowmy.md) — fixed trait
- [Tangtang](../kibo/Tangtang.md) — fixed trait
- [Udda](../kibo/Udda.md) — fixed trait
