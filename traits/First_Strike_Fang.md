# First Strike Fang

[← traits](README.md)

## First Strike Fang

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101306` · JP 先制の牙 · internal 先制之牙

After entering combat, increases DEF Penetration by 40% for 16s.

> After entering combat, increases DEF Penetration by 40% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Add trigger to monster*
  - then applies element `510130601`: **PERPIERCING flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Priority Fang — Against targets with HP above 70%, defense penetration increased by 30%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130605` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Priority Fang — Against targets with HP above 70%, defense penetration increased by 30%*

  duration: 16 s · amount: 4000

  <details><summary>raw data</summary>

  element `510130601` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#4000\|2#0`

  </details>

## Kibo with this trait

- [Luporime](../kibo/Luporime.md) — fixed trait
- [Salamand](../kibo/Salamand.md) — fixed trait
- [Snowpup](../kibo/Snowpup.md) — fixed trait
- [Ysgar](../kibo/Ysgar.md) — fixed trait
