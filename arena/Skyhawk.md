# Skyhawk — Kibo Arena

JP スカイホーク · id `500065` · element Wind · tier 4 · race Unique, Feather · role Burst

[← Skyhawk](../kibo/Skyhawk.md) · [arena index](README.md)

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

## Gale Wingblade — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500065_01_2.png" width="48" alt="">

id `50006506` · JP 烈風の翼刃 · internal 风锐翼展 · element Wind

Charges forward quickly, dealing Wind DMG to enemies hit.

> Rushes forward across the battlefield, dealing Wind DMG equal to 638% of ATK to enemies.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Charge damage — 70%*

  duration: none · damage: 638% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500065007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#63800\|2#0\|7#10000`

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

<details><summary>visual-only effects (2)</summary>

`500065005` FreezeFrame, `600015` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020065` · JP 特性 · internal 风羽

After an allied Kibo uses a Special Skill, increases this Kibo's next Special Skill DMG. Continuously restores this Kibo's Energy while off-field.

> After an allied Kibo uses a Special Skill, increases this Kibo's next Special Skill DMG by 15%. Stacks up to 3 times and resets after this Kibo uses a Special Skill. While off-field, restores 25 Energy to this Kibo per second.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Hawkle - Trigger to clear DMG bonus after self casts skill*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510200657`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Hawkle - Immune to skill DMG increase*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200655` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Hawkle - Immune to skill DMG increase*

  duration: 0.1 s

  <details><summary>raw data</summary>

  element `510200657` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Windcutter Hawk - Skill damage increased*

  duration: -1 (as stored) · amount: 1500

  <details><summary>raw data</summary>

  element `510200656` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  duration: -1 (as stored) · amount: 25

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Hawkle - Trigger for next skill DMG increase after ally casts skill*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510200656`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Windcutter Hawk - Skill damage increased*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200654` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): HP decreased*

  duration: -1 (as stored) · amount: -8%

  <details><summary>raw data</summary>

  element `510200651` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-800\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Attack increased*

  duration: -1 (as stored) · amount: 30%

  <details><summary>raw data</summary>

  element `510200652` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>
