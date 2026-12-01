# Blue Signa

<img src="../img/kibo/500187.png" width="256" alt="Blue Signa">

JP ブルーシィグナ · id `500187` · element Water Attribute · tier 5 · race Unique, Feather · role Burst

Variant name: Variant Blue Signa

> The grown Blue Signa is as splendid as the young Bluda once dreamed of being. Proud to have made that dream come true, it holds its chest high and looks on the bright side. Sometimes a quiet "quack, quack" gives away its true nature, but for the most part it's a graceful Kibo.

[← index](../README.md) · [Kibo Arena version](../arena/Blue_Signa.md)

## Evolution

| <img src="../img/kibo/500186.png" width="96" alt=""><br>[Bluda](../kibo/Bluda.md) | → Lv60 | <img src="../img/kibo/500187.png" width="96" alt=""><br>**Blue Signa** |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Watering](../farm/README.md#watering) | 40–60 |

Home talents: [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302020.png" width="48" alt=""> | [Sharp Beak](../materials/Sharp_Beak.md) | 1 | 12 min | 5 |
| <img src="../img/material/302013.png" width="48" alt=""> | [Speckled Flight Feather](../materials/Speckled_Flight_Feather.md) | 1 | 12 min | 5 |
| <img src="../img/material/308009.png" width="48" alt=""> | [Fresh Egg](../materials/Fresh_Egg.md) | 3 | 30 min | 6 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 28 points

  <img src="../img/spawn/500187_101.jpg" width="480" alt="Fleece City">

- **Rockwall Shield Lv. 4** — 1 point
- **Rapids Ward Lv. 3** — 1 point
- **Rapids Ward Lv. 4** — 1 point
- **Rapids Ward Lv. 5** — 1 point
- **TBD 2 Lv. 4** — 1 point
- **Tutorial - Morwyn SSR** — 1 point
- **Tutorial - Mitty SR** — 1 point

## Special Skill

### Wing Dance Spin — Special Skill

<img src="../img/skill/tex_icon_petskill_500186_02_6.png" width="48" alt="">

id `50018702` · JP 羽舞の旋撃 · internal 羽舞旋击 · element Water Attribute

Increases this Kibo's Break Efficiency and attacks the enemy, dealing Water DMG.

> Dances in leaps and gains "Break Efficiency Up (L)", increasing own Break Efficiency by {0} for 16s. Then repeatedly attacks enemies ahead, dealing up to {1} of ATK as Water DMG.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 25% | 1757.5% |
| 2 | 25% | 2108.5% |
| 3 | 25% | 2636% |
| 4 | 25% | 3162.5% |
| 5 | 25% | 3514% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 2 Bluda Charge — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 87.9% of current ATK[0] of self |
  | 2 | none | 105.4% of current ATK[0] of self |
  | 3 | none | 131.8% of current ATK[0] of self |
  | 4 | none | 158.1% of current ATK[0] of self |
  | 5 | none | 175.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500187001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8790\|2#0\|7#10000`

  Lv2: valueParam `1#10540\|2#0\|7#10000`

  Lv3: valueParam `1#13180\|2#0\|7#10000`

  Lv4: valueParam `1#15810\|2#0\|7#10000`

  Lv5: valueParam `1#17570\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 2 Blue Feather Charge finisher — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 175.7% of current ATK[0] of self |
  | 2 | none | 210.9% of current ATK[0] of self |
  | 3 | none | 263.6% of current ATK[0] of self |
  | 4 | none | 316.3% of current ATK[0] of self |
  | 5 | none | 351.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500187002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17570\|2#0\|7#10000`

  Lv2: valueParam `1#21090\|2#0\|7#10000`

  Lv3: valueParam `1#26360\|2#0\|7#10000`

  Lv4: valueParam `1#31630\|2#0\|7#10000`

  Lv5: valueParam `1#35140\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 2 Blue Feather Charge finisher 2 — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 175.7% of current ATK[0] of self |
  | 2 | none | 210.9% of current ATK[0] of self |
  | 3 | none | 263.6% of current ATK[0] of self |
  | 4 | none | 316.3% of current ATK[0] of self |
  | 5 | none | 351.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500187003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17570\|2#0\|7#10000`

  Lv2: valueParam `1#21090\|2#0\|7#10000`

  Lv3: valueParam `1#26360\|2#0\|7#10000`

  Lv4: valueParam `1#31630\|2#0\|7#10000`

  Lv5: valueParam `1#35140\|2#0\|7#10000`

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

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): break efficiency increased by 3 — break efficiency increased by [50.0%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2500 |
  | 2 | 16 s | 2500 |
  | 3 | 16 s | 2500 |
  | 4 | 16 s | 2500 |
  | 5 | 16 s | 2500 |

  <details><summary>raw data</summary>

  element `540071` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **BREAK_VALUE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Blue Signa - own break efficiency increased by 30%, lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 7000 |
  | 2 | 16 s | 8400 |
  | 3 | 16 s | 10500 |
  | 4 | 16 s | 12600 |
  | 5 | 16 s | 14000 |

  <details><summary>raw data</summary>

  element `500187011` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID BREAK_VALUE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#7000\|2#0\|7#10000`

  Lv2: valueParam `1#8400\|2#0\|7#10000`

  Lv3: valueParam `1#10500\|2#0\|7#10000`

  Lv4: valueParam `1#12600\|2#0\|7#10000`

  Lv5: valueParam `1#14000\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`600014` Fx, `500187004` FreezeFrame, `600016` Fx

</details>

## Skills

### Thunder Bubble Array — Skill

<img src="../img/skill/tex_icon_PetSkillPool_502103_6.png" width="48" alt="">

id `502103` · JP バブル雷陣 · internal 泡泡雷阵 · element Water Attribute

Spawns several bubbles near enemies for a short time. They explode on hit, dealing Water DMG and reducing ATK.

> For a short time, continuously spawns floating bubbles at random points near enemies. They explode on hit, dealing {0} of ATK as Water DMG per 1 explosion. Inflicts "ATK Down (L)", reducing enemy ATK by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.9% | 5% | 0% |
| 2 | 7% | 5% | 0% |
| 3 | 8.8% | 5% | 0% |
| 4 | 10.5% | 5% | 0% |
| 5 | 11.7% | 5% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Physical attack decreased by 2 — Physical attack decreased by [5.0%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -5% |
  | 2 | 16 s | -5% |
  | 3 | 16 s | -5% |
  | 4 | 16 s | -5% |
  | 5 | 16 s | -5% |

  <details><summary>raw data</summary>

  element `540043` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bubble Mine L3 - damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.9% of current ATK[0] of self |
  | 2 | none | 7% of current ATK[0] of self |
  | 3 | none | 8.8% of current ATK[0] of self |
  | 4 | none | 10.5% of current ATK[0] of self |
  | 5 | none | 11.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50210301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#590\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#700\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#880\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1170\|2#0\|3#0\|7#10000`

  </details>

### Water Jet Blast — Skill

<img src="../img/skill/tex_icon_PetSkillPool_502052_6.png" width="48" alt="">

id `502051` · JP 水流激射 · internal 激射水流 · element Water Attribute

Fires a powerful jet of water ahead, dealing Water DMG.

> Fires a powerful jet of water ahead, dealing {0} of ATK as Water DMG.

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
  *Developer note (machine-translated): [Final] Water Flow L1 - Laser damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50205101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Blue Signa's Water-Splitting Blade — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50018704` · JP ブルーシィグナの断水刃 · internal 蓝羽断水 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): [Final] Pet Blue Signa combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500187000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

### 宠物大招瞬移 — helper (blink)

id `50018703`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Water Spray — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101308` · JP 飛び散る水しぶき · internal 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wet weather — After using a special skill, the whole team's Water-type damage increases by 2%, up to a maximum of 20%.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510130802`: **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*
  - then applies element `510130802`: **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*

  duration: 1

  <details><summary>raw data</summary>

  element `510130801` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#290\|2#0`

  </details>

[other Kibo with this trait](../traits/Water_Spray.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Efficient I](../factors/Efficient_I.md) (`532056`)
- Innate factor pool: [Efficient II](../factors/Efficient_II.md) (`532057`)
- Innate factor pool: [Efficient III](../factors/Efficient_III.md) (`532058`)
- Innate factor pool: [Selfless I](../factors/Selfless_I.md) (`532065`)
- Innate factor pool: [Selfless II](../factors/Selfless_II.md) (`532066`)
- Innate factor pool: [Selfless III](../factors/Selfless_III.md) (`532067`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Valiant I](../factors/Valiant_I.md) (`533052`)
- Recommended: [Valiant II](../factors/Valiant_II.md) (`533053`)
- Recommended: [Valiant III](../factors/Valiant_III.md) (`533054`)
- Recommended: [Indomitable I](../factors/Indomitable_I_533055.md) (`533055`)
- Recommended: [Indomitable II](../factors/Indomitable_II_533056.md) (`533056`)
- Recommended: [Indomitable III](../factors/Indomitable_III_533057.md) (`533057`)
- Recommended: [Stubborn I](../factors/Stubborn_I.md) (`533091`)
- Recommended: [Stubborn II](../factors/Stubborn_II.md) (`533092`)
- Recommended: [Stubborn III](../factors/Stubborn_III.md) (`533093`)
- Recommended: [Belligerent I](../factors/Belligerent_I.md) (`533094`)
- Recommended: [Belligerent II](../factors/Belligerent_II.md) (`533095`)
- Recommended: [Belligerent III](../factors/Belligerent_III.md) (`533096`)
