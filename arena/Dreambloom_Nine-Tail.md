# Dreambloom Nine-Tail — Kibo Arena

JP 夢華の九尾 · id `500611` · element Fire Attribute, Wind · tier 6 · race Unique, Beast · role Support

[← Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

<img src="../img/skill/tex_icon_petskill_501001_1.png" width="48" alt="">

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Final] Fireball-Damage — 20% - Fire attribute - Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `501001102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - damage — 17%-Fire attribute-Magic*

  duration: none · damage: 17% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50701315` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn buff*

  duration: 6 s

  <details><summary>raw data</summary>

  element `51000117` (ConfigTBuffElementParams) · time 6000, combineType Overlying, combineNumber 3, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn - Damage Trigger — Triggers every 0.5s*
  - then applies element `51000108`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Flame Scatter - Burn Damage — 10% - Fire element*

  duration: 6 s

  <details><summary>raw data</summary>

  element `51000109` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 3, exitBattleClear True, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn Damage — 10% - Fire element*

  duration: none · damage: 10% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `51000108` (ConfigTDamageElementParams) · combineType Coexist, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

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

## Crimson Duskfire — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500611_01_1.png" width="48" alt="">

id `50061105` · JP 緋霞熾炎 · internal 绯霞炽炎 · element Fire Attribute

Gathers flames and deals Fire DMG to enemies. While "Interwoven Bonds" is active, also fires spiritfox flames for Fire DMG. "Interwoven Bonds": Further increases Fire DMG dealt.

> Gathers 9 spirit fox flames to attack enemies, dealing up to 540% of ATK as Fire DMG. While "Interwoven Bonds" is active, fires 3 additional enhanced spirit fox flames, dealing up to 273% of ATK as Fire DMG. "Interwoven Bonds": The bearer deals an additional 20% Fire DMG.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dreambloom Nine-Tail - Crimson Blaze Fireball - Damage — 35% - fire attribute - magic*

  duration: none · damage: 60% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500611004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dreambloom Nine-Tail - Crimson Blaze Fireball - Damage — 35% - fire attribute - magic*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500611000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Crimson Spirit Flame - Enhanced Bullet Explosion Damage — 35% - fire attribute - magic*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500611002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Crimson Spirit Flame - Enhanced Bullet Explosion Damage — 35% - fire attribute - magic*

  duration: none · damage: 91% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500611005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#9100\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600014` Fx, `600017` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020611` · JP 特性 · internal 结缘

Each use of a Kibo Special Skill grants "Bond" to allied Kibo. Can stack. "Bond": Increases Fire DMG dealt. At 9 stacks, grants "Interwoven Bonds". "Interwoven Bonds": Further increases Fire DMG dealt.

> Each use of a Kibo Special Skill grants allied Kibo 3 stacks of "Bond". "Bond": Increases the bearer's Fire DMG by 3% per 1 stack. Lasts 16s, max 9 stacks. At 9 stacks, also gains "Interwoven Bonds" for 16s. "Interwoven Bonds": The bearer deals an additional 20% Fire DMG.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Immune to Overworld Bond effect*

  duration: 300 s

  <details><summary>raw data</summary>

  element `510206110` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] Effect - Fire Attribute Damage Increase — 0.3% + (0.18% per 100 own Tuning Strength), up to 3%*

  duration: -1 (as stored) · amount: min(300, 30 + 18% of base MASTERY[4] of source)

  <details><summary>raw data</summary>

  element `520174002` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed!] Effect - Fire Attribute Damage Increase — 5%*

  duration: -1 (as stored) · amount: 500

  <details><summary>raw data</summary>

  element `520174003` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Dreamhua Nine-Tails Bond - trigger — After casting ultimate, stack [Bond]*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510206112`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Bond - [Bond] buff*
  - then applies element `510206112`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Bond - [Bond] buff*
  - then applies element `510206112`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Bond - [Bond] buff*
  - then applies element `510206112`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Bond - [Bond] buff*
  - then applies element `510206112`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Bond - [Bond] buff*
  - then applies element `510206112`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Bond - [Bond] buff*
  - then applies element `510206114`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Dreamhua Nine-Tails - Bond - detect stack count trigger - 9 stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510206111` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Bond - [Bond] buff*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510206112` (ConfigTBuffElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 9, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Bond - [Bond] Effect - Fire Attribute Damage Increase — 3%*

  duration: -1 (as stored) · amount: 300

  <details><summary>raw data</summary>

  element `510206118` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Dreamhua Nine-Tails - Bond - detect stack count trigger - 9 stacks*
  - condition 7 with param 510206112
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510206112]>8,10000,0)`
  - then applies element `510206116`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Bond - [Bond Formed] buff*
  - then applies element `510206115`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Bond - bond formed switches ultimate sub-skill - Dreamhua Nine-Tails — Switch to enhanced form*
  - then applies element `510206104`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] Tail Visual - Menghua Nine-Tailed Fox*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510206114` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Bond - [Bond Formed] buff*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510206116` (ConfigTBuffElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Bond - [Bond Formed!] Effect - Fire Attribute Damage Increase — 20%*

  duration: -1 (as stored) · amount: 2000

  <details><summary>raw data</summary>

  element `510206119` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Bond - bond formed switches ultimate sub-skill - Dreamhua Nine-Tails — Switch to enhanced form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510206115` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] Tail Visual - Menghua Nine-Tailed Fox*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510206104` (ConfigTBuffElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dreambloom Nine-Tail - Crimson Blaze Fireball - Damage — 35% - fire attribute - magic*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500611000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Trigger — After casting ultimate or normal skill, stack 1 layer of [Bond]*
  - condition 11 with param 13
  - condition 11 with param 15
  - then applies element `520174004`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff*
  - then applies element `520174004`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174004` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 9, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>0,10000,0)`
  - then applies element `520174009`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*
  - then applies element `520174006`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174005` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174009` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>3,10000,0)`
  - then applies element `520174010`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*
  - then applies element `520174007`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174006` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174010` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (1-3 stacks)*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `520174015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*
  - condition 13 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>6,10000,0)`
  - then applies element `520174011`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*
  - then applies element `520174008`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174007` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174011` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (4-6 stacks)*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `520174016` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>8,10000,0)`
  - then applies element `520174012`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] buff*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174008` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] buff*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174012` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Bond Formed Tail Visual Trigger - Menghua Nine-Tailed Fox*
  - condition 7 with param 520174012
  - then applies element `520174021`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] Tail Visual - Menghua Nine-Tailed Fox*
  - then applies element `520174025`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - Bond Formed Switch Ultimate Sub-skill - Menghua Nine-Tailed Fox — Switch to enhanced form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174018` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] Tail Visual - Menghua Nine-Tailed Fox*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174021` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Bond Formed Switch Ultimate Sub-skill - Menghua Nine-Tailed Fox — Switch to enhanced form*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174025` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>
