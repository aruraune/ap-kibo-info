# Draforg — Kibo Arena

JP ドラフォルグ · id `500765` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

[← Draforg](../kibo/Draforg.md) · [arena index](README.md)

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

## Draforg's Blaze — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500766_01_1.png" width="48" alt="">

id `50076510` · JP ドラフォルグの烈火 · internal 炽焰煌煌 · element Fire Attribute

Hits enemies repeatedly, dealing Fire DMG. Enhances this skill once "Ragefire" reaches the required amount. "Ragefire": Increases the target's Max HP.

> Breathes scorching dragonfire across the enemy's area, dealing up to 14.4% of this Kibo's Max HP as Fire DMG. "Ragefire" enhances this skill at the following stack thresholds: 60 stacks: Adds an effect. Dragonfire leaves embers along its path. After the sweep, they explode, dealing additional Fire DMG equal to 16% of this Kibo's Max HP to enemies in the area. 120 stacks: The additional effect deals Fire DMG that ignores DEF. 180 stacks: All DMG becomes Fire DMG that ignores DEF. "Ragefire": Increases the bearer's Max HP by 1.5% per 1 stack.

**Cooldown in the Kibo Arena:** 5.26 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flamethrower Damage — 10% Max HP*

  duration: none · damage: 7.2% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500765076` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#720\|2#0`

  </details>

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
  *Developer note (machine-translated): [Arena] Explosion - Damage — 70%*

  duration: none · damage: 16% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500765080` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1600\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Explosion - Damage (Enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  duration: none · damage: 16% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500765081` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1600\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flamethrower Damage (Enhanced True Damage) — Due to functional limitations, True Damage cannot receive some damage bonuses; for now, implement True Damage via 100% Defense Penetration*

  duration: none · damage: 7.2% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500765077` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#720\|2#0`

  </details>

<details><summary>visual-only effects (5)</summary>

`500765058` FreezeFrame, `500765067` FreezeFrame, `500765061` FreezeFrame, `500765062` Fx, `500765071` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020765` · JP 特性 · internal 龙怒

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
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Stacks reach 60 — Modify ultimate to Enhancement Level 1*
  - condition 7 with param 510207669
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510207669]>59,10000,0)`
  - then applies element `510207648`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Switch Ultimate Enhancement Level 1 form — Switch to Enhancement Level 1 form*
  - then applies element `510207622`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 60 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207647` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Switch Ultimate Enhancement Level 1 form — Switch to Enhancement Level 1 form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207648` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 60 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207622` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Stacks reach 120 — Modify ultimate to Enhancement Level 2*
  - condition 7 with param 510207669
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510207669]>119,10000,0)`
  - then applies element `510207650`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Switch Ultimate 2 — Switch to Enhancement Level 2 form*
  - then applies element `510207623`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 120 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207649` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Switch Ultimate 2 — Switch to Enhancement Level 2 form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207650` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Fully stacked 120 passive display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207623` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Stacks reach 180 — Modify ultimate to Enhancement Level 3*
  - condition 7 with param 510207669
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510207669]>179,10000,0)`
  - then applies element `510207621`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Switch Ultimate 3 — Switch to Enhancement Level 3 form*
  - then applies element `510207624`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Passive fully stacked 180 display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207620` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Switch Ultimate 3 — Switch to Enhancement Level 3 form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207621` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blazing Radiance Dragon - Passive fully stacked 180 display*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510207624` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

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
