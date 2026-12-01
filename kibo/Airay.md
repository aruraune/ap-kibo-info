# Airay

<img src="../img/kibo/500066.png" width="256" alt="Airay">

JP ピョンルー · id `500066` · element Water Attribute · tier 4 · race Unique, Scale · role Attack

Variant name: Variant Airay

> Airay has a flat, smooth body and a short, slender tail. Its little wings are still developing, and its biggest task is to practice flying and learn to balance in midair. It tires after flying for a while and curls up on the ground to rest.

[← index](../README.md) · [Kibo Arena version](../arena/Airay.md)

## Evolution

| <img src="../img/kibo/500066.png" width="96" alt=""><br>**Airay** | → Lv30 | <img src="../img/kibo/500067.png" width="96" alt=""><br>[Flyly](../kibo/Flyly.md) | → Lv60 | <img src="../img/kibo/500068.png" width="96" alt=""><br>[Staray](../kibo/Staray.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Watering | 20–35 |

Home talents: Watering Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 9 points

  <img src="../img/spawn/500066_100.jpg" width="480" alt="Sprout Valley">

- **Sprout Valley - Low** — 2 points
- **Tutorial - Metsa SSR** — 1 point
- **Sprout Valley - Medium** — 1 point

## Special Skill

### Flow Shot — Special Skill

<img src="../img/skill/tex_icon_petskill_500068_01_6.png" width="48" alt="">

id `50006601` · JP フローショット · internal 水流射击 · element Water Attribute

Attacks enemies for Water DMG.

> Launches 4 Water Pillars ahead in succession, dealing up to {0} of ATK as Water DMG to enemies.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1221.5% | 155.5% |
| 2 | 1466% | 217.7% |
| 3 | 1832.5% | 279.9% |
| 4 | 2199% | 342.1% |
| 5 | 2443.1% | 404.4% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pyonru Water Jet sustained attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 244.3% of current ATK[0] of self |
  | 2 | none | 293.2% of current ATK[0] of self |
  | 3 | none | 366.5% of current ATK[0] of self |
  | 4 | none | 439.8% of current ATK[0] of self |
  | 5 | none | 488.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500066001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#24430\|2#0\|7#10000`

  Lv2: valueParam `1#29320\|2#0\|7#10000`

  Lv3: valueParam `1#36650\|2#0\|7#10000`

  Lv4: valueParam `1#43980\|2#0\|7#10000`

  Lv5: valueParam `1#48860\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pyonru Water Jet finishing explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 488.6% of current ATK[0] of self |
  | 2 | none | 586.4% of current ATK[0] of self |
  | 3 | none | 733% of current ATK[0] of self |
  | 4 | none | 879.6% of current ATK[0] of self |
  | 5 | none | 977.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500066002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#48860\|2#0\|7#10000`

  Lv2: valueParam `1#58640\|2#0\|7#10000`

  Lv3: valueParam `1#73300\|2#0\|7#10000`

  Lv4: valueParam `1#87960\|2#0\|7#10000`

  Lv5: valueParam `1#97730\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500066003` (ConfigTFreezeFrameElementParams) · combineType Cover, elementType FreezeFrameElement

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

## Skills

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

### Bubble — Skill

<img src="../img/skill/tex_icon_petskill_502017_6.png" width="48" alt="">

id `502091` · JP バブル · internal 水泡 · element Water Attribute

Fires small bubbles at enemies, dealing Water DMG and reducing enemy ATK.

> Fires 3 small bubbles that drift slowly toward the enemy. Deals {0} of ATK as Water DMG per 1 bubble. Inflicts "ATK Down (S)" on enemies, reducing their ATK by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.4% | 2.5% | 0% |
| 2 | 5.3% | 2.5% | 0% |
| 3 | 6.6% | 2.5% | 0% |
| 4 | 8% | 2.5% | 0% |
| 5 | 8.9% | 2.5% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bubble L1 - bubble damage — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.4% of current ATK[0] of self |
  | 2 | none | 5.3% of current ATK[0] of self |
  | 3 | none | 6.6% of current ATK[0] of self |
  | 4 | none | 8% of current ATK[0] of self |
  | 5 | none | 8.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50209101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#530\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#800\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#890\|2#0\|3#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Physical ATK down 1 — Physical ATK down by [2.50%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2.5% |
  | 2 | 16 s | -2.5% |
  | 3 | 16 s | -2.5% |
  | 4 | 16 s | -2.5% |
  | 5 | 16 s | -2.5% |

  <details><summary>raw data</summary>

  element `540042` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

## Co-op Attack

### Sweep Tail — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50006604` · JP スイープテール · internal 曳尾击 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Punches enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet combo attack freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600010` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Universal Combo screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600011` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Pyonru combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500066000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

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

id `50006603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Water-Storing Throat — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101225` · JP 蓄水の喉 · internal 蓄水喉

Increases this Kibo's Water DMG by 14%.

> Increases this Kibo's Water DMG by 14%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Water Storage Throat — Every 20s, self gains large Water attribute damage increase, lasting 5s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Water-Storing_Throat.md)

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
- Innate factor pool: [Jovial I](../factors/Jovial_I.md) (`532044`)
- Innate factor pool: [Jovial II](../factors/Jovial_II.md) (`532045`)
- Innate factor pool: [Jovial III](../factors/Jovial_III.md) (`532046`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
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
