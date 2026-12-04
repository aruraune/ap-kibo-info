# Kukul — Kibo Arena

JP クックル · id `500305` · element Wind, Water · tier 6 · race Unique, Feather · role Attack

[← Kukul](../kibo/Kukul.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

<img src="../img/skill/tex_icon_petskill_504018_2.png" width="48" alt="">

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind bullet - damage — 20%-Wind attribute-Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50400511` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Wind Blade — Skill

<img src="../img/skill/tex_icon_petskill_504014_2.png" width="48" alt="">

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind Blade - Damage — 160% - Wind Attribute - Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50100312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Great Whirlwind — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500306_02_2.png" width="48" alt="">

id `50030505` · JP 大旋風 · internal 大风旋 · element Wind

Creates a storm field, dealing Wind DMG to enemies inside and inflicting "Armor Break". Can stack. When the field expires, removes "Armor Break" from enemies and deals Wind DMG based on the number of stacks removed. "Armor Break": Increases the target's DMG Taken.

> Creates a storm field, dealing up to 380% of ATK as Wind DMG and applying 1 stack of "Armor Break" to enemies inside (max 150 stacks, lasts 15s). When the field expires, removes all stacks of "Armor Break" from enemies inside and deals Wind DMG equal to 25% of ATK per 1 stack. "Armor Break": Increases the target's DMG Taken by 1%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - burst — 10%*

  duration: none · damage: 220% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500305007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#22000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - spear pull — 36%*

  duration: none · damage: 25% of ELEMENT_LAYERS[500518022] of target

  <details><summary>raw data</summary>

  element `500305012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 113 `(target.ELEMENT_LAYERS[H])*I/10000`

  Lv1: valueParam `7#10000\|8#500518022\|9#2500`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Self*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `750` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Energy recovery amplification*

  duration: -1 (as stored) · amount: 40

  <details><summary>raw data</summary>

  element `751` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 5, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · time -1, combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - damage over time — 10%*

  duration: none · damage: 40% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500305005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): General-stackable vulnerability*

  duration: 15 s · amount: -10000% of ELEMENT_LAYERS[500518022] of target

  <details><summary>raw data</summary>

  element `500518022` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Overlying, combineNumber 150, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 115 `target.ELEMENT_LAYERS[H]*I`

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Reduce enemy wind resistance — 10%*

  duration: 10 s · amount: -1000

  <details><summary>raw data</summary>

  element `500305011` (ConfigTChangePropertyElementParams) · time 10000, combineType Cover, combineNumber 1, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020306` · JP 特性 · internal 柔软躯体

Reduces Max HP and increases Kibo Special Skill DMG. Continuously restores this Kibo's Energy while waiting to be deployed.

> Reduces this Kibo's Max HP by 10% and increases Kibo Special Skill DMG by 10%. While off-field, restores 25 Energy to this Kibo every second.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): HP Reduced by 10%*

  duration: -1 (as stored) · amount: -10%

  <details><summary>raw data</summary>

  element `510203061` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): Skill Damage Increase*

  duration: -1 (as stored) · amount: 1000

  <details><summary>raw data</summary>

  element `510203062` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Immune to Charge*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  duration: -1 (as stored) · amount: 25

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`: **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  duration: 1 s

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>
