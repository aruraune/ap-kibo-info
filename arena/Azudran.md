# Azudran — Kibo Arena

JP アズドラーン · id `500026` · element Water Attribute, Wood Attribute · tier 6 · race Special Lifeforms · role Burst

[← Azudran](../kibo/Azudran.md) · [arena index](README.md)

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

## Torrent of the Azure Spirit — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500026_02_6.png" width="48" alt="">

id `50002618` · JP 碧霊の奔流 · internal 碧灵激流 · element Water Attribute

Attacks enemies for Water DMG and increases their Water DMG Taken. This Kibo Special Skill deals more DMG while this Kibo's HP is high.

> Fires 2 jets of water in succession, dealing up to 588% of ATK as Water DMG to enemies hit and increasing the Water DMG they take by 10% for 6s. While above 80% HP, this Kibo Special Skill deals 20% more DMG.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Water Dragon Torrent - Damage - Ranged Knockback — 27.41*

  duration: none · damage: 294% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500026062` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#29400\|2#0\|7#10000`

  </details>

- **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Water Dragon Torrent - Water resistance reduction 2 — 39%, lasts 16s*

  duration: 6 s · amount: -1000

  <details><summary>raw data</summary>

  element `500026060` (ConfigTChangePropertyElementParams) · time 6000, combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Triggers when HP is above 75% — DMG increase*
  - chance roll: formula 208 `IF(target.CURRENT_HEALTH/target.MAXHP[0]>Z/10000,1,0)` → `IF(target.CURRENT_HEALTH/target.MAXHP[0]>7500/10000,1,0)`
  - condition 13 with param 500026037
  - then applies element `500026064`: **SHOOT_DMGUP flat +** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] When HP is above 75%, damage is increased by 57%*

  duration: 2 s

  <details><summary>raw data</summary>

  element `500026063` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] When HP is above 75%, damage is increased by 57%*

  duration: 3 s · amount: 2000

  <details><summary>raw data</summary>

  element `500026064` (ConfigTChangePropertyElementParams) · time 3000, combineType Coexist, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mark element — No effect*

  duration: 2 s

  <details><summary>raw data</summary>

  element `500026037` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - damage*

  duration: none · damage: 4.12% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500026032` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Water Dragon Torrent - damage - knockup — 27.41*

  duration: none · damage: 339.5% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500026061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#33950\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (5)</summary>

`500026038` FreezeFrame, `500026056` Fx, `600012` Fx, `500026057` Fx, `500026034` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020026` · JP 特性 · internal 碧羽

When dealing DMG while "Soaked" is active, consumes "Soaked" to create 1 water tornado at its location, dealing Water DMG to enemies. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

> When dealing DMG while "Soaked", consumes "Soaked" to create a water tornado at its location that moves toward the target. Deals Water DMG equal to 50% of ATK to enemies every 1s. Can trigger up to 1 time every 4s. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Jade Feather Spirit Dragon - trigger — After dealing damage to units with Wet buff, generate a water tornado*
  - condition 7 with param 500004036
  - then applies element `510200984`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Water Rock Guard - consume Wet state*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200261` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Water Rock Guard - consume Wet state*

  duration: 0.1 s

  <details><summary>raw data</summary>

  element `510200984` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wet state*

  duration: 16 s

  <details><summary>raw data</summary>

  element `500004036` (ConfigTBuffElementParams) · time 16000, combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Bihui Spirit Dragon - Trait - Water Tornado Damage — 5.3*

  duration: none · damage: 10% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510200262` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`500026059` FreezeFrame

</details>
