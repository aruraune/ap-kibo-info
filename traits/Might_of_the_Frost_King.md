# Might of the Frost King

[← traits](README.md)

## Might of the Frost King

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101643` · JP 極寒の王威 · internal 极寒王威

When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

> When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Glacier Curse - Trigger*
  - condition 8 with param 310
  - condition 8 with param 309
  - condition 8 with param 311
  - then applies element `520201028`: **ICE_DEFENSE flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Glacier Curse - Ice element resistance down — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*
  - then applies element `520201031`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Frozen Curse - Freeze Trigger*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520201027` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ICE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Glacier Curse - Ice element resistance down — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*

  duration: 16 s · amount: min(-270, -50 − 14.67% of base MASTERY[4] of source)

  <details><summary>raw data</summary>

  element `520201028` (ConfigTChangePropertyElementParams) · time 16000, combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#-1467\|2#-270\|7#10000\|8#-50`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Glacier Curse - Freeze for 2s*

  duration: 2 s

  <details><summary>raw data</summary>

  element `520201029` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Frozen Curse - Freeze Trigger*
  - condition 12 with param 520201031

  duration: 0.1 s

  <details><summary>raw data</summary>

  element `520201031` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

## Kibo with this trait

- [Jadeion](../kibo/Jadeion.md) — fixed trait
