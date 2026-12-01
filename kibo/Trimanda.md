# Trimanda

<img src="../img/kibo/500041.png" width="256" alt="Trimanda">

JP トリマンダ · id `500041` · element Earth · tier 5 · race Unique, Scale · role Attack

Variant name: Variant Trimanda

> Trimanda have hard fists shaped like triangular pyramids. Their imposing appearance matches their exceptional fighting power, and their hard shells are as useful on offense as on defense. They make formidable foes and reliable allies.

[← index](../README.md) · [Kibo Arena version](../arena/Trimanda.md)

## Evolution

| <img src="../img/kibo/500040.png" width="96" alt=""><br>[Airo](../kibo/Airo.md) | → Lv40 | <img src="../img/kibo/500041.png" width="96" alt=""><br>**Trimanda** | → Lv60, Veteran's Medal of Honor ×1 | <img src="../img/kibo/500042.png" width="96" alt=""><br>[Giganshaula](../kibo/Giganshaula.md) |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Mining](../farm/README.md#mining) | 20–35 |
| [Logging](../farm/README.md#logging) | 20–35 |

Home talents: [Logging Pioneer](../home-talents/Logging_Pioneer.md) I–III, [Logging Intuition](../home-talents/Logging_Intuition.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater.md) I–III, [Mining Pioneer](../home-talents/Mining_Pioneer.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_200304.md) I–III, [Mining Intuition](../home-talents/Mining_Intuition.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302021.png" width="48" alt=""> | [Gleaming Scale Film](../materials/Gleaming_Scale_Film.md) | 1 | 12 min | 5 |
| <img src="../img/material/302014.png" width="48" alt=""> | [Ghostlight Scale](../materials/Ghostlight_Scale.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 3 points

  <img src="../img/spawn/500041_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 1 point

  <img src="../img/spawn/500041_101.jpg" width="480" alt="Fleece City">

- **Lampblack Mine: Upper** — 1 point

## Special Skill

### Ground Smash — Special Skill

<img src="../img/skill/tex_icon_petskill_500042_02_3.png" width="48" alt="">

id `50004102` · JP グランドスマッシュ · internal 砸地锤击 · element Earth

Slams the target area, dealing Earth DMG to nearby enemies.

> Slams the area around the enemy, dealing up to {0} of ATK as Earth DMG to nearby enemies.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1628.7% | 0.9% |
| 2 | 1954.5% | 0.9% |
| 3 | 2443.2% | 0.9% |
| 4 | 2931.9% | 0.9% |
| 5 | 3257.7% | 0.9% |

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Trimanda - Exclusive 2 - Bloodburn Hammer damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 542.9% of current ATK[0] of self |
  | 2 | none | 651.5% of current ATK[0] of self |
  | 3 | none | 814.4% of current ATK[0] of self |
  | 4 | none | 977.3% of current ATK[0] of self |
  | 5 | none | 1085.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500041005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#54290\|2#0\|7#10000`

  Lv2: valueParam `1#65150\|2#0\|7#10000`

  Lv3: valueParam `1#81440\|2#0\|7#10000`

  Lv4: valueParam `1#97730\|2#0\|7#10000`

  Lv5: valueParam `1#108590\|2#0\|7#10000`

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

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

### Lock Roll — Skill

<img src="../img/skill/tex_icon_petskill_506004_3.png" width="48" alt="">

id `506004` · JP ロックロール · internal 岩石滚撞 · element Earth

Rolls forward and rams enemies, dealing Earth DMG in the area.

> Rolls forward and rams enemies, dealing {0} of ATK as Earth DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rock Roll - Damage — 35% - Earth Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK[0] of self |
  | 2 | none | 47.2% of current ATK[0] of self |
  | 3 | none | 59% of current ATK[0] of self |
  | 4 | none | 70.8% of current ATK[0] of self |
  | 5 | none | 78.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701360` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Co-op Attack

### Trimanda's Impale — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_3.png" width="48" alt="">

id `50004104` · JP トリマンダの突刺 · internal 三角突刺 · element Earth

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
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500041007` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

id `50004103`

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

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

[other Kibo with this trait](../traits/Expert_Hunter.md)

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
