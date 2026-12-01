# Flame Raga — Kibo Arena

JP フレイムラーガ · id `500814` · element Fire Attribute, Earth · tier 5 · race Unique, Beast · role Burst

[← Flame Raga](../kibo/Flame_Raga.md) · [arena index](README.md)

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

## Roiling Blaze — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500814_01_1.png" width="48" alt="">

id `50081404` · JP 烈焔滾々 · internal 烈焰滚滚 · element Fire Attribute, Earth

Rolls into enemies, dealing Fire DMG and inflicting "Burn". "Burn": Deals Fire DMG to the target every 1s.

> Rolls into enemies and doubles back, dealing up to 360% of ATK as Fire DMG. Finishes by leaping up and slamming down, dealing Fire DMG equal to 336% of ATK to enemies in range and inflicting "Burn" for 16s. "Burn": Deals Fire DMG equal to 4% of the source's ATK every second.

**Cooldown in the Kibo Arena:** 7 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Freeze effect — 1s*

  duration: 1 s

  <details><summary>raw data</summary>

  element `500814011` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Freeze immunity effect*

  duration: 1 s

  <details><summary>raw data</summary>

  element `500814012` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Charge damage — 15%*

  duration: none · damage: 360% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500814008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#36000\|2#0\|7#10000`

  </details>

- **Dot Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dot damage generic burn*

  duration: 16 s · damage per tick: 4% of current ATK[0] of self
  ticks every 1 s

  <details><summary>raw data</summary>

  element `14002` (ConfigTDotDamageElementParams) · maxCount -1, dotTimeType LoopTimeEvent, timeInterval 1000, time 16000, combineType Cover, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage per tick: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Jump smash damage — 20%*

  duration: none · damage: 336% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500814009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#33600\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Flame Raga - Knockback*

  duration: 0.25 s

  <details><summary>raw data</summary>

  element `500814013` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

  </details>

<details><summary>visual-only effects (4)</summary>

`600014` Fx, `500814007` FreezeFrame, `600017` Fx, `600019` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `5102814` · JP 特性 · internal 火焰表皮

Deals more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG every 1s.

> Deals 50% more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG equal to 4% of the inflicter's ATK every second.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Damage dealt to enemies in Burning state increased by 50%;*

  duration: -1 (as stored) · amount: 5000

  <details><summary>raw data</summary>

  element `510281401` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>
