# Clodime

<img src="../img/kibo/500399.png" width="256" alt="Clodime">

JP クロディーメ · id `500399` · element Water Attribute · tier 5 · race Unique, Beast · role Healing

> Clodime are docile, easy to read, and usually quite relaxed. If they're in danger or something is worrying them, their change in mood is plain to see.

[← index](../README.md) · [Kibo Arena version](../arena/Clodime.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Tending](../farm/README.md#tending) | 35–55 |
| [Watering](../farm/README.md#watering) | 35–55 |

Home talents: [Hunting Pioneer](../home-talents/Hunting_Pioneer.md) I–III, [Hatching Boost](../home-talents/Hatching_Boost.md) I–III, [Hunting Intuition](../home-talents/Hunting_Intuition.md) I–III, [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 38 points (only after a step of *Beneath the Dark Tempest*: 1)

  <img src="../img/spawn/500399_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Life-Giving Cotton — Special Skill

<img src="../img/skill/tex_icon_petskill_500399_01_6.png" width="48" alt="">

id `50039901` · JP 命育む綿花 · internal 绽源之云 · element Water Attribute

Summons a healing field that continuously restores allies' HP and grants all allies 1 Water Mark.

> Summons a healing field for 10s. Heals nearby allies for {0} of this Kibo's Max HP every 2s. Also grants all allies 1 Water Mark.

| Lv | {0} |
|---|---|
| 1 | 0.4% |
| 2 | 0.5% |
| 3 | 0.6% |
| 4 | 0.8% |
| 5 | 0.9% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Controller Vibration - Pet - Ultimate Cast - Light — L1, 0.15s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `850` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water Ball damage amplification increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `854` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Floating Cloud-Periodic Heal + VFX*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.4% of current Max HP[0] of self |
  | 2 | none | 0.5% of current Max HP[0] of self |
  | 3 | none | 0.6% of current Max HP[0] of self |
  | 4 | none | 0.8% of current Max HP[0] of self |
  | 5 | none | 0.9% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500399001` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#40\|2#0`

  Lv2: valueParam `1#50\|2#0`

  Lv3: valueParam `1#60\|2#0`

  Lv4: valueParam `1#80\|2#0`

  Lv5: valueParam `1#90\|2#0`

  </details>

## Skills

### Water Shot Launch — Skill

<img src="../img/skill/tex_icon_petskill_502010_6.png" width="48" alt="">

id `502013` · JP 水弾発射 · internal 弹射水弹 · element Water Attribute

Fires a large bouncing Water Orb at enemies. It splashes and rebounds on hitting the ground, dealing Water DMG.

> Fires 1 large bouncing water ball at enemies, dealing {0} of ATK as Water DMG. Every time it hits the ground, it splashes and bounces, dealing {1} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17% | 68.2% | 0% |
| 2 | 20.4% | 81.8% | 0% |
| 3 | 25.6% | 102.3% | 0% |
| 4 | 30.7% | 122.7% | 0% |
| 5 | 34.1% | 136.3% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3-Water Burst Bomb Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 20.4% of current ATK[0] of self |
  | 3 | none | 25.6% of current ATK[0] of self |
  | 4 | none | 30.7% of current ATK[0] of self |
  | 5 | none | 34.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2040\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3-Wave Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 68.2% of current ATK[0] of self |
  | 2 | none | 81.8% of current ATK[0] of self |
  | 3 | none | 102.3% of current ATK[0] of self |
  | 4 | none | 122.7% of current ATK[0] of self |
  | 5 | none | 136.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6820\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#8180\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#10230\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#12270\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#13630\|2#0\|3#0\|7#10000`

  </details>

### Healing Bubble — Skill

<img src="../img/skill/tex_icon_petskill_502019_6.png" width="48" alt="">

id `502112` · JP 治癒バブル · internal 治愈泡泡 · element Water Attribute

Fires healing bubbles at allies, restoring their HP.

> Fires 1 Healing Bubble at an ally, restoring HP equal to {0} of this Kibo's Max HP.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 2.1% | 0% | 0% |
| 2 | 2.5% | 0% | 0% |
| 3 | 3.2% | 0% | 0% |
| 4 | 3.8% | 0% | 0% |
| 5 | 4.2% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Healing Bubble L2-Bubble Heal — 10% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.1% of current Max HP[0] of self |
  | 2 | none | 2.5% of current Max HP[0] of self |
  | 3 | none | 3.2% of current Max HP[0] of self |
  | 4 | none | 3.8% of current Max HP[0] of self |
  | 5 | none | 4.2% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `50211201` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#210\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#250\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#320\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#380\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#420\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Clodime's Ram — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50039903` · JP クロディーメの体当たり · internal 浮云撞击 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500399003` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## Mounted Skill

### Nectar Cloud — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50039904_6.png" width="48" alt="">

id `50039905` · JP 甘露の雲 · internal 浮云-宠物坐骑技能 · element Water Attribute

Dismounts on activation and flies up into the sky to rain down a blessing. Every 2s for 10s, restores HP to allies in the area equal to {0} of this Kibo's Max HP.

> Dismounts on activation and flies up into the sky to rain down a blessing. Every 2s for 10s, restores HP to allies in the area equal to {0} of this Kibo's Max HP.

| Lv | {0} |
|---|---|
| 1 | 1.1% |

**Cooldown in battle:** 30 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  duration: 1

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  duration: 1

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  duration: 1

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  duration: 1

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Mount] Floating Cloud-Periodic Heal + VFX*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500399008` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#110\|2#0`

  </details>

## World / fixed-slot skills

### Water - Puzzle Skill — world skill: Attack

<img src="../img/skill/tex_icon_petskill_502003_6.png" width="48" alt="">

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700302`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 浮云-宠物大招瞬移 — helper (blink)

id `50039902`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Warm and Cozy — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101402` · JP ぽかぽか · internal 暖绒绒

Increases all allies' Healing Received by 14%.

> Increases all allies' Healing Received by 14%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fluff Fluff Fluff — All team healing received increased by 14%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510140201` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Warm_and_Cozy.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Rational I](../factors/Rational_I.md) (`532089`)
- Innate factor pool: [Rational II](../factors/Rational_II.md) (`532090`)
- Innate factor pool: [Rational III](../factors/Rational_III.md) (`532091`)
- Innate factor pool: [Patient I](../factors/Patient_I.md) (`532098`)
- Innate factor pool: [Patient II](../factors/Patient_II.md) (`532099`)
- Innate factor pool: [Patient III](../factors/Patient_III.md) (`532100`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
