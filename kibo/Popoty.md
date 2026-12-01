# Popoty

<img src="../img/kibo/500357.png" width="256" alt="Popoty">

JP ポポティ · id `500357` · element Wind, Wood Attribute · tier 4 · race Fantasy, Spirit · role Healing

> This Kibo is so light that a puff of wind can lift it away. Rumor has it that some Popoty circled the continent when they were little, then let the sea breeze carry them out over the waves to the very edge of the world.

[← index](../README.md) · [Kibo Arena version](../arena/Popoty.md)

## Evolution

| <img src="../img/kibo/500357.png" width="96" alt=""><br>**Popoty** | → Lv60 | <img src="../img/kibo/500358.png" width="96" alt=""><br>[Whoappo](../kibo/Whoappo.md) |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Farming](../farm/README.md#farming) | 40–60 |

Home talents: [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 18 min | 3.33 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 18 min | 3.33 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 59 points

  <img src="../img/spawn/500357_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Healing Gale — Special Skill

<img src="../img/skill/tex_icon_petskill_500358_01_2.png" width="48" alt="">

id `50035701` · JP 治癒の疾風 · internal 迅愈之风 · element Wind

Restores HP to nearby allies and increases their Movement Speed.

> Restores HP to nearby allies equal to {0} of this Kibo's Max HP. Also grants "Movement Speed Up (S)", increasing Movement Speed by {1} for 16s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 5.4% | 5% |
| 2 | 6.5% | 5% |
| 3 | 8.1% | 5% |
| 4 | 9.8% | 5% |
| 5 | 10.9% | 5% |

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

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Movement speed increase 1 — Movement speed increase [10%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 500 |
  | 2 | 16 s | 500 |
  | 3 | 16 s | 500 |
  | 4 | 16 s | 500 |
  | 5 | 16 s | 500 |

  <details><summary>raw data</summary>

  element `540082` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 10, attributeID SPEED_RATIO, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Popoty Guard buff - recovery*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.4% of current Max HP[0] of self |
  | 2 | none | 6.5% of current Max HP[0] of self |
  | 3 | none | 8.1% of current Max HP[0] of self |
  | 4 | none | 9.8% of current Max HP[0] of self |
  | 5 | none | 10.9% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500357002` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#540\|2#0\|7#10000`

  Lv2: valueParam `1#650\|2#0\|7#10000`

  Lv3: valueParam `1#810\|2#0\|7#10000`

  Lv4: valueParam `1#980\|2#0\|7#10000`

  Lv5: valueParam `1#1090\|2#0\|7#10000`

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

<details><summary>visual-only effects (1)</summary>

`600017` Fx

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

### Spiral Wind Shot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504061_2.png" width="48" alt="">

id `504061` · JP 螺旋風弾 · internal 螺旋风弹 · element Wind

Fires 1 spiraling wind shot, dealing Wind DMG to enemies.

> Fires 1 Spiral Wind Shot at enemies, dealing up to {0} of ATK as Wind DMG every 1s for 3.5s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Bullet - damage — 35% - Wind attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Popoty's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50035704` · JP ポポティの突撃 · internal 啵丁冲击 · element Wind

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

  element `500357000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

### 木-解密技能 — slot 507

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wood attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-木 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700107`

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

id `50035703`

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
- Innate factor pool: [Caring I](../factors/Caring_I.md) (`532086`)
- Innate factor pool: [Caring II](../factors/Caring_II.md) (`532087`)
- Innate factor pool: [Caring III](../factors/Caring_III.md) (`532088`)
- Innate factor pool: [Altruistic I](../factors/Altruistic_I.md) (`532101`)
- Innate factor pool: [Altruistic II](../factors/Altruistic_II.md) (`532102`)
- Innate factor pool: [Altruistic III](../factors/Altruistic_III.md) (`532103`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
