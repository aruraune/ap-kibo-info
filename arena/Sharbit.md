# Sharbit — Kibo Arena

JP シャルビット · id `500081` · element Ice · tier 6 · race Fantasy, Spirit · role Burst

[← Sharbit](../kibo/Sharbit.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

<img src="../img/skill/tex_icon_petskill_503004_5.png" width="48" alt="">

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ice Spike - Damage — 20% - Ice Attribute - Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `503001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Ice Spear — Skill

<img src="../img/skill/tex_icon_petskill_503007_5.png" width="48" alt="">

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Ice Attribute) - Damage — 160% - Ice Attribute - Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50300311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Rhythm of Snow — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500081_01_5.png" width="48" alt="">

id `50008106` · JP 雪の律動 · internal 雪律 · element Ice

Rains 7 ice spears on the target in succession, dealing Ice DMG.

> Rains 7 ice spears on the target in succession, dealing Ice DMG equal to 78% of ATK per 1 spear.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Sharbit - Exclusive 1 - Lament of Winter - First hit damage - High launch — 72%*

  duration: none · damage: 78% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500081051` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#7800\|2#0\|7#10000`

  </details>

- **ICE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Sharbit - Exclusive 2 - Eternal Frost Curse - Ice RES decrease — 8%*

  duration: 20 s · amount: -800

  <details><summary>raw data</summary>

  element `500081052` (ConfigTChangePropertyElementParams) · time 20000, combineType Overlying, combineNumber 3, frequency 1, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-800\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`500081037` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020081` · JP 特性 · internal 碎冰

When dealing DMG to an enemy affected by "Freeze", deals additional Ice DMG and grants this Kibo "Icebreaker". Can stack. "Freeze": The target cannot act. "Icebreaker": Increases Ice DMG dealt and DEF Penetration.

> When dealing DMG to an enemy affected by "Freeze", deals additional Ice DMG equal to 2% of the target's Max HP and grants this Kibo "Icebreaker" (max 99 stacks). "Freeze": The target cannot act. "Icebreaker": Increases Ice DMG dealt by 2% and DEF Penetration by 2%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - trigger on attacking frozen target (ultimate trigger)*
  - condition 12 with param 50300012
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510200816`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Sharbit - trait - Ice Shatter Buff — Each stack increases ice element damage by 2% + DEF penetration by 2%*
  - then applies element `510200815`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Sharbit - Trait - Extra damage on hitting frozen enemies — 2% Max HP*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200811` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Sharbit - trait - Ice Shatter Buff — Each stack increases ice element damage by 2% + DEF penetration by 2%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200816` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 99, elementType BuffElement

  </details>

- **ICE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Own Ice element DMG increased by 2%*

  duration: -1 (as stored) · amount: 200

  <details><summary>raw data</summary>

  element `510200813` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 99, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Physical DMG penetration increased by 1%*

  duration: -1 (as stored) · amount: 200

  <details><summary>raw data</summary>

  element `510200814` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 99, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Sharbit - Trait - Extra damage on hitting frozen enemies — 2% Max HP*

  duration: none · damage: 2% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `510200815` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - trigger on attacking frozen target (skill trigger)*
  - condition 12 with param 50300012
  - condition 11 with param 13
  - then applies element `510200816`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Sharbit - trait - Ice Shatter Buff — Each stack increases ice element damage by 2% + DEF penetration by 2%*
  - then applies element `510200815`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Sharbit - Trait - Extra damage on hitting frozen enemies — 2% Max HP*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200818` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - stacks reach 50 — Visual*
  - condition 7 with param 510200816
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510200816]>49,10000,0)`
  - then applies element `510200810`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Sharbit - passive full 50 stacks visual*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200819` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - passive full 50 stacks visual*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200810` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>
