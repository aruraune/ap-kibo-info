# Giganshaula

<img src="../img/kibo/500042.png" width="256" alt="Giganshaula">

JP ギガンシャウラ · id `500042` · element Earth · tier 6 · race Unique, Scale · role Attack

Variant name: Variant Giganshaula

> Giganshaula are every bit as formidable as they look, with tremendous offensive and defensive strength and an instinctive love of battle. For them, fighting is a way to settle disputes, communicate, and play.

[← index](../README.md) · [Kibo Arena version](../arena/Giganshaula.md)

## Evolution

| <img src="../img/kibo/500040.png" width="96" alt=""><br>[Airo](../kibo/Airo.md) | → Lv40 | <img src="../img/kibo/500041.png" width="96" alt=""><br>[Trimanda](../kibo/Trimanda.md) | → Lv60, Veteran's Medal of Honor ×1 | <img src="../img/kibo/500042.png" width="96" alt=""><br>**Giganshaula** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Mining | 25–40 |
| Logging | 25–40 |

Home talents: Logging Pioneer I–III, Logging Intuition I–III, Reliable Light Eater I–III, Mining Pioneer I–III, Reliable Light Eater I–III, Mining Intuition I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 2 points

  <img src="../img/spawn/500042_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Gigant Smash — Special Skill

<img src="../img/skill/tex_icon_petskill_500042_02_3.png" width="48" alt="">

id `50004202` · JP ギガンドスマッシュ · internal 角斗重锤 · element Earth

Increases this Kibo's ATK and that of its Earth partner, then slams the target area for Earth DMG to nearby enemies.

> Increases own ATK and that of its Earth partner by {0} for 16s. The bonus increases by {1} per 100 of this Kibo's base ATK, up to {2}. Then slams the area around the enemy, dealing up to {3} of ATK as Earth DMG to nearby enemies.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1.5% | 0.2% | 7.5% | 1995.3% |
| 2 | 1.5% | 0.3% | 9% | 2394.3% |
| 3 | 1.5% | 0.4% | 11.3% | 2992.8% |
| 4 | 1.5% | 0.5% | 13.5% | 3591.6% |
| 5 | 1.5% | 0.5% | 15% | 3990.6% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [buff effect] Detect character attributes*
  - condition 9 with param 33

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500042225` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [buff effect] Blood-Cost Heavy Hammer Attack Enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500042223` (ConfigTBuffElementParams) · maxCount 9999, combineType Cover, combineNumber 1, frequency 1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Buff Effect] Boiling Blood Hammer ATK Boost - Attribute Change*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(7.5, 1.5 + 0.002308 × base ATK[4] of source)% |
  | 2 | -1 (as stored) | min(9, 1.5 + 0.002885 × base ATK[4] of source)% |
  | 3 | -1 (as stored) | min(11.3, 1.5 + 0.003769 × base ATK[4] of source)% |
  | 4 | -1 (as stored) | min(13.5, 1.5 + 0.004615 × base ATK[4] of source)% |
  | 5 | -1 (as stored) | min(15, 1.5 + 0.005192 × base ATK[4] of source)% |

  <details><summary>raw data</summary>

  element `500042224` (ConfigTChangePropertyElementParams) · maxCount 99999, combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2075 `F_MIN(B,(source.ATK[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#2308\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#2885\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#3769\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#4615\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#5192\|2#1500\|7#10000\|8#150`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 2 - Boiling Blood Hammer Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 665.1% of current ATK[0] of self |
  | 2 | none | 798.1% of current ATK[0] of self |
  | 3 | none | 997.6% of current ATK[0] of self |
  | 4 | none | 1197.2% of current ATK[0] of self |
  | 5 | none | 1330.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500042005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#66510\|2#0\|7#10000`

  Lv2: valueParam `1#79810\|2#0\|7#10000`

  Lv3: valueParam `1#99760\|2#0\|7#10000`

  Lv4: valueParam `1#119720\|2#0\|7#10000`

  Lv5: valueParam `1#133020\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

## Skills

### Stone Spike Volley — Skill

<img src="../img/skill/tex_icon_petskill_506007_3.png" width="48" alt="">

id `506007` · JP 岩錐の散弾 · internal 岩锥散射 · element Earth

Fires several rock spikes in a cone ahead, dealing Earth DMG.

> Fires multiple Rock Spikes in a cone, dealing {0} of ATK as Earth DMG per 1 spike to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 35% | 0% | 0% |
| 2 | 42% | 0% | 0% |
| 3 | 52.4% | 0% | 0% |
| 4 | 62.9% | 0% | 0% |
| 5 | 69.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rock Spike Scatter - Damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |
  | 2 | none | 42% of current ATK[0] of self |
  | 3 | none | 52.4% of current ATK[0] of self |
  | 4 | none | 62.9% of current ATK[0] of self |
  | 5 | none | 69.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701363` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4200\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6990\|2#0\|3#0\|7#10000`

  </details>

