# Kirami — Kibo Arena

JP キラミィ · id `500117` · element Light · tier 4 · race Unique, Beast · role Attack

[← Kirami](../kibo/Kirami.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508022_8.png" width="48" alt="">

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Light Missile - Damage — 20%-Light Attribute-Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `501001103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Light Orb Follow-Up — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508011_8.png" width="48" alt="">

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Big Light Orb-Damage — 160%-Light Attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `508005101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Torrent of Starlight — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500118_01_8.png" width="48" alt="">

id `50011704` · JP 星灯りの奔流 · internal 星光迸发 · element Light

Fires a barrage of starlight shots, dealing Light DMG to enemies. Deals additional DMG based on the target's "Corrosion" stacks. "Corrosion": Deals Non-elemental DMG and True DMG to the target every 1s.

> Releases all stored starlight and fires starlight projectiles at enemies, dealing up to 287% of ATK as Light DMG. When it hits an enemy afflicted with "Corrosion", deals additional Light DMG equal to 20% of ATK per 1 stack of "Corrosion". "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the bearer's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Cooldown in the Kibo Arena:** 7.35 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive skill damage (small) — 10%*

  duration: none · damage: 25% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500117010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive - additional damage based on the number of [Corrosion] stacks on the enemy (small) — For each Corrosion stack, additionally add damage equal to 5% of own physical attack*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2000/10000`

  <details><summary>raw data</summary>

  element `500117013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2000\|2#0\|7#500360317\|9#2000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive skill damage (large) — 60%*

  duration: none · damage: 62% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500117011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive - additional damage based on the number of [Corrosion] stacks on the enemy (large) — For each Corrosion stack, additionally add damage equal to 10% of own physical attack*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2000/10000`

  <details><summary>raw data</summary>

  element `500117014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2000\|2#0\|7#500360317\|9#2000`

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020753` · JP 特性 · internal 星落

Dealing DMG to an enemy has a chance to inflict "Corrosion". Continuously restores this Kibo's Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Dealing DMG to an enemy has a 30% chance to inflict "Corrosion". While off-field, restores 25 Energy to this Kibo every second. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] - Falling Star Cat - chance to apply Corrosion on attack — On attack hit, 30% chance to inject Corrosion into the target*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>7000,1,0)` = **29.99%** chance
  - condition 4 with param 1
  - then applies element `500360317`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Corrosion — Within 10s, deals 0.4% max HP damage per second, 20% of which is true damage*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510753001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion — Within 10s, deals 0.4% max HP damage per second, 20% of which is true damage*

  duration: 10 s

  <details><summary>raw data</summary>

  element `500360317` (ConfigTBuffElementParams) · time 10000, combineType Overlying, combineNumber 20, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion base trigger — Triggers once every 1s*
  - then applies element `500360321`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Corrosion damage - non-true damage — Damage of 0.32% max HP*
  - then applies element `500360322`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Corrosion damage - true damage — True damage of 0.08% max HP*

  duration: 114.514 s

  <details><summary>raw data</summary>

  element `500360320` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - non-true damage — Damage of 0.32% max HP*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*32/10000`

  <details><summary>raw data</summary>

  element `500360321` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - true damage — True damage of 0.08% max HP*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*8/10000`

  <details><summary>raw data</summary>

  element `500360322` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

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
