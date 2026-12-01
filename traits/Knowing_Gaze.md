# Knowing Gaze

[← traits](README.md)

## Knowing Gaze

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101642` · JP 知恵の眼差し · internal 睿智眼神

When using a Kibo Special Skill, has a 20% chance to gain "Remarkable Intellect", increasing the DMG of this use of the skill by 20%.

> When using a Kibo Special Skill, has a 20% chance to gain "Remarkable Intellect", increasing the DMG of this use of the skill by 20%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510164207`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Super Luck adds triggers to self and partner — Add integration buff at start*
  - then applies element `510164205`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Super Luck - Super Wisdom — Super Wisdom tells me to use Super Power*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510164201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Super Luck adds triggers to self and partner — Add integration buff at start*

  duration: 4 s

  <details><summary>raw data</summary>

  element `510164207` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, exitBattleClear True, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Super Luck integration buff*

  duration: 16 s

  <details><summary>raw data</summary>

  element `510164203` (ConfigTBuffElementParams) · time 16000, combineType Cover, combineNumber 1, exitBattleClear True, elementType BuffElement

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Super Luck - Light Attribute Damage Boost — Light Attribute Damage Amplification increased by 15%*

  duration: 16 s · amount: 1500

  <details><summary>raw data</summary>

  element `510164204` (ConfigTChangePropertyElementParams) · time 16000, combineType Cover, combineNumber 1, frequency -1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Super Luck - Crit Damage Boost — Crit Damage increased by 15%*

  duration: 16 s · amount: 1500

  <details><summary>raw data</summary>

  element `510164206` (ConfigTChangePropertyElementParams) · time 16000, combineType Cover, combineNumber 1, frequency -1, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Super Luck - Super Wisdom — Super Wisdom tells me to use Super Power*

  duration: 16 s · amount: 20%

  <details><summary>raw data</summary>

  element `510164205` (ConfigTChangePropertyElementParams) · time 16000, combineType Cover, combineNumber 1, frequency -1, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0`

  </details>

## Kibo with this trait

- [Yellow Albi](../kibo/Yellow_Albi.md) — fixed trait
- [Yellowda](../kibo/Yellowda.md) — fixed trait
