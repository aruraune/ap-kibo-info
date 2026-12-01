# Schnelf

<img src="../img/kibo/500001.png" width="256" alt="Schnelf">

JP シュネルフ · id `500001` · element Wind · tier 3 · race Unique, Beast · role Attack

> Schnelf are Kibo that move in packs. They have sturdy builds and are adept at concealing their presence. Only those who become the "head of the family" earn the right to lead other Schnelf.

[← index](../README.md) · [Kibo Arena version](../arena/Schnelf.md)

## Evolution

| <img src="../img/kibo/500092.png" width="96" alt=""><br>[Sweega](../kibo/Sweega.md) | → Lv20 | <img src="../img/kibo/500001.png" width="96" alt=""><br>**Schnelf** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Logging | 20–35 |

Home talents: Logging Pioneer I–III, Reliable Light Eater I–III, Logging Intuition I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 22 points

  <img src="../img/spawn/500001_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 10 points

  <img src="../img/spawn/500001_101.jpg" width="480" alt="Fleece City">

- **Sprout Valley - Medium** — 5 points
- **Sprout Valley - Low** — 2 points

## Special Skill

### Swiftwind Blade — Special Skill

<img src="../img/skill/tex_icon_petskill_500001_02_2.png" width="48" alt="">

id `50000102` · JP 瞬風の刃 · internal 迅风刃 · element Wind

Fires 3 Wind Blades that continually attack enemies, dealing Wind DMG.

> Swings its tail to fire 3 Spiral Wind Blades at the same enemy. Deals {0} of ATK as Wind DMG per 1 blade every 0.5s for 3s.

| Lv | {0} |
|---|---|
| 1 | 58.2% |
| 2 | 69.8% |
| 3 | 87.3% |
| 4 | 104.7% |
| 5 | 116.3% |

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Schnelf - Exclusive 2 - Wolf Wind Blade — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 58.2% of current ATK[0] of self |
  | 2 | none | 69.8% of current ATK[0] of self |
  | 3 | none | 87.3% of current ATK[0] of self |
  | 4 | none | 104.7% of current ATK[0] of self |
  | 5 | none | 116.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500001032` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5820\|2#0\|7#10000`

  Lv2: valueParam `1#6980\|2#0\|7#10000`

  Lv3: valueParam `1#8730\|2#0\|7#10000`

  Lv4: valueParam `1#10470\|2#0\|7#10000`

  Lv5: valueParam `1#11630\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Spin — Swift Wolf Tail Sweep 3500*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.7% of current ATK[0] of self |
  | 2 | none | 19.2% of current ATK[0] of self |
  | 3 | none | 24.7% of current ATK[0] of self |
  | 4 | none | 30.2% of current ATK[0] of self |
  | 5 | none | 35.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `300032005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1370\|2#0\|7#10000`

  Lv2: valueParam `1#1920\|2#0\|7#10000`

  Lv3: valueParam `1#2470\|2#0\|7#10000`

  Lv4: valueParam `1#3020\|2#0\|7#10000`

  Lv5: valueParam `1#3570\|2#0\|7#10000`

  </details>

## Skills

### Wind Blade — Skill

<img src="../img/skill/tex_icon_petskill_504001_2.png" width="48" alt="">

id `504001` · JP 風刃 · internal 风刃 · element Wind

Fires a wind blade at the target, dealing Wind DMG.

> Fires a Wind Blade at enemies, dealing {0} of ATK as Wind DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 43.7% | 0% | 0% |
| 2 | 52.4% | 0% | 0% |
| 3 | 65.6% | 0% | 0% |
| 4 | 78.7% | 0% | 0% |
| 5 | 87.4% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Blade - damage — 35% - Wind attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 43.7% of current ATK[0] of self |
  | 2 | none | 52.4% of current ATK[0] of self |
  | 3 | none | 65.6% of current ATK[0] of self |
  | 4 | none | 78.7% of current ATK[0] of self |
  | 5 | none | 87.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4370\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#6560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#8740\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

### Gale Charge — Skill

<img src="../img/skill/tex_icon_petskill_504004_2.png" width="48" alt="">

id `504004` · JP 烈風の突撃 · internal 狂风冲击 · element Wind

Charges forward, dealing Wind DMG to enemies in its path.

> Charges forward, dealing total {0} of ATK as Wind DMG to enemies in its path.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 174.9% | 0% | 0% |
| 2 | 209.7% | 0% | 0% |
| 3 | 262.2% | 0% | 0% |
| 4 | 314.7% | 0% | 0% |
| 5 | 349.5% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gale Impact-Damage — 35% - Wind Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 58.3% of current ATK[0] of self |
  | 2 | none | 69.9% of current ATK[0] of self |
  | 3 | none | 87.4% of current ATK[0] of self |
  | 4 | none | 104.9% of current ATK[0] of self |
  | 5 | none | 116.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701305` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#5830\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6990\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#8740\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#10490\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#11650\|2#0\|3#0\|7#10000`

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

### Schnelf's Bite — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50000112` · JP シュネルフの噛みつき · internal 迅狼咬 · element Wind

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Pounces at the enemy and bites, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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

  element `500001017` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle Gamepad Vibration - Pet - break Startup — L3, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512003` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

## World / fixed-slot skills

### 侧步-后撤 — slot 401

id `620001` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 15 s

### 侧步-左移 — slot 402

id `620002` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 15 s

### 侧步-右移 — slot 403

id `620003` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 15 s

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50000103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Hunter's Nose — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101209` · JP ハンターの嗅覚 · internal 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Hunter's Scent — When the target has a debuff, damage increased by 15%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510120901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Hunters_Nose.md)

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
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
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
