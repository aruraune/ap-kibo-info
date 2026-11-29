# Might of the Frost King

[← traits](README.md)

## Might of the Frost King

id `5101643` · JP 極寒の王威 · internal 极寒王威

When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

> When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Glacier Curse - Trigger*
  - condition 8 with param 310
  - condition 8 with param 309
  - condition 8 with param 311
  - then applies element `520201028`
  - then applies element `520201031`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520201027` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ICE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Glacier Curse - Ice element resistance down — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(-270, -50 − 14.67% of base MASTERY of source) |

  <details><summary>raw data</summary>

  element `520201028` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#-1467\|2#-270\|7#10000\|8#-50`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Glacier Curse - Freeze for 2s*

  | Lv | duration |
  |---|---|
  | 1 | 2 s |

  <details><summary>raw data</summary>

  element `520201029` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

## Kibo with this trait

- [Jadeion](../kibo/Jadeion.md) — fixed trait
