# Staray — Kibo Arena

JP メテオール · id `500068` · element Water Attribute · tier 4 · race Unique, Scale · role Attack

[← Staray](../kibo/Staray.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

<img src="../img/skill/tex_icon_petskill_502015_6.png" width="48" alt="">

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Water Ball - Damage — 20% - Water element - Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `502001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Water Bomb — Skill

<img src="../img/skill/tex_icon_petskill_502003_6.png" width="48" alt="">

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Water Attribute) - Damage — 160% - Water Attribute - Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `502002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Burst Flow — slot 3

<img src="../img/skill/tex_icon_petskill_500068_01_6.png" width="48" alt="">

id `50006807` · JP バーストフロー · internal 水流激涌 · element Water Attribute

For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG to enemies hit.

> For 13s, changes its attack to firing successive Water Pillars ahead, dealing {0} of ATK as Water DMG to enemies hit.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 74.9% | 823.6% |

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack*

  duration: none · damage: 30% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): General-stackable vulnerability*

  duration: 15 s · amount: -10000% of ELEMENT_LAYERS[500518022] of target

  <details><summary>raw data</summary>

  element `500518022` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Overlying, combineNumber 150, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 115 `target.ELEMENT_LAYERS[H]*I`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge finishing explosion*

  duration: none · damage: 50% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Continuous Attack*

  duration: none · damage: 5% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Finishing Explosion*

  duration: none · damage: 15% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Continuous Attack*

  duration: none · damage: 5% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Finishing Explosion*

  duration: none · damage: 15% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack long knock-up*

  duration: none · damage: 0

  <details><summary>raw data</summary>

  element `500068008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (4)</summary>

`500068004` FreezeFrame, `600014` Fx, `600016` Fx, `600015` Fx

</details>

## Burst Flow — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500068_01_6.png" width="48" alt="">

id `50006805` · JP バーストフロー · internal 水流激涌 · element Water Attribute

For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG and inflicting "Armor Break" on enemies hit. Can stack. "Armor Break": Increases the target's DMG Taken.

> For 12s, changes its attack to firing successive Water Pillars ahead, dealing Water DMG equal to 140% of ATK to enemies hit. Also applies 1 stack of "Armor Break" (max 150 stacks, lasts 15s). "Armor Break": The target takes 1% more DMG.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack*

  duration: none · damage: 30% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): General-stackable vulnerability*

  duration: 15 s · amount: -10000% of ELEMENT_LAYERS[500518022] of target

  <details><summary>raw data</summary>

  element `500518022` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Overlying, combineNumber 150, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 115 `target.ELEMENT_LAYERS[H]*I`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge finishing explosion*

  duration: none · damage: 50% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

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

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mark element — No effect*

  duration: 12 s

  <details><summary>raw data</summary>

  element `500068014` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Continuous Attack*

  duration: none · damage: 5% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Finishing Explosion*

  duration: none · damage: 15% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Continuous Attack*

  duration: none · damage: 5% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Finishing Explosion*

  duration: none · damage: 15% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500068011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack long knock-up*

  duration: none · damage: 0

  <details><summary>raw data</summary>

  element `500068008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`600015` Fx, `500068004` FreezeFrame, `600016` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020068` · JP 特性 · internal 星鳍

Increases this Kibo's ATK each time it deals DMG to an enemy. Can stack.

> Each time it deals DMG to an enemy, increases own ATK by 5%. Each stack lasts 3s. Max 8 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Star Ray passive - apply trigger to self*
  - then applies element `510200681`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): Hitting an enemy increases attack — Attack increased by 3%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200682` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Hitting an enemy increases attack — Attack increased by 3%*

  duration: 3 s · amount: 5%

  <details><summary>raw data</summary>

  element `510200681` (ConfigTChangePropertyElementParams) · time 3000, combineType Coexist, combineNumber 8, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>
