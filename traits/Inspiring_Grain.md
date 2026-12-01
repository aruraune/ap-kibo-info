# Inspiring Grain

[← traits](README.md)

## Inspiring Grain

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101405` · JP 鼓舞の穀粒 · internal 振奋谷粒

When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

> When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invigorating Fruit — When casting a special skill, partner and self recover 25% max HP and gain the "Small" Crit Boost effect.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510140503`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Partner and self restore 25% Max HP*
  - then applies element `510140502`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): and gain +10% Crit Rate for 5s;*
  - then applies element `510140503`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Partner and self restore 25% Max HP*
  - then applies element `510140502`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): and gain +10% Crit Rate for 5s;*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510140501` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Partner and self restore 25% Max HP*

  duration: none · damage: 15% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `510140503` (ConfigTDamageElementParams) · maxCount -1, combineType Coexist, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): and gain +10% Crit Rate for 5s;*

  duration: 5 s · amount: 400

  <details><summary>raw data</summary>

  element `510140502` (ConfigTChangePropertyElementParams) · maxCount -1, time 5000, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#400\|2#0`

  </details>

## Kibo with this trait

- [Graintarg](../kibo/Graintarg.md) — fixed trait
- [Grainy](../kibo/Grainy.md) — fixed trait
- [Grenard](../kibo/Grenard.md) — fixed trait
