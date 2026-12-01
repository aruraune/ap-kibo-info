# Draphy — Kibo Arena

JP ドラフィ · id `500764` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

[← Draphy](../kibo/Draphy.md) · [arena index](README.md)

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

## Explosive Fireball — Skill

<img src="../img/skill/tex_icon_petskill_501016_1.png" width="48" alt="">

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flame Bomb - damage — 160%-Fire attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50100311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Barrage - Damage — 35% - fire attribute - magic*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50701316` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Blaze Barrage — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500766_01_1.png" width="48" alt="">

id `50076410` · JP 烈焔掃射 · internal 烈焰扫射 · element Fire Attribute

Hits enemies repeatedly, dealing Fire DMG. Enhances this skill once "Ragefire" reaches the required amount. "Ragefire": Increases the target's Max HP.

> Enemies caught in the sweep take up to 7.2% of this Kibo's Max HP as Fire Damage. The skill gains additional effects at these "Fury" thresholds: 60 stacks: The flames leave embers in their path. After the sweep, the embers explode, dealing additional Fire Damage equal to 14% of this Kibo's Max HP to enemies in range. 120 stacks: The additional effect deals Fire Damage that ignores DEF. 180 stacks: All damage from this skill is Fire Damage that ignores DEF. "Fury": Each stack increases the holder's Max HP by 1.5%.

**Cooldown in the Kibo Arena:** 4.133 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Max HP buff based on Dragon Rage stacks*

  duration: none

  <details><summary>raw data</summary>

  element `500766056` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Drablaze - Dragon Rage to HP conversion boost*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207669` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 200, elementType BuffElement

  </details>

- **MAXHP +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Drablaze - Dragon Rage - HP boost — Per stack*

  duration: -1 (as stored) · amount: 1.5%

  <details><summary>raw data</summary>

  element `510207668` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 200, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Drablaze - Remove Dragon Rage*

  duration: 3 s

  <details><summary>raw data</summary>

  element `510207664` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Drablaze - Dragon Rage*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207662` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 999, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flamethrower Damage — 20% Max HP*

  duration: none · damage: 7.2% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500764024` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#720\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Explosion - Damage — 11% Max HP*

  duration: none · damage: 14% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500764025` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Explosion - Damage (Enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  duration: none · damage: 14% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500764026` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flamethrower Damage (Enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  duration: none · damage: 7.2% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500764027` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#720\|2#0`

  </details>

<details><summary>visual-only effects (3)</summary>

`500764013` FreezeFrame, `500764017` FreezeFrame, `500764018` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020764` · JP 特性 · internal 龙怒

Accumulates "Smoldering Ragefire" whenever it takes DMG. Using a Kibo Special Skill consumes all accumulated "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP.

> Gains 1 stack of "Smoldering Ragefire" each time it takes DMG. Using a Kibo Special Skill consumes all "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP by 1.5% per 1 stack.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): [Arena] Drablaze - Trigger on hit — Add Dragon Rage status*
  - then applies element `510207662`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Drablaze - Dragon Rage*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207661` (ConfigTTriggerElementParams) · combineType MutuallyExclusive, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Drablaze - Dragon Rage*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207662` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 999, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blaze Dragonling - Stacks reach 120 — Modify ultimate to Enhancement Level 2*
  - condition 7 with param 510207669
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510207669]>119,10000,0)`
  - then applies element `510207645`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blaze Dragonling - Switch Ultimate 2 — Switch to Enhancement Level 2 form*
  - then applies element `510207623`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 120 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207642` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blaze Dragonling - Switch Ultimate 2 — Switch to Enhancement Level 2 form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207645` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 120 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207623` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blaze Dragonling - Stacks reach 180 — Modify ultimate to Enhancement Level 3*
  - condition 7 with param 510207669
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510207669]>179,10000,0)`
  - then applies element `510207646`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blaze Dragonling - Switch Ultimate 3 — Switch to Enhancement Level 3 form*
  - then applies element `510207624`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Passive fully stacked 180 display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207643` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blaze Dragonling - Switch Ultimate 3 — Switch to Enhancement Level 3 form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207646` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Passive fully stacked 180 display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207624` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blaze Hatchling - stacks reach 60 — Modify ultimate to Enhancement Level 1*
  - condition 7 with param 510207669
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510207669]>59,10000,0)`
  - then applies element `510207644`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blaze Hatchling - switch ultimate to enhanced level 1 form — Switch to Enhancement Level 1 form*
  - then applies element `510207622`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 60 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207641` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blaze Hatchling - switch ultimate to enhanced level 1 form — Switch to Enhancement Level 1 form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207644` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 60 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207622` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blaze Inferno Dragon - Passive activation trigger*

  duration: 0.1 s

  <details><summary>raw data</summary>

  element `510207666` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **MAXHP +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Drablaze - Dragon Rage - HP boost — Per stack*

  duration: -1 (as stored) · amount: 1%

  <details><summary>raw data</summary>

  element `510207665` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 999, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Drablaze - Remove Dragon Rage*

  duration: 3 s

  <details><summary>raw data</summary>

  element `510207664` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>
