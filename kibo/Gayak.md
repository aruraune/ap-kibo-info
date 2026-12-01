# Gayak

<img src="../img/kibo/500134.png" width="256" alt="Gayak">

JP ガヤック · id `500134` · element Earth · tier 3 · race Unique, Beast · role Support

Variant name: Variant Gayak

> A large herbivorous Kibo found in many habitats. Gayak are docile but have enormous appetites. They're as strong as they look and fairly easy to tame, provided you can afford to feed one...

[← index](../README.md) · [Kibo Arena version](../arena/Gayak.md)

## Evolution

| <img src="../img/kibo/500133.png" width="96" alt=""><br>[Gadori](../kibo/Gadori.md) | → Lv20 | <img src="../img/kibo/500134.png" width="96" alt=""><br>**Gayak** |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Logging](../farm/README.md#logging) | 15–30 |
| [Mining](../farm/README.md#mining) | 15–30 |

Home talents: [Logging Pioneer](../home-talents/Logging_Pioneer.md) I–III, [Logging Intuition](../home-talents/Logging_Intuition.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater.md) I–III, [Mining Pioneer](../home-talents/Mining_Pioneer.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_200304.md) I–III, [Mining Intuition](../home-talents/Mining_Intuition.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |
| <img src="../img/material/308010.png" width="48" alt=""> | [Rich Milk](../materials/Rich_Milk.md) | 3 | 30 min | 6 |

## How to obtain

- Quest reward: **First Steps in Sprout Valley** (a preset individual)
- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 14 points (only after a step of *The Promised Wishing Star*: 2)

  <img src="../img/spawn/500134_100.jpg" width="480" alt="Sprout Valley">

- **Sprout Valley - Medium** — 7 points
- **Sprout Valley - Low** — 3 points

## Special Skill

### Protective Field — Special Skill

<img src="../img/skill/tex_icon_petskill_500134_02_3.png" width="48" alt="">

id `50013402` · JP 守護の領域 · internal 援护之域 · element Earth

Creates a field that increases DEF for allies in range. Grants all allies 1 Earth Mark.

> Creates a support field around itself that increases nearby allies' DEF by {0}, plus {1} for every 100 base DEF this Kibo has, up to {2}, for 15s. Also grants all allies 1 Earth Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 3.6% | 1.8% | 18% |
| 2 | 3.6% | 2.3% | 21.6% |
| 3 | 3.6% | 2.9% | 27% |
| 4 | 3.6% | 3.6% | 32.4% |
| 5 | 3.6% | 4.1% | 36% |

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth Attribute Resonance - Main Body*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `650` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth break efficiency increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 60 |
  | 2 | -1 (as stored) | 60 |
  | 3 | -1 (as stored) | 60 |
  | 4 | -1 (as stored) | 60 |
  | 5 | -1 (as stored) | 60 |

  <details><summary>raw data</summary>

  element `654` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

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

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Gayak - Exclusive 2 - Support Domain — Damage reduction*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 0.5 s | 2400 |
  | 2 | 0.5 s | 2880 |
  | 3 | 0.5 s | 3600 |
  | 4 | 0.5 s | 4320 |
  | 5 | 0.5 s | 4800 |

  <details><summary>raw data</summary>

  element `500134008` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2400\|2#0\|7#10000`

  Lv2: valueParam `1#2880\|2#0\|7#10000`

  Lv3: valueParam `1#3600\|2#0\|7#10000`

  Lv4: valueParam `1#4320\|2#0\|7#10000`

  Lv5: valueParam `1#4800\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Gayak - Apply DEF increase to whole team — Defense increased, value based on own defense, lasts 15s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | min(18, 3.6 + 0.018 × base DEF[4] of source)% |
  | 2 | 15 s | min(21.6, 3.6 + 0.0225 × base DEF[4] of source)% |
  | 3 | 15 s | min(27, 3.6 + 0.02925 × base DEF[4] of source)% |
  | 4 | 15 s | min(32.4, 3.6 + 0.036 × base DEF[4] of source)% |
  | 5 | 15 s | min(36, 3.6 + 0.0405 × base DEF[4] of source)% |

  <details><summary>raw data</summary>

  element `500134003` (ConfigTChangePropertyElementParams) · combineType Block, combineNumber -1, frequency 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2072 `F_MIN(B,(source.DEF[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#18000\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#22500\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#29250\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#36000\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#40500\|2#3600\|7#10000\|8#360`

  </details>

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): Shield — 5% max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 1.6% of current Max HP[0] of target |
  | 2 | 10 s | 1.9% of current Max HP[0] of target |
  | 3 | 10 s | 2.1% of current Max HP[0] of target |
  | 4 | 10 s | 2.4% of current Max HP[0] of target |
  | 5 | 10 s | 2.7% of current Max HP[0] of target |

  <details><summary>raw data</summary>

  element `500134010` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 108 `(target.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#160\|2#10000\|7#10000`

  Lv2: valueParam `1#190\|2#10000\|7#10000`

  Lv3: valueParam `1#210\|2#10000\|7#10000`

  Lv4: valueParam `1#240\|2#10000\|7#10000`

  Lv5: valueParam `1#270\|2#10000\|7#10000`

  </details>

## Skills

### Repeated Stone Throw — Skill

<img src="../img/skill/tex_icon_petskill_506002_3.png" width="48" alt="">

id `506052` · JP 連続投石 · internal 连续投石 · element Earth

Throws 3 floating rocks in succession, dealing Earth DMG to enemies hit.

> Throws 3 floating rocks at enemies in succession, dealing {0} of ATK as Earth DMG per 1 rock.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 10.5% | 0% | 0% |
| 2 | 12.6% | 0% | 0% |
| 3 | 15.7% | 0% | 0% |
| 4 | 18.9% | 0% | 0% |
| 5 | 21% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] L2 Rock Throw - Damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.5% of current ATK[0] of self |
  | 2 | none | 12.6% of current ATK[0] of self |
  | 3 | none | 15.7% of current ATK[0] of self |
  | 4 | none | 18.9% of current ATK[0] of self |
  | 5 | none | 21% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50605201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1260\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1890\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2100\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

### Multiple Ground Shakes — Skill

<img src="../img/skill/tex_icon_PetSkillPool_506062_3.png" width="48" alt="">

id `506062` · JP 多重地揺らし · internal 多重地震 · element Earth

Generates waves to build up power, then releases a series of shockwaves that hit enemies in the area 6 times for Earth DMG.

> Creates a wave of stored energy at the target location. After a brief warning, releases shockwaves centered on self. Each shockwave is larger than the last and deals {0} of ATK as Earth DMG to enemies in range per 1 shockwave. Total Earth DMG is capped at {1} of ATK.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 8.7% | 52.2% | 0% |
| 2 | 10.5% | 63% | 0% |
| 3 | 13.1% | 78.6% | 0% |
| 4 | 15.7% | 94.2% | 0% |
| 5 | 17.5% | 105% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Earthquake L2 - Slam Damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.7% of current ATK[0] of self |
  | 2 | none | 10.5% of current ATK[0] of self |
  | 3 | none | 13.1% of current ATK[0] of self |
  | 4 | none | 15.7% of current ATK[0] of self |
  | 5 | none | 17.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50606201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1750\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Earthquake L2 - Spread Wave Damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.8% of current ATK[0] of self |
  | 2 | none | 8.2% of current ATK[0] of self |
  | 3 | none | 10.2% of current ATK[0] of self |
  | 4 | none | 12.3% of current ATK[0] of self |
  | 5 | none | 13.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50606202` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#680\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#820\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1020\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1230\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1360\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600012` Fx

</details>

## Co-op Attack

### Gayak's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_3.png" width="48" alt="">

id `50013404` · JP ガヤックの突進 · internal 加杜冲撞 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Earth DMG and heavy damage to their Posture Gauge.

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

  element `500134009` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Earth-Shaking Stomp — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50013407_3.png" width="48" alt="">

id `50013407` · JP 地揺れの踏みつけ · internal 加杜-坐骑技能 · element Earth

Stomps the ground, dealing up to {0} of ATK as Earth DMG to nearby enemies. Deals 1800 DMG to trees.

> Stomps the ground, dealing up to {0} of ATK as Earth DMG to nearby enemies. Deals 1800 DMG to trees.

| Lv | {0} |
|---|---|
| 1 | 152.7% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  duration: 1

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gayak Mount Skill Damage - vs. Gatherables*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500134011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 5 `A`

  Lv1: valueParam `1#1800\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gayak - Mount Skill Damage to Enemies — 70%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500134016` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15270\|2#0\|7#10000`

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

  duration: 1 · damage: none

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

id `50013403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Thick Fur — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101105` · JP 厚い毛皮 · internal 厚实毛发

This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

> This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **FIRE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fire damage taken increased 30% — Fire damage taken increased 30%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-600\|2#0`

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased 20% - Wind*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110503` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lightning damage taken increased 30%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110502` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-600\|2#0`

  </details>

- **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased by 20% - Earth*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110504` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased by 20% - Wood*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110505` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **ICE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased by 20% - Ice*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110506` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased by 20% - Water*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110507` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased by 20% - Light*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110508` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased by 20% - Dark*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510110509` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

[other Kibo with this trait](../traits/Thick_Fur.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
