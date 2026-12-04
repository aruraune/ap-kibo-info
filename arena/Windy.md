# Windy — Kibo Arena

JP ウィンディ · id `500126` · element Wind · tier 1 · race Fantasy, Elemental · role Support

[← Windy](../kibo/Windy.md) · [arena index](README.md)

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

## Wind Sprite's Gale — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500128_02_2.png" width="48" alt="">

id `50012605` · JP 風精の烈風 · internal 烈风 · element Wind

Conjures a tornado at the enemy's location, pulling in nearby enemies and dealing Wind DMG.

> Creates a gale around the enemy, pulling in nearby enemies and dealing Wind DMG equal to 76% of ATK 7 times.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): pull displacement*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `500127011` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Tempest - exclusive 2 - Gale Spiral — 17%*

  duration: none · damage: 76% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500126012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7600\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020128` · JP 特性 · internal 风蚀

When this Kibo's Special Skill hits an enemy, restores Energy to allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> When this Kibo's Special Skill hits an enemy, restores 10 Energy to allied Kibo on the field. While off-field, restores 25 Energy to this Kibo every second.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wind Spirit Idol - energy refund on skill hit*
  - condition 8 with param 310
  - then applies element `510201284`: **Sp** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Tempest - energy regen*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510201283` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Tempest - energy regen*

  duration: none · cooldown change (SetCoolDown): 1000%

  <details><summary>raw data</summary>

  element `510201284` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): HP increased by 30%*

  duration: -1 (as stored) · amount: 30%

  <details><summary>raw data</summary>

  element `5102102` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Trigger** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): Self exits field (trigger) — Triggers after casting ultimate*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `5102103`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Self exits field — 200%*

  duration: 114.514 s

  <details><summary>raw data</summary>

  element `5102104` (ConfigTTriggerElementParams) · combineType MutuallyExclusive, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Self exits field — 200%*

  duration: none · damage: 200% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `5102103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  </details>

- **Trigger** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): Twisting Cyclone 3 — Triggers on dealing skill damage*
  - condition 6 with param 206
  - then applies element `51020079`: **SPEED_RATIO flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Twisting Cyclone 3 — Movement speed reduced by 60%.*

  duration: 114.514 s

  <details><summary>raw data</summary>

  element `51020078` (ConfigTTriggerElementParams) · combineType MutuallyExclusive, combineNumber -1, elementType TriggerElement

  </details>

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Twisting Cyclone 3 — Movement speed reduced by 60%.*

  duration: 4 s · amount: -6000

  <details><summary>raw data</summary>

  element `51020079` (ConfigTChangePropertyElementParams) · time 4000, combineType Cover, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WIND_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Tempest - Wind Erosion - Wind RES down*

  duration: 10 s · amount: -600

  <details><summary>raw data</summary>

  element `510201281` (ConfigTChangePropertyElementParams) · time 10000, combineType Overlying, combineNumber 5, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-600\|2#0\|7#10000`

  </details>
