# Roccolo

<img src="../img/kibo/500051.png" width="256" alt="Roccolo">

JP ロッコロ · id `500051` · element Earth · tier 4 · race Unique, Scale · role Support

> Roccolo have extremely hard hides, shield-shaped armor on their heads, and spines all over their bodies. They're nocturnal and curl into a tight ball when attacked, leaving their opponents no opening. Cornered, a Roccolo rams its enemy with its armored body.

[← index](../README.md) · [Kibo Arena version](../arena/Roccolo.md)

## Evolution

| <img src="../img/kibo/500051.png" width="96" alt=""><br>**Roccolo** | → Lv40 | <img src="../img/kibo/500052.png" width="96" alt=""><br>[Senzaro](../kibo/Senzaro.md) | → Lv60, Buried Treasure ×1 | <img src="../img/kibo/500053.png" width="96" alt=""><br>[Granzalos](../kibo/Granzalos.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Mining | 35–50 |

Home talents: Mining Pioneer I–III, Reliable Light Eater I–III, Mining Intuition I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 13 points

  <img src="../img/spawn/500051_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 8 points

  <img src="../img/spawn/500051_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Rock Armor Charge — Special Skill

<img src="../img/skill/tex_icon_petskill_500053_02_3.png" width="48" alt="">

id `50005102` · JP 岩甲の突撃 · internal 岩甲突击 · element Earth

Attacks enemies for Earth DMG and increases all allies' DEF.

> Rams forward with its armored head, dealing {0} of ATK as Earth DMG to enemies ahead 4 times. Increases all allies' DEF by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 130.7% | 3.6% | 0.4% | 18% |
| 2 | 156.8% | 3.6% | 0.5% | 21.6% |
| 3 | 196% | 3.6% | 0.7% | 27% |
| 4 | 235.2% | 3.6% | 0.8% | 32.4% |
| 5 | 261.3% | 3.6% | 0.9% | 36% |

**Cooldown in battle:** 18 s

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
  *Developer note (machine-translated): [Final] Roccolo Exclusive 2 - damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 130.7% of current ATK[0] of self |
  | 2 | none | 156.8% of current ATK[0] of self |
  | 3 | none | 196% of current ATK[0] of self |
  | 4 | none | 235.2% of current ATK[0] of self |
  | 5 | none | 261.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500051020` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13070\|2#0\|7#10000`

  Lv2: valueParam `1#15680\|2#0\|7#10000`

  Lv3: valueParam `1#19600\|2#0\|7#10000`

  Lv4: valueParam `1#23520\|2#0\|7#10000`

  Lv5: valueParam `1#26130\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Drill Mountain Lizard - Exclusive 2 - Earthquake Wave Small Screen Shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500051008` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Displacement - Push Away*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500053036` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Roccolo - add defense boost to whole team — DEF increased, value based on own HP, lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(18, 3.6 + 0.000411 × base Max HP[4] of source)% |
  | 2 | 16 s | min(21.6, 3.6 + 0.000514 × base Max HP[4] of source)% |
  | 3 | 16 s | min(27, 3.6 + 0.000669 × base Max HP[4] of source)% |
  | 4 | 16 s | min(32.4, 3.6 + 0.000823 × base Max HP[4] of source)% |
  | 5 | 16 s | min(36, 3.6 + 0.000926 × base Max HP[4] of source)% |

  <details><summary>raw data</summary>

  element `500051010` (ConfigTChangePropertyElementParams) · combineType Cover, frequency 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#411\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#514\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#669\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#823\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#926\|2#3600\|7#10000\|8#360`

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

### Ground Shake — Skill

<img src="../img/skill/tex_icon_PetSkillPool_506061_3.png" width="48" alt="">

id `506061` · JP 地揺らし · internal 地震 · element Earth

Creates a wave of stored energy, then releases a shockwave that deals Earth DMG to enemies in range.

> Generates 1 wave at the designated location to build up power, dealing {0} of ATK as Earth DMG to nearby enemies. After a brief warning, releases a shockwave around itself, dealing {1} of ATK as Earth DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 10.9% | 10.9% | 0% |
| 2 | 13.1% | 13.1% | 0% |
| 3 | 16.4% | 16.4% | 0% |
| 4 | 19.7% | 19.7% | 0% |
| 5 | 21.9% | 21.9% | 0% |

**Cooldown in battle:** 4 s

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
  *Developer note (machine-translated): [Final] Earthquake L1 - damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.9% of current ATK[0] of self |
  | 2 | none | 13.1% of current ATK[0] of self |
  | 3 | none | 16.4% of current ATK[0] of self |
  | 4 | none | 19.7% of current ATK[0] of self |
  | 5 | none | 21.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50606101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1640\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2190\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Earthquake L1 - spread wave damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.7% of current ATK[0] of self |
  | 2 | none | 10.5% of current ATK[0] of self |
  | 3 | none | 13.1% of current ATK[0] of self |
  | 4 | none | 15.7% of current ATK[0] of self |
  | 5 | none | 17.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50606102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1750\|2#0\|3#0\|7#10000`

  </details>

### Rock Pillar — Skill

<img src="../img/skill/tex_icon_petskill_506011_3.png" width="48" alt="">

id `506031` · JP 岩柱 · internal 地刺 · element Earth

Uses Rock Pillar Thrust, dealing Earth DMG to enemies in range.

> Thrusts a Rock Pillar up from beneath the enemy, dealing {0} of ATK as Earth DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Earth Spike L1 - Damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50603101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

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

### Roccolo's Heavy Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_3.png" width="48" alt="">

id `50005104` · JP ロッコロの重撃 · internal 岩甲重击 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Earth DMG and heavy damage to its Posture Gauge.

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

  element `500051040` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

id `50005103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Layered Shell — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101109` · JP 積層の角質 · internal 积层角质

While above 80% HP, reduces DMG Taken by 60%.

> While above 80% HP, reduces DMG Taken by 60%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Layered Keratin — When HP is above 80%, Damage Reduction increased by 200%.*
  - chance roll: formula 222 `IF(self.CURRENT_HEALTH/self.MAXHP[0]>Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]>8000/10000,1,0)`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110902` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Layered Keratin — When HP is above 80%, Damage Reduction increased by 200%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 6000 |

  <details><summary>raw data</summary>

  element `510110901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#6000\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Repeat Add Tool — When HP is above 80%, Damage Reduction increased by 200%.*
  - chance roll: formula 222 `IF(self.CURRENT_HEALTH/self.MAXHP[0]>Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]>8000/10000,1,0)`
  - then applies element `510110901`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110905` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Remove Tool — When HP is above 80%, Damage Reduction increased by 200%.*
  - chance roll: formula 211 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<8000/10000,1,0)`
  - then applies element `510110904`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110903` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When HP is above 80%, damage reduction increased by 200%.*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |

  <details><summary>raw data</summary>

  element `510110904` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

[other Kibo with this trait](../traits/Layered_Shell.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