### Rock Pillar Array — Skill

<img src="../img/skill/tex_icon_petskill_506010_3.png" width="48" alt="">

id `506033` · JP 岩柱陣列 · internal 地刺阵列 · element Earth

Spreads successive Rock Pillar Thrusts in a cone ahead, dealing Earth DMG to enemies in range.

> Triggers Rock Pillar Thrust at its feet. The attack spreads ahead in a cone until it covers the entire area, dealing up to {0} of ATK as Earth DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 84.7% | 0% | 0% |
| 2 | 102.3% | 0% | 0% |
| 3 | 127.6% | 0% | 0% |
| 4 | 152.9% | 0% | 0% |
| 5 | 170.5% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Earth Spike L3 - Damage (Pet) — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.7% of current ATK[0] of self |
  | 2 | none | 9.3% of current ATK[0] of self |
  | 3 | none | 11.6% of current ATK[0] of self |
  | 4 | none | 13.9% of current ATK[0] of self |
  | 5 | none | 15.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50603301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#770\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#930\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1160\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1390\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1550\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Giganshaula's fierce stab — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_3.png" width="48" alt="">

id `50004204` · JP ギガンシャウラの猛刺 · internal 角斗猛刺 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Impales the enemy, dealing {0} of ATK as Earth DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): Pet Combo Skill*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500042001` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Stone-Splitting Thrust — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50004206_3.png" width="48" alt="">

id `50004206` · JP 岩突石裂 · internal 岩突石裂 · element Earth

Releases a shockwave ahead, dealing up to {0} of ATK as Earth DMG to enemies. Deals 3600 DMG to mineral deposits and yields extra materials when breaking Windcopper Ore.

> Releases a shockwave ahead, dealing up to {0} of ATK as Earth DMG to enemies. Deals 3600 DMG to mineral deposits and yields extra materials when breaking Windcopper Ore.

| Lv | {0} |
|---|---|
| 1 | 1527% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Horned Lizard - Response Skill — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 509% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500042212` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#50900\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount Temporary] Tri-horn Lizard - Exclusive 1 - Bloodburn Hammer Screen Shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500042213` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## World / fixed-slot skills

### 地-解密技能 — world skill: Attack

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Earth attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-地 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-地 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700204`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-地 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700304`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50004203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Expert Hunter — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101305` · JP 熟練ハンター · internal 资深猎手

Increases this Kibo's ATK by 15% when attacking a Broken enemy.

> Increases this Kibo's ATK by 15% when attacking a Broken enemy.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bad Temper — When attacking a Break enemy, attack increases by 30%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 15% |

  <details><summary>raw data</summary>

  element `510130501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

[other Kibo with this trait](../traits/Expert_Hunter.md)

### Gladiator — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101614` · JP 剣闘士 · internal 角斗者

Increases this Kibo's ATK by 10% when dealing DMG to a boss.

> Increases this Kibo's ATK by 10% when dealing DMG to a boss.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Against boss enemies, ATK increased by 10% when dealing damage*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10% |

  <details><summary>raw data</summary>

  element `510161401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0`

  </details>

[other Kibo with this trait](../traits/Gladiator.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Soul of Steel](../factors/Soul_of_Steel.md) (`536028`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
- Recommended: [Competitive I](../factors/Competitive_I.md) (`533010`)
- Recommended: [Competitive II](../factors/Competitive_II.md) (`533011`)
- Recommended: [Competitive III](../factors/Competitive_III.md) (`533012`)
- Recommended: [Formidable I](../factors/Formidable_I.md) (`533034`)
- Recommended: [Formidable II](../factors/Formidable_II.md) (`533035`)
- Recommended: [Formidable III](../factors/Formidable_III.md) (`533036`)
- Recommended: [Gentle I](../factors/Gentle_I_533082.md) (`533082`)
- Recommended: [Gentle II](../factors/Gentle_II_533083.md) (`533083`)
- Recommended: [Gentle III](../factors/Gentle_III_533084.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
