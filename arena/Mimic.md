# Mimic — Kibo Arena

JP ミミック · id `500602` · element Dark · tier 3 · race Fantasy, Elemental · role Support

[← Mimic](../kibo/Mimic.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

<img src="../img/skill/tex_icon_petskill_509001_9.png" width="48" alt="">

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Fireball (Dark) - damage — 20% - Dark - Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `509001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Shadow Might — Skill

<img src="../img/skill/tex_icon_petskill_509002_9.png" width="48" alt="">

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame bullet (Dark attribute) - damage — 160%-Dark attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `509002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Gloomy Mist — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500602_01_9.png" width="48" alt="">

id `50060204` · JP 仄暗い霧 · internal 幽幽雾气 · element Dark

Breathes mist ahead. Enemies inside take continuous Dark DMG and increased Dark DMG Taken, and are inflicted with "Slow". "Slow": Reduces the target's Movement Speed.

> Continuously breathes mist forward, dealing up to 164% of ATK as Dark DMG to enemies inside and increasing the Dark DMG they take by 20%. Also inflicts "Slow" for 10s. When the mist clears, deals Dark DMG equal to 357% of ATK to enemies still inside. "Slow": Reduces the bearer's Movement Speed by 20%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - slow*

  duration: 10 s · amount: -2000

  <details><summary>raw data</summary>

  element `500602020` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, combineNumber 1, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - Damage — 45.4%, five times total, 227 total*

  duration: none · damage: 82% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500602021` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#8200\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic Mist - Dark Resist Down*

  duration: 10 s · amount: -20%

  <details><summary>raw data</summary>

  element `500602034` (ConfigTChangePropertyElementParams) · time 10000, combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Mist - Burst Damage — 143%*

  duration: none · damage: 357% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500602023` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#35700\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rainel combo skill*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500602001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 5 - stun*
  - condition 2 with param 500602025
  - then applies element `500602023`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Mist - Burst Damage — 143%*
  - then applies element `500213016`: **Control** · re-apply: coexist (共存) — *Developer note (machine-translated): Gururu - stun - 5s*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `500602022` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Gururu - stun - 5s*

  duration: 5 s

  <details><summary>raw data</summary>

  element `500213016` (ConfigTControlElementParams) · combineType Coexist, combineNumber -1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 4-5 stacks*
  - condition 2 with param 500602026
  - then applies element `500602025`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 5-stack mark*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `500602024` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 5-stack mark*

  duration: 0.6 s

  <details><summary>raw data</summary>

  element `500602025` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 4-stack mark*

  duration: 0.6 s

  <details><summary>raw data</summary>

  element `500602026` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 3-stack mark*

  duration: 0.6 s

  <details><summary>raw data</summary>

  element `500602027` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 2-stack mark*

  duration: 0.6 s

  <details><summary>raw data</summary>

  element `500602028` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 1-stack mark*

  duration: 0.6 s

  <details><summary>raw data</summary>

  element `500602029` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 3-4 stacks*
  - condition 2 with param 500602027
  - then applies element `500602026`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 4-stack mark*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `500602030` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 2-3 stacks*
  - condition 2 with param 500602028
  - then applies element `500602027`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 3-stack mark*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `500602031` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 1-2 stacks*
  - condition 2 with param 500602029
  - then applies element `500602028`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 2-stack mark*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `500602032` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 0-1 stacks*
  - condition 2 with param 500602020
  - then applies element `500602029`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 1-stack mark*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `500602033` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `510200602` · JP 特性 · internal 宝藏

While on-field, increases the DEF of allied Kibo on the field. When near death, restores Energy to allied Kibo.

> While on-field, increases DEF of on-field allied Kibo by 15%. When near defeat, restores 100 Energy to allied Kibo.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - death trigger — All allied Kibo recover 200 energy*
  - then applies element `510602014`: **Sp** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Mimic - Energy on Death — Immediately gain 200 energy*
  - then applies element `510602014`: **Sp** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Mimic - Energy on Death — Immediately gain 200 energy*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510602015` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - Energy on Death — Immediately gain 200 energy*

  duration: none · cooldown change (SetCoolDown): 10000%

  <details><summary>raw data</summary>

  element `510602014` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - defense boost to allies in range — 10% defense*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510468028` (ConfigTAreaElementParams) · combineType Cover, combineNumber 1, elementType Area

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - Defense increase for allies within range — 10%*

  duration: 1 s · amount: 15%

  <details><summary>raw data</summary>

  element `510468029` (ConfigTChangePropertyElementParams) · time 1000, combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>
