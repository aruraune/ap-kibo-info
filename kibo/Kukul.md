# Kukul

<img src="../img/kibo/500305.png" width="256" alt="Kukul">

JP クックル · id `500305` · element Wind, Water Attribute · tier 6 · race Unique, Feather · role Attack

Variant name: Variant Kukul

> Bright, active, and free-spirited, Kukul ran around like the wind. She had excessive energy beyond her capacity and was driven by curiosity, acting strangely in various ways.

[← index](../README.md) · [Kibo Arena version](../arena/Kukul.md)

## Evolution

| <img src="../img/kibo/500304.png" width="96" alt=""><br>[Kuku](../kibo/Kuku.md) | → Lv40 | <img src="../img/kibo/500305.png" width="96" alt=""><br>**Kukul** | → Lv60 | <img src="../img/kibo/500306.png" width="96" alt=""><br>[Kukulk](../kibo/Kukulk.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Smithing | 40–60 |

Home talents: Reliable Light Eater I–III, Forging Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 1 point

  <img src="../img/spawn/500305_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Great Whirlwind — Special Skill

<img src="../img/skill/tex_icon_petskill_500306_02_2.png" width="48" alt="">

id `50030501` · JP 大旋風 · internal 大风旋 · element Wind

Continuously pulls in enemies, dealing Wind DMG. On hit, gains "Wind Dance". "Wind Dance": Increases ATK.

> Creates a storm that continually draws enemies in, dealing up to {0} of ATK as Wind DMG to enemies in the area. Gains "Wind Dance" on hit. When the storm ends, deals an additional hit of up to {1} of ATK as Wind DMG to enemies in the area. "Wind Dance": Increases ATK by {2} per 1 stack. Lasts 16s, max 10 stacks.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1300% | 324.8% | 1.2% |
| 2 | 1560% | 390% | 1.2% |
| 3 | 1950% | 487.2% | 1.2% |
| 4 | 2340% | 584.8% | 1.2% |
| 5 | 2600% | 650% | 1.2% |

**Cooldown in battle:** 30 s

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - burst — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 81.2% of current ATK[0] of self |
  | 2 | none | 97.5% of current ATK[0] of self |
  | 3 | none | 121.8% of current ATK[0] of self |
  | 4 | none | 146.2% of current ATK[0] of self |
  | 5 | none | 162.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500305003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8120\|2#0\|7#10000`

  Lv2: valueParam `1#9750\|2#0\|7#10000`

  Lv3: valueParam `1#12180\|2#0\|7#10000`

  Lv4: valueParam `1#14620\|2#0\|7#10000`

  Lv5: valueParam `1#16250\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku Windplay - freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500305004` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (long duration)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600016` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger*
  - condition 13 with param 500305001
  - then applies element `500305010`

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `500305009` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Hit grants attack boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1.2% |
  | 2 | 16 s | 1.2% |
  | 3 | 16 s | 1.2% |
  | 4 | 16 s | 1.2% |
  | 5 | 16 s | 1.2% |

  <details><summary>raw data</summary>

  element `500305010` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#120\|2#0\|7#10000`

  Lv2: valueParam `1#120\|2#0\|7#10000`

  Lv3: valueParam `1#120\|2#0\|7#10000`

  Lv4: valueParam `1#120\|2#0\|7#10000`

  Lv5: valueParam `1#120\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - damage over time — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 65% of current ATK[0] of self |
  | 2 | none | 78% of current ATK[0] of self |
  | 3 | none | 97.5% of current ATK[0] of self |
  | 4 | none | 117% of current ATK[0] of self |
  | 5 | none | 130% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500305001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6500\|2#0\|7#10000`

  Lv2: valueParam `1#7800\|2#0\|7#10000`

  Lv3: valueParam `1#9750\|2#0\|7#10000`

  Lv4: valueParam `1#11700\|2#0\|7#10000`

  Lv5: valueParam `1#13000\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Windplay continuous pull*

  | Lv | duration |
  |---|---|
  | 1 | 0.2 s |
  | 2 | 0.2 s |
  | 3 | 0.2 s |
  | 4 | 0.2 s |
  | 5 | 0.2 s |

  <details><summary>raw data</summary>

  element `500305002` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind element resistance decreased by 1 — Wind element resistance decreased by [4.5%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -450 |
  | 2 | 16 s | -450 |
  | 3 | 16 s | -450 |
  | 4 | 16 s | -450 |
  | 5 | 16 s | -450 |

  <details><summary>raw data</summary>

  element `540056` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## Skills

### Wind Shot Salvo — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504065_2.png" width="48" alt="">

id `504065` · JP 風弾乱射 · internal 风弹乱射 · element Wind

Fires a barrage of Wind Shots, dealing Wind DMG to enemies.

> Fires a barrage of wind shots ahead, dealing up to {0} of ATK as Wind DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 170.4% | 0% | 0% |
| 2 | 204.6% | 0% | 0% |
| 3 | 255.6% | 0% | 0% |
| 4 | 306.9% | 0% | 0% |
| 5 | 340.8% | 0% | 0% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Shotgun - Damage — 70% - Wind attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 56.8% of current ATK[0] of self |
  | 2 | none | 68.2% of current ATK[0] of self |
  | 3 | none | 85.2% of current ATK[0] of self |
  | 4 | none | 102.3% of current ATK[0] of self |
  | 5 | none | 113.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406501` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5680\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6820\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#8520\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#10230\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#11360\|2#0\|3#0\|7#10000`

  </details>

### Double Spiral Wind Shot — Skill

<img src="../img/skill/tex_icon_petskill_504012_2.png" width="48" alt="">

id `504062` · JP ダブル螺旋風弾 · internal 双旋风弹 · element Wind

Fires 2 spiraling wind shots, dealing Wind DMG to enemies. After every 4 uses, the 5th use fires 1 whirlwind shot to deal Wind DMG.

> Fires 2 Spiral Wind Shots at enemies, dealing up to {0} of ATK as Wind DMG over 3.5s. After every 4 uses of this skill, the 5th use fires 1 Whirlwind Shot that deals up to {1} of ATK as Wind DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 41.6% | 94.4% | 0% |
| 2 | 50.4% | 113.2% | 0% |
| 3 | 63.2% | 141.6% | 0% |
| 4 | 75.2% | 170% | 0% |
| 5 | 84% | 188.8% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Whirlwind Bomb - Trigger*
  - condition 5 with param 504062
  - then applies element `50406201`
  - then applies element `50406206`

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `50406202` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Whirlwind Bullet - switch sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `50406201` (ConfigTSwitchSkillIndexElementParams) · combineType Coexist, combineNumber 1, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Clear trigger*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50406206` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Whirlwind Bullet - Damage — 35% - Wind attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.2% of current ATK[0] of self |
  | 2 | none | 6.3% of current ATK[0] of self |
  | 3 | none | 7.9% of current ATK[0] of self |
  | 4 | none | 9.4% of current ATK[0] of self |
  | 5 | none | 10.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406204` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#630\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#940\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1050\|2#0\|3#0\|7#10000`

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Clear skill switch*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50406203` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600012` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Whirlwind Bullet - Explosion Damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 23.6% of current ATK[0] of self |
  | 2 | none | 28.3% of current ATK[0] of self |
  | 3 | none | 35.4% of current ATK[0] of self |
  | 4 | none | 42.5% of current ATK[0] of self |
  | 5 | none | 47.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406205` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2830\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3540\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4250\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4720\|2#0\|3#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600025` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

## Co-op Attack

### Feathered Tail Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50030504` · JP 羽尾撃 · internal 羽尾击 · element Wind

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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

  element `500305000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 风-解密技能 — world skill: Attack

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-风 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700303`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### Water - Puzzle Skill — slot 507

<img src="../img/skill/tex_icon_petskill_502003_6.png" width="48" alt="">

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-水 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700102`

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

id `50030503`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge Sigil — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101502` · JP チャージの紋様 · internal 聚能花纹

Gaining a Mark restores 1 Energy to this Kibo.

> Gaining a Mark restores 1 Energy to this Kibo.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Soul Burn — When obtaining a mark, own energy increases by 5*
  - condition 8 with param 41
  - then applies element `510150202`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510150201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 5 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 100% |

  <details><summary>raw data</summary>

  element `510150202` (ConfigTSpElementParams) · maxCount -1, combineType Cover, combineNumber -1, exitBattleClear True, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#1\|2#0`

  </details>

[other Kibo with this trait](../traits/Charge_Sigil.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Majesty](../factors/Majesty.md) (`536029`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
