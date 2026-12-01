# Rubeetle

<img src="../img/kibo/500139.png" width="256" alt="Rubeetle">

JP ルビートル · id `500139` · element Fire Attribute, Earth · tier 4 · race Unique, Molt · role Support

> Rubeetle store Fire Star Vessel energy in gemstones, giving them a warm, prickly feel to the touch. They are highly sensitive to gemstones in ore veins. If you mine a vein and find holes in it, a Rubeetle almost certainly made them.

[← index](../README.md) · [Kibo Arena version](../arena/Rubeetle.md)

## Evolution

| <img src="../img/kibo/500138.png" width="96" alt=""><br>[Rubitz](../kibo/Rubitz.md) | → Lv25 | <img src="../img/kibo/500139.png" width="96" alt=""><br>**Rubeetle** | → Lv40, Exceptionally Hard Ore ×1 | <img src="../img/kibo/500140.png" width="96" alt=""><br>[Crimzol](../kibo/Crimzol.md) |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Mining](../farm/README.md#mining) | 15–30 |
| [Kindling](../farm/README.md#kindling) | 15–30 |

Home talents: [Mining Pioneer](../home-talents/Mining_Pioneer.md) I–III, [Innate Refiner](../home-talents/Innate_Refiner.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_300303.md) I–III, [Refining Pioneer](../home-talents/Refining_Pioneer.md) I–III, [Mining Intuition](../home-talents/Mining_Intuition.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_200304.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302022.png" width="48" alt=""> | [Castoff Shell of Yore](../materials/Castoff_Shell_of_Yore.md) | 1 | 12 min | 5 |
| <img src="../img/material/302015.png" width="48" alt=""> | [Shifting Soft Shell](../materials/Shifting_Soft_Shell.md) | 1 | 12 min | 5 |
| <img src="../img/material/303014.png" width="48" alt=""> | [Rough Flameglow Stone](../materials/Rough_Flameglow_Stone.md) | 1 | 2 h | 0.50 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 9 points

  <img src="../img/spawn/500139_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 2 points

  <img src="../img/spawn/500139_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Red Crystal Shot — Special Skill

<img src="../img/skill/tex_icon_petskill_500140_01_1.png" width="48" alt="">

id `50013901` · JP 赤晶弾 · internal 赤晶飞射 · element Fire Attribute

Attacks enemies, dealing Fire DMG and increasing Fire allies' EX Power. Also grants all allies 1 Fire Mark.

> Throws 6 red crystal shards ahead, dealing {0} of ATK as Fire DMG to enemies per 1 shard. Also increases Fire allies' EX Power by {1} for 16s. The bonus increases by {2} per 1000 of this Kibo's base Max HP, up to {3}. Grants all allies 1 Fire Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 156.6% | 1.5% | 0.2% | 7.5% |
| 2 | 187.9% | 1.5% | 0.2% | 9% |
| 3 | 234.9% | 1.5% | 0.3% | 11.3% |
| 4 | 281.9% | 1.5% | 0.3% | 13.5% |
| 5 | 313.2% | 1.5% | 0.4% | 15% |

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
  *Developer note (machine-translated): [Final] Fire Attribute allies gain buff*
  - condition 10 with param 2
  - then applies element `500139014`: **MASTERY +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Final] Increases ultra-limit strength (percentage of HP)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500139013` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Increases ultra-limit strength (percentage of HP)*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(7.5, 1.5 + 0.000171 × base Max HP[4] of source)% |
  | 2 | 16 s | min(9, 1.5 + 0.000214 × base Max HP[4] of source)% |
  | 3 | 16 s | min(11.3, 1.5 + 0.00028 × base Max HP[4] of source)% |
  | 4 | 16 s | min(13.5, 1.5 + 0.000343 × base Max HP[4] of source)% |
  | 5 | 16 s | min(15, 1.5 + 0.000386 × base Max HP[4] of source)% |

  <details><summary>raw data</summary>

  element `500139014` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#171\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#214\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#280\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#343\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#386\|2#1500\|7#10000\|8#150`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Attribute Resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `150` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Resonance ATK boost ATK boost — ATK boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.5% |
  | 2 | -1 (as stored) | 0.5% |
  | 3 | -1 (as stored) | 0.5% |
  | 4 | -1 (as stored) | 0.5% |
  | 5 | -1 (as stored) | 0.5% |

  <details><summary>raw data</summary>

  element `151` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rubeetle - Exclusive 1 - explosion damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 156.6% of current ATK[0] of self |
  | 2 | none | 187.9% of current ATK[0] of self |
  | 3 | none | 234.9% of current ATK[0] of self |
  | 4 | none | 281.9% of current ATK[0] of self |
  | 5 | none | 313.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500139007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15660\|2#0\|7#10000`

  Lv2: valueParam `1#18790\|2#0\|7#10000`

  Lv3: valueParam `1#23490\|2#0\|7#10000`

  Lv4: valueParam `1#28190\|2#0\|7#10000`

  Lv5: valueParam `1#31320\|2#0\|7#10000`

  </details>

- `500139003`: no config asset
<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Skills

### Sweeping Flames — Skill

<img src="../img/skill/tex_icon_petskill_500766_02_1.png" width="48" alt="">

id `501041` · JP 火炎掃射 · internal 火焰扫射 · element Fire Attribute

Sweeps flames back and forth across a rectangular area ahead, dealing Fire DMG.

> Sweeps flames back and forth across a rectangular area ahead, dealing {0} of ATK as Fire DMG per 1 pass.

| Lv | {0} |
|---|---|
| 1 | 1.8% |
| 2 | 2.2% |
| 3 | 2.7% |
| 4 | 3.3% |
| 5 | 3.6% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Breath - base damage — 35% - Fire Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1.8% of current ATK[0] of self |
  | 2 | none | 2.2% of current ATK[0] of self |
  | 3 | none | 2.7% of current ATK[0] of self |
  | 4 | none | 3.3% of current ATK[0] of self |
  | 5 | none | 3.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50104101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#180\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#220\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#270\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#330\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#360\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Breath - base damage — 35% - Fire Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |
  | 2 | none | 35% of current ATK[0] of self |
  | 3 | none | 35% of current ATK[0] of self |
  | 4 | none | 35% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002160` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

### Rockfall Rain — Skill

<img src="../img/skill/tex_icon_petskill_506007_3.png" width="48" alt="">

id `506022` · JP 落石の雨 · internal 落石雨 · element Earth

Summons 3 falling rocks above the target location, dealing Earth DMG to enemies.

> Summons 3 falling rocks above the target location, dealing {0} of ATK as Earth DMG to enemies in the area per 1 rock.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Falling Rocks L2 - damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK[0] of self |
  | 2 | none | 21% of current ATK[0] of self |
  | 3 | none | 26.2% of current ATK[0] of self |
  | 4 | none | 31.5% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50602201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Co-op Attack

### Rubeetle's Rush — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50013904` · JP ルビートルの猛進 · internal 赤晶猛冲 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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

  element `500139001` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700301`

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

  duration: 1 · damage: none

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

id `50013903`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge Crystal — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101304` · JP チャージ結晶 · internal 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charging Crystal — Each time a Kibo skill is used, increase Overlimit Intensity by 2.5%, up to a maximum of 25%.*
  - condition 11 with param 13
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510130402`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*
  - then applies element `510130402`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*

  duration: 1

  <details><summary>raw data</summary>

  element `510130401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*

  duration: 1 · amount: 30 s

  <details><summary>raw data</summary>

  element `510130402` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#130\|2#0`

  </details>

[other Kibo with this trait](../traits/Charge_Crystal.md)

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
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
