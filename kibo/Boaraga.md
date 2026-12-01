# Boaraga

<img src="../img/kibo/500025.png" width="256" alt="Boaraga">

JP ボアラーガ · id `500025` · element Lightning, Earth · tier 5 · race Unique, Beast · role Support

Variant name: Variant Boaraga

> An omnivorous Kibo found all over the world. Its round body, odd horn at the front of its head, and distinctive mane down its back give Boaraga a rowdy look.

[← index](../README.md) · [Kibo Arena version](../arena/Boaraga.md)

## Evolution

| <img src="../img/kibo/500057.png" width="96" alt=""><br>[Chonoko](../kibo/Chonoko.md) | → Lv40 | <img src="../img/kibo/500025.png" width="96" alt=""><br>**Boaraga** | → Lv60, Thunderous Crown ×1 | <img src="../img/kibo/500231.png" width="96" alt=""><br>[King Raga](../kibo/King_Raga.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Farming | 20–35 |

Home talents: Farming Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 16 points

  <img src="../img/spawn/500025_100.jpg" width="480" alt="Sprout Valley">

- **"Deeper in the Forest"** — 3 points
- **Sprout Valley - Medium** — 3 points
- **Charlulu Village** — 2 points

  <img src="../img/spawn/500025_200.jpg" width="480" alt="Charlulu Village">

- **Sprout Valley - Low** — 2 points
- **Fleece City** — 1 point

  <img src="../img/spawn/500025_101.jpg" width="480" alt="Fleece City">

- **Giant Tree Ruins** — 1 point
- **Azure Thunder Boon Lv. 3** — 1 point
- **Azure Thunder Boon Lv. 4** — 1 point
- **Azure Thunder Boon Lv. 5** — 1 point
- **Skyward Ward Lv. 4** — 1 point

## Special Skill

### Raga's Charge — Special Skill

<img src="../img/skill/tex_icon_petskill_500025_01_7.png" width="48" alt="">

id `50002504` · JP ラーガの猛進 · internal 拉加冲锋 · element Lightning

Charges forward continuously, dealing Lightning DMG to enemies and increasing all allies' Lightning DMG.

> Cloaks itself in lightning and rushes forward, dealing up to {0} of ATK as Lightning DMG to enemies. Increases all allies' Lightning DMG by {1}, plus {2} for every 100 base EX Power this Kibo has, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1159.8% | 2.1% | 0.6% | 10.5% |
| 2 | 1391.4% | 2.1% | 0.7% | 12.6% |
| 3 | 1739.4% | 2.1% | 0.9% | 15.8% |
| 4 | 2087.4% | 2.1% | 1.1% | 18.9% |
| 5 | 2319.6% | 2.1% | 1.3% | 21% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Furious Thunder Charge — Exclusive*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 193.3% of current ATK[0] of self |
  | 2 | none | 231.9% of current ATK[0] of self |
  | 3 | none | 289.9% of current ATK[0] of self |
  | 4 | none | 347.9% of current ATK[0] of self |
  | 5 | none | 386.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500025006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#19330\|2#0\|7#10000`

  Lv2: valueParam `1#23190\|2#0\|7#10000`

  Lv3: valueParam `1#28990\|2#0\|7#10000`

  Lv4: valueParam `1#34790\|2#0\|7#10000`

  Lv5: valueParam `1#38660\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - Wild Charge Freeze — Freeze on hit*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500025015` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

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

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive 1-Lightning damage increased (Overlimit)*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(1050, 210 + 56% of base MASTERY[4] of source) |
  | 2 | 16 s | min(1260, 210 + 70% of base MASTERY[4] of source) |
  | 3 | 16 s | min(1580, 210 + 91.33% of base MASTERY[4] of source) |
  | 4 | 16 s | min(1890, 210 + 112% of base MASTERY[4] of source) |
  | 5 | 16 s | min(2100, 210 + 126% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `500025022` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#5600\|2#1050\|7#10000\|8#210`

  Lv2: valueParam `1#7000\|2#1260\|7#10000\|8#210`

  Lv3: valueParam `1#9133\|2#1580\|7#10000\|8#210`

  Lv4: valueParam `1#11200\|2#1890\|7#10000\|8#210`

  Lv5: valueParam `1#12600\|2#2100\|7#10000\|8#210`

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

- `400061024`: no config asset
## Skills

### Triple Lightning Beam — Skill

<img src="../img/skill/tex_icon_petskill_507012_7.png" width="48" alt="">

id `507032` · JP 三重雷光 · internal 三重雷束 · element Lightning

Fires 3 parallel lightning beams, dealing Lightning DMG to enemies hit.

> Fires 3 parallel lightning beams, dealing {0} of ATK as Lightning DMG per 1 beam that hits an enemy.

| Lv | {0} |
|---|---|
| 1 | 52.4% |
| 2 | 63% |
| 3 | 78.6% |
| 4 | 94.4% |
| 5 | 104.8% |

**Cooldown in battle:** 10 s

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
  *Developer note (machine-translated): [Final] Skill Pool-Parallel Circuit-Damage — 5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 26.2% of current ATK[0] of self |
  | 2 | none | 31.5% of current ATK[0] of self |
  | 3 | none | 39.3% of current ATK[0] of self |
  | 4 | none | 47.2% of current ATK[0] of self |
  | 5 | none | 52.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50703201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5240\|2#0\|3#0\|7#10000`

  </details>

### 3x Lightning Bolt — Skill

<img src="../img/skill/tex_icon_PetSkillPool_507042_7.png" width="48" alt="">

id `507042` · JP 3連落雷 · internal 滚滚落雷 · element Lightning

Calls down 3 lightning bolts in succession ahead, dealing Lightning DMG to enemies in range per 1 bolt.

> Calls down 3 lightning bolts in succession ahead, dealing up to {0} of ATK as Lightning DMG to enemies in range per 1 bolt.

| Lv | {0} |
|---|---|
| 1 | 52.4% |
| 2 | 63% |
| 3 | 78.6% |
| 4 | 94.4% |
| 5 | 104.8% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Rolling Thunder - damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 26.2% of current ATK[0] of self |
  | 2 | none | 31.5% of current ATK[0] of self |
  | 3 | none | 39.3% of current ATK[0] of self |
  | 4 | none | 47.2% of current ATK[0] of self |
  | 5 | none | 52.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50704201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5240\|2#0\|3#0\|7#10000`

  </details>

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

## Co-op Attack

### Boaraga's Fierce Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50002515` · JP ボアラーガ猛撃 · internal 加拉猛击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Lightning DMG and heavy damage to its Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Pet Boar combo skill (break) damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500025013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Earthshaker — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50002507_3.png" width="48" alt="">

id `50002507` · JP 地鳴らし · internal 宠物坐骑技能 · element Earth

Sends a shockwave forward, dealing up to {0} of ATK as Earth DMG to enemies in the area. Deals 3600 DMG to minerals.

> Sends a shockwave forward, dealing up to {0} of ATK as Earth DMG to enemies in the area. Deals 3600 DMG to minerals.

| Lv | {0} |
|---|---|
| 1 | 407.1% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Skill Screen Shake (Strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500025020` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Raga Burrow*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500025019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13570\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (long)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600026` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Raga Dig - Damage to Collectibles*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200 |

  <details><summary>raw data</summary>

  element `500025023` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 5 `A`

  </details>

## World / fixed-slot skills

### 转身 — slot 401

id `50002505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.1 s

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 拉加野猪-家园摸摸 — slot 50206

id `50002516`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-沟通-雷 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700305`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 地-解密技能 — slot 507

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

### 关卡-沟通-地 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700104`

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

id `50002503`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Elemental Horns — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101221` · JP 元素の角 · internal 元素之角

Increases this Kibo's All Elemental DMG dealt by 14%.

> Increases this Kibo's All Elemental DMG dealt by 14%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **EARTH_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122104` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **ICE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122105` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122106` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122107` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122109` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122108` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **NORMAL_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Horn — All elemental damage increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122110` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID NORMAL_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Elemental_Horns.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Steady I](../factors/Steady_I.md) (`532062`)
- Innate factor pool: [Steady II](../factors/Steady_II.md) (`532063`)
- Innate factor pool: [Steady III](../factors/Steady_III.md) (`532064`)
- Innate factor pool: [Proactive I](../factors/Proactive_I.md) (`532059`)
- Innate factor pool: [Proactive II](../factors/Proactive_II.md) (`532060`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
