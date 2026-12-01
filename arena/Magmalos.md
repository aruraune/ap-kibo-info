# Magmalos — Kibo Arena

JP マグマロス · id `500085` · element Fire Attribute, Earth · tier 4 · race Unique, Beast · role Support

[← Magmalos](../kibo/Magmalos.md) · [arena index](README.md)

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

## Stone Throw — Skill

<img src="../img/skill/tex_icon_petskill_506005_3.png" width="48" alt="">

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Throw - Damage — 160%-Earth attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50600312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Scorching Meteor — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500083_02_1.png" width="48" alt="">

id `50008510` · JP 灼熱の隕星 · internal 炽火陨星 · element Fire Attribute

Slams enemies and sets the area alight, dealing Fire DMG and Taunting enemies in range.

> Curls into a ball and charges enemies, dealing Fire DMG equal to 153% of ATK 3 times and Taunting enemies in the area for 6s. Sets the area ablaze for 5s, dealing Fire DMG equal to 50% of ATK to enemies every second.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 2 Rolling Meteor - Explosion Damage — 100%*

  duration: none · damage: 458% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500085048` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#45800\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Exclusive 2 Rolling Ball Meteor - Taunt — 4s*

  duration: 6 s

  <details><summary>raw data</summary>

  element `500085047` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 2 Rolling Meteor - Burn Damage — 35%*

  duration: none · damage: 50% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500085051` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020085` · JP 特性 · internal 熔岩护甲

Increases DEF each time it takes DMG. Can stack.

> Each time it takes DMG, increases DEF by 12% (lasts 6s, max 3 stacks).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): [Arena] Lava Armadillo - Tenacity — Triggers when attacked*
  - then applies element `510200852`: **DEF +%** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Lava Armadillo - Tenacity - Defense Up — 7%, max 3 stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200851` (ConfigTTriggerElementParams) · combineType MutuallyExclusive, combineNumber -1, elementType TriggerElement

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Lava Armadillo - Tenacity - Defense Up — 7%, max 3 stacks*

  duration: 6 s · amount: 12%

  <details><summary>raw data</summary>

  element `510200852` (ConfigTChangePropertyElementParams) · time 6000, combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1200\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): Instant Shield — Triggers every 1s*
  - then applies element `51020053`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Instant Shield — Reduce 1 stack of Fortification Surge*

  duration: 114.514 s

  <details><summary>raw data</summary>

  element `51020052` (ConfigTTriggerElementParams) · combineType MutuallyExclusive, combineNumber -1, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Instant Shield — Reduce 1 stack of Fortification Surge*

  duration: 0.001 s

  <details><summary>raw data</summary>

  element `51020053` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Instant Shield — Defense +100%*

  duration: -1 (as stored) · amount: 100%

  <details><summary>raw data</summary>

  element `51020054` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 15, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Attack -30%.*

  duration: -1 (as stored) · amount: -30%

  <details><summary>raw data</summary>

  element `5102106` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Surprise Attack - Restores energy per second while in hand — 30 points*
  - then applies element `51020217`: **Sp** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Flame Spirit Doll - Auto energy recovery while in hand*

  duration: 500 s

  <details><summary>raw data</summary>

  element `510202461` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flame Spirit Doll - Auto energy recovery while in hand*

  duration: none · cooldown change (SetCoolDown): 1000%

  <details><summary>raw data</summary>

  element `51020217` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>
