# Heidi — Kibo Arena

JP ハイディ · id `500544` · element Wind, Light · tier 6 · race Unique, Beast · role Support

[← Heidi](../kibo/Heidi.md) · [arena index](README.md)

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

## Wing Attack — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500544_01_2.png" width="48" alt="">

id `50054404` · JP 翼の攻撃 · internal 羽翼攻击 · element Wind

Fires feathers ahead, dealing Wind DMG and restoring this Kibo's Energy.

> Fires 6 feathers ahead, dealing Wind DMG equal to 60% of ATK per 1 feather. Restores 100 Energy to this Kibo.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wingriff - ultimate energy recovery*

  duration: none · cooldown change (SetCoolDown): 10000%

  <details><summary>raw data</summary>

  element `500056012` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wing Attack - bullet damage — Wind attribute damage*

  duration: none · damage: 60% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500544003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Heidi Snowflower - Ultimate energy restore*

  duration: none · cooldown change (SetCoolDown): 10000%

  <details><summary>raw data</summary>

  element `500544005` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020056` · JP 特性 · internal 狂风不息

Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used. Can stack. At certain stack counts, "Stored Wind" enhances that Kibo Special Skill. "Stored Wind": Each 1 stack increases the holder's Kibo Special Skill DMG and Energy recovery.

> Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used (max 20 stacks). At certain stack counts, "Stored Wind" enhances that Kibo Special Skill: 5 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 10 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 15 stacks: All DMG dealt gains 20% DEF Penetration. "Stored Wind": Each 1 stack increases Kibo Special Skill DMG by 1.5% and Energy recovery by 10%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffin - Relentless Gale - buff trigger*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510200561`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - skill damage increase*
  - then applies element `510200570`: **Sp** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Windwing Griffon - Ceaseless Gale - Skill energy regen (actual increase)*
  - then applies element `510200562`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - skill energy recovery increase (stacks only)*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200563` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - skill damage increase*

  duration: -1 (as stored) · amount: 150

  <details><summary>raw data</summary>

  element `510200561` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 20, frequency 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#150\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffon - Ceaseless Gale - Skill energy regen (actual increase)*

  duration: none · cooldown change (SetCoolDown): 1000 × ELEMENT_LAYERS[510200562] of target%

  <details><summary>raw data</summary>

  element `510200570` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 115 `target.ELEMENT_LAYERS[H]*I`

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - skill energy recovery increase (stacks only)*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200562` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 20, elementType BuffElement

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffin - Relentless Gale - tornado trigger *1*
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510200562]>4,10000,0)`
  - chance roll: formula 1008 `IF(self.ELEMENT_LAYERS[L]<M,G,0)` → `IF(self.ELEMENT_LAYERS[510200562]<10,10000,0)`
  - condition 13 with param 500056012

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200568` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffin - Relentless Gale - buff max-stack trigger*
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510200562]>19,10000,0)`
  - condition 13 with param 510200562
  - then applies element `510200560`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Windwing Griffin - Relentless Gale - buff max-stack effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200569` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffin - Relentless Gale - buff max-stack effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200560` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffin - Relentless Gale - tornado trigger *2*
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510200562]>9,10000,0)`
  - condition 13 with param 500056012

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200565` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffin - Relentless Gale - 20-stack defense penetration trigger*
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510200562]>14,10000,0)`
  - then applies element `510200567`: **PERPIERCING flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - defense penetration*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200566` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - defense penetration*

  duration: -1 (as stored) · amount: 2000

  <details><summary>raw data</summary>

  element `510200567` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, frequency 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - damage*

  duration: none · damage: 40% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510200564` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>
