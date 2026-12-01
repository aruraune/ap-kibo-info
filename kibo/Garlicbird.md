# Garlicbird

<img src="../img/kibo/500897.png" width="256" alt="Garlicbird">

JP 蒜鳥 · id `500897` · element Wood Attribute · tier 3 · race Unique, Feather · role Burst

> Garlicbird's body is springy, and its feathers are soft and fluffy. Even a light touch makes it shed plenty of pungent feather dust, so it's good at driving enemies away. Garlicbird is quite short-tempered and bounces around in anger at the smallest slight. It's forgetful, though, and soon has no idea what upset it. Then something else catches its interest.

[← index](../README.md) · [Kibo Arena version](../arena/Garlicbird.md)

## Evolution

| <img src="../img/kibo/500896.png" width="96" alt=""><br>[Garlicfluff](../kibo/Garlicfluff.md) | → Lv60 | <img src="../img/kibo/500897.png" width="96" alt=""><br>**Garlicbird** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Farming | 25–40 |

Home talents: Farming Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 7 points

  <img src="../img/spawn/500897_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 5 points

  <img src="../img/spawn/500897_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Soaked in Flavor — Special Skill

<img src="../img/skill/tex_icon_petskill_500897_01_4.png" width="48" alt="">

id `50089701` · JP 味しみしみ · internal 蒜鸟-宠物大招 · element Wood Attribute

Leaps in anger 3 times. Each landing deals Wood DMG to enemies in the area and leaves acrid smoke. Enemies that touch the smoke take more DMG, and allies gain Break Efficiency.

> Leaps in anger 3 times. Each of the first 2 landings deals {0} of ATK as Wood DMG to enemies in the area. The 3rd deals {1} of ATK as Wood DMG and leaves acrid smoke for 5s. Increases DMG taken by enemies touching the smoke by {2} and increases allies' Break Efficiency by {3}. For every 100 base Break Value this Kibo has, its own Break Efficiency increases by an additional {4}, up to {5}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 83.1% | 110.8% | 2% | 7.5% | 2.5% | 37.5% |
| 2 | 99.7% | 132.9% | 2% | 7.5% | 3.1% | 45% |
| 3 | 124.6% | 166.1% | 2% | 7.5% | 4.1% | 56.3% |
| 4 | 149.5% | 199.4% | 2% | 7.5% | 5% | 67.5% |
| 5 | 166.1% | 221.5% | 2% | 7.5% | 5.6% | 75% |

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
  *Developer note (machine-translated): [Final] Garlicbird - Ultimate - Stage 1 & 2 — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 83.1% of current ATK[0] of self |
  | 2 | none | 99.7% of current ATK[0] of self |
  | 3 | none | 124.6% of current ATK[0] of self |
  | 4 | none | 149.5% of current ATK[0] of self |
  | 5 | none | 166.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500897000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8310\|2#0`

  Lv2: valueParam `1#9970\|2#0`

  Lv3: valueParam `1#12460\|2#0`

  Lv4: valueParam `1#14950\|2#0`

  Lv5: valueParam `1#16610\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Garlicbird - Ultimate - Stage 3 — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 110.8% of current ATK[0] of self |
  | 2 | none | 132.9% of current ATK[0] of self |
  | 3 | none | 166.1% of current ATK[0] of self |
  | 4 | none | 199.4% of current ATK[0] of self |
  | 5 | none | 221.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500897002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11080\|2#0`

  Lv2: valueParam `1#13290\|2#0`

  Lv3: valueParam `1#16610\|2#0`

  Lv4: valueParam `1#19940\|2#0`

  Lv5: valueParam `1#22150\|2#0`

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

- **SUFFER_DMGDOWN flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Garlicbird - Pungent Gas - Vulnerability*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | -200 |
  | 2 | 1 s | -200 |
  | 3 | 1 s | -200 |
  | 4 | 1 s | -200 |
  | 5 | 1 s | -200 |

  <details><summary>raw data</summary>

  element `500897005` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-200\|2#0\|7#10000`

  Lv2: valueParam `1#-200\|2#0\|7#10000`

  Lv3: valueParam `1#-200\|2#0\|7#10000`

  Lv4: valueParam `1#-200\|2#0\|7#10000`

  Lv5: valueParam `1#-200\|2#0\|7#10000`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Garlicbird - Pungent Gas - Enhanced Break*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | min(3750, 750 + 250% of base BREAK_VALUE[4] of source) |
  | 2 | 1 s | min(4500, 750 + 312.5% of base BREAK_VALUE[4] of source) |
  | 3 | 1 s | min(5630, 750 + 406.67% of base BREAK_VALUE[4] of source) |
  | 4 | 1 s | min(6750, 750 + 500% of base BREAK_VALUE[4] of source) |
  | 5 | 1 s | min(7500, 750 + 562.5% of base BREAK_VALUE[4] of source) |

  <details><summary>raw data</summary>

  element `500897006` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2060 `F_MIN(B,(source.BREAK_VALUE[4]*A)/10000+H)`

  Lv1: valueParam `1#25000\|2#3750\|7#10000\|8#750`

  Lv2: valueParam `1#31250\|2#4500\|7#10000\|8#750`

  Lv3: valueParam `1#40667\|2#5630\|7#10000\|8#750`

  Lv4: valueParam `1#50000\|2#6750\|7#10000\|8#750`

  Lv5: valueParam `1#56250\|2#7500\|7#10000\|8#750`

  </details>

## Skills

### 3x Leaf Blade — Skill

<img src="../img/skill/tex_icon_petskill_505002_4.png" width="48" alt="">

id `505061` · JP 3連葉刃 · internal 多重飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 flying blades at enemies, dealing {0} of ATK as Wood DMG per 1 blade.

| Lv | {0} |
|---|---|
| 1 | 7.3% |
| 2 | 8.7% |
| 3 | 10.9% |
| 4 | 13.1% |
| 5 | 14.6% |

**Cooldown in battle:** 4 s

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flying Leaf Shuttle - Damage — - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50506101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Garlic, Garlic — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50089702` · JP 大蒜、大蒜 · internal 蒜鸟-合击技能 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Delivers a powerful headbutt ahead, dealing {0} of ATK as Wood DMG and heavy damage to enemy Posture Gauge.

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

  element `500897001` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## Mounted Skill

### Heli-Bird — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50002406_4.png" width="48" alt="">

id `50002408` · JP ヘリバード · internal 紧急爬升 · element Wood Attribute

Beats its wings hard to rise straight up.

> Beats its wings hard to rise straight up.

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

## World / fixed-slot skills

### 木-解密技能 — world skill: Attack

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wood attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 菜鸡-摸摸 — slot 50206

id `50002414`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.1 s

### 关卡-沟通-木 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-木 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700207`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-木 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700307`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 蒜鸟-瞬移 — helper (blink)

id `50089703`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Plant Toxin — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101515` · JP 植物の毒素 · internal 植物毒素

When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

> When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Plant Toxin — When dealing Wood-attribute damage, 15% chance to apply Poison*
  - condition 8 with param 34
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8500,1,0)`
  - then applies element `14001`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510151501` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): DoT Damage Generic Poison*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14001]*source.ATK[0]*40/10000` |

  <details><summary>raw data</summary>

  element `14001` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 9, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

[other Kibo with this trait](../traits/Plant_Toxin.md)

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
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
