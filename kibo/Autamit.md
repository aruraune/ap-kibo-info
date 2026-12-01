# Autamit

<img src="../img/kibo/500470.png" width="256" alt="Autamit">

JP オータミット · id `500470` · element Earth · tier 4 · race Fantasy, Automaton · role Attack

> Autamit's eyebrows and eyes always droop, giving it a sad face. The expression never changes, whatever it's actually feeling. It expresses itself through body language and attacks anything that might threaten farmland with relentless persistence.

[← index](../README.md) · [Kibo Arena version](../arena/Autamit.md)

## Evolution

| <img src="../img/kibo/500469.png" width="96" alt=""><br>[Scareclaw](../kibo/Scareclaw.md) | → Lv60 | <img src="../img/kibo/500470.png" width="96" alt=""><br>**Autamit** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 25–45 |
| Smithing | 25–45 |
| Farming | 25–45 |

Home talents: Innate Spinner I–III, Innate Miller I–III, Innate Tanner I–III, Spinning Pioneer I–III, Tanning Pioneer I–III, Milling Pioneer I–III, Reliable Light Eater I–III, Forging Pioneer I–III, Farming Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 18 points

  <img src="../img/spawn/500470_101.jpg" width="480" alt="Fleece City">

- **Rockwall Shield Lv. 5** — 1 point

## Special Skill

### Scythe Storm — Special Skill

<img src="../img/skill/tex_icon_petskill_500470_01_3.png" width="48" alt="">

id `50047001` · JP サイスストーム · internal 镰舞风暴 · element Earth

Deals Earth DMG to nearby enemies and increases the Earth DMG they take.

> Spins into enemies, dealing up to {0} of ATK as Earth DMG. Then leaps into the air and brings down the scythe, dealing up to {1} of ATK as Earth DMG. Inflicts "Earth DMG Taken Up (S)" on enemies hit, increasing the Earth DMG they take by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 977.4% | 814.5% | 4.5% |
| 2 | 1173% | 977.4% | 4.5% |
| 3 | 1465.8% | 1221.5% | 4.5% |
| 4 | 1759.2% | 1466% | 4.5% |
| 5 | 1954.8% | 1628.9% | 4.5% |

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK[0] of self |
  | 2 | none | 195.5% of current ATK[0] of self |
  | 3 | none | 244.3% of current ATK[0] of self |
  | 4 | none | 293.2% of current ATK[0] of self |
  | 5 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500470005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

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

- **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Earth element resistance -1 — Earth element resistance reduced by [4.5%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -450 |
  | 2 | 16 s | -450 |
  | 3 | 16 s | -450 |
  | 4 | 16 s | -450 |
  | 5 | 16 s | -450 |

  <details><summary>raw data</summary>

  element `540060` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID EARTH_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK[0] of self |
  | 2 | none | 195.5% of current ATK[0] of self |
  | 3 | none | 244.3% of current ATK[0] of self |
  | 4 | none | 293.2% of current ATK[0] of self |
  | 5 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500470006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 325.8% of current ATK[0] of self |
  | 2 | none | 390.9% of current ATK[0] of self |
  | 3 | none | 488.6% of current ATK[0] of self |
  | 4 | none | 586.4% of current ATK[0] of self |
  | 5 | none | 651.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500470035` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#32580\|2#0\|7#10000`

  Lv2: valueParam `1#39090\|2#0\|7#10000`

  Lv3: valueParam `1#48860\|2#0\|7#10000`

  Lv4: valueParam `1#58640\|2#0\|7#10000`

  Lv5: valueParam `1#65150\|2#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK[0] of self |
  | 2 | none | 195.5% of current ATK[0] of self |
  | 3 | none | 244.3% of current ATK[0] of self |
  | 4 | none | 293.2% of current ATK[0] of self |
  | 5 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500470028` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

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

- **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Earth resistance -10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 6 s | 16290 |
  | 2 | 6 s | 19550 |
  | 3 | 6 s | 24430 |
  | 4 | 6 s | 29320 |
  | 5 | 6 s | 32580 |

  <details><summary>raw data</summary>

  element `500470041` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

  </details>

## Skills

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

### Stone-Piercing Slash — Skill

<img src="../img/skill/tex_icon_petskill_506002_3.png" width="48" alt="">

id `506002` · JP 石穿の斬撃 · internal 岩韧斩 · element Earth

Slashes forward, dealing Earth DMG to enemies in the area.

> Slashes ahead, dealing up to {0} of ATK as Earth DMG to enemies in a cone.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.1% | 0% | 0% |
| 3 | 59.1% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.6% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rock Tenacity Slash - Damage — 35% - Earth Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK[0] of self |
  | 2 | none | 15.7% of current ATK[0] of self |
  | 3 | none | 19.7% of current ATK[0] of self |
  | 4 | none | 23.6% of current ATK[0] of self |
  | 5 | none | 26.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701358` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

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

### Autamit's assault — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_3.png" width="48" alt="">

id `50047007` · JP オータミットの突襲 · internal 秋日突袭 · element Earth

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Pet Swift Wolf combo skill (break) bullet*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500470019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50047006`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Mind's Eye — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101316` · JP 心眼 · internal 心眼

Increases this Kibo's CRIT DMG by 22%.

> Increases this Kibo's CRIT DMG by 22%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mind's Eye — Critical damage increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2200 |

  <details><summary>raw data</summary>

  element `510131601` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2200\|2#0`

  </details>

[other Kibo with this trait](../traits/Minds_Eye.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce I](../factors/Fierce_I.md) (`532050`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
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
