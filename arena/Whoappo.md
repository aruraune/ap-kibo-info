# Whoappo — Kibo Arena

JP ホワッポ · id `500358` · element Wind, Wood Attribute · tier 4 · race Fantasy, Spirit · role Healing

[← Whoappo](../kibo/Whoappo.md) · [arena index](README.md)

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

## Energy Shot — Skill

<img src="../img/skill/tex_icon_petskill_505001_4.png" width="48" alt="">

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Energy Orb - damage — 160%-Wood element-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50500312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Energy Orb Rework - damage — 12.5% - Wood attribute - Magic*

  duration: none · damage: 12.5% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50513101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Downy Ward — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500358_01_2.png" width="48" alt="">

id `50035805` · JP わた毛の守り · internal 风绒守护 · element Wind

Grants allied Kibo on the field effects that continuously restore HP and Energy. Both effects stack.

> Grants allied Kibo on the field continuous healing for 12s, restoring 0.3% of their respective Max HP 1 time per second. Max 3 stacks. Also grants allied Kibo continuous Energy recovery for 12s, restoring 6 Energy 1 time per second. Max 3 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Popoty Guard Buff - Energy Restore Trigger*
  - then applies element `500358014`: **Sp** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Popoty Guard buff - energy regen*

  duration: 12.1 s

  <details><summary>raw data</summary>

  element `500358013` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber 3, elementType TriggerElement

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Popoty Guard buff - energy regen*

  duration: none · cooldown change (SetCoolDown): 600%

  <details><summary>raw data</summary>

  element `500358014` (ConfigTSpElementParams) · combineType Coexist, combineNumber 999999, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#6\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Popoty Guard Buff - Heal Trigger*
  - then applies element `500358007`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Popoty Guard buff - recovery*

  duration: 12.1 s

  <details><summary>raw data</summary>

  element `500358010` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber 3, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Popoty Guard buff - recovery*

  duration: none · damage: 0.3% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `500358007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber 99999, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#30\|2#0\|7#10000`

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

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020358` · JP 特性 · internal 播种

Increases the ATK of allied Kibo on the field.

> Increases ATK of allied Kibo on the field by 12%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fluffy Cloud - Passive Attack Buff Aura*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510203581` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fluffcloud - passive attack boost — Attack +20%*

  duration: -1 (as stored) · amount: 12%

  <details><summary>raw data</summary>

  element `510203582` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1200\|2#0\|7#10000`

  </details>
