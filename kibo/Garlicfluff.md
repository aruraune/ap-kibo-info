# Garlicfluff

<img src="../img/kibo/500896.png" width="256" alt="Garlicfluff">

JP 蒜絨 · id `500896` · element Wood Attribute · tier 3 · race Unique, Feather · role Burst

> The dust Garlicfluff sheds from its feathers gives off a pungent odor. A collision sends a cloud of dust into the air, making the smell even stronger. Garlicfluff uses this to drive off its enemies. Carefree by nature, it spends most of its time buried in the soil asleep. When it runs up against a problem it can't easily solve, it gives up at once. There's a saying in the Chen Dynasty comparing people who would rather avoid trouble to Garlicfluff.

[← index](../README.md) · [Kibo Arena version](../arena/Garlicfluff.md)

## Evolution

| <img src="../img/kibo/500896.png" width="96" alt=""><br>**Garlicfluff** | → Lv60 | <img src="../img/kibo/500897.png" width="96" alt=""><br>[Garlicbird](../kibo/Garlicbird.md) |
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

- **Sprout Valley** — 6 points

  <img src="../img/spawn/500896_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 5 points

  <img src="../img/spawn/500896_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Garlic in Full Bloom — Special Skill

<img src="../img/skill/tex_icon_petskill_500897_01_4.png" width="48" alt="">

id `50089601` · JP 大蒜の香り満開 · internal 蒜绒-宠物大招 · element Wood Attribute

Charges up in the air and rushes forward, dealing Wood DMG to enemies in its path. On hit, leaves acrid smoke at the point of impact. Enemies that touch it take more DMG, and allies who touch it gain Break Efficiency.

> Charges up in the air and rushes forward, dealing {0} of ATK as Wood DMG to enemies in its path. On hit, leaves acrid smoke at the point of impact for 5s. Enemies in the smoke take {1} more DMG, and allies gain {2} Break Efficiency. Own Break Efficiency also increases by {3} per 100 of this Kibo's base Break Value, up to {4}.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 498.4% | 2% | 7.5% | 2.5% | 37.5% |
| 2 | 598.1% | 2% | 7.5% | 3.1% | 45% |
| 3 | 747.6% | 2% | 7.5% | 4.1% | 56.3% |
| 4 | 897.2% | 2% | 7.5% | 5% | 67.5% |
| 5 | 996.8% | 2% | 7.5% | 5.6% | 75% |

**Cooldown in battle:** 12 s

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
  *Developer note (machine-translated): [Final] Garlicfluff - Ultimate — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 498.4% of current ATK[0] of self |
  | 2 | none | 598.1% of current ATK[0] of self |
  | 3 | none | 747.6% of current ATK[0] of self |
  | 4 | none | 897.2% of current ATK[0] of self |
  | 5 | none | 996.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500896000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#49840\|2#0`

  Lv2: valueParam `1#59810\|2#0`

  Lv3: valueParam `1#74760\|2#0`

  Lv4: valueParam `1#89720\|2#0`

  Lv5: valueParam `1#99680\|2#0`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Garlicfluff - Pungent Gas - Vulnerability*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | -200 |
  | 2 | 1 s | -200 |
  | 3 | 1 s | -200 |
  | 4 | 1 s | -200 |
  | 5 | 1 s | -200 |

  <details><summary>raw data</summary>

  element `500896003` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-200\|2#0\|7#10000`

  Lv2: valueParam `1#-200\|2#0\|7#10000`

  Lv3: valueParam `1#-200\|2#0\|7#10000`

  Lv4: valueParam `1#-200\|2#0\|7#10000`

  Lv5: valueParam `1#-200\|2#0\|7#10000`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Garlicfluff - Pungent Gas - Enhanced Break*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | min(3750, 750 + 250% of base BREAK_VALUE[4] of source) |
  | 2 | 1 s | min(4500, 750 + 312.5% of base BREAK_VALUE[4] of source) |
  | 3 | 1 s | min(5630, 750 + 406.67% of base BREAK_VALUE[4] of source) |
  | 4 | 1 s | min(6750, 750 + 500% of base BREAK_VALUE[4] of source) |
  | 5 | 1 s | min(7500, 750 + 562.5% of base BREAK_VALUE[4] of source) |

  <details><summary>raw data</summary>

  element `500896004` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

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

### A Whiff of Garlic — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50089602` · JP 大蒜の香り漂う · internal 蒜绒-合击技能 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Jabs down with its beak, dealing {0} of ATK as Wood DMG and heavy damage to the enemy's Posture Gauge.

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

  element `500896002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## Mounted Skill

### Mini Heli-Bird — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50029805_4.png" width="48" alt="">

id `50002307` · JP 小型ヘリバード · internal 坐骑技能 · element Wood Attribute

Flaps hard to rise a short distance straight up.

> Flaps hard to rise a short distance straight up.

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

### Trait — slot 603

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `5102048` · JP 特性 · internal 部署支援-技能

## Helper skills

### 蒜绒-瞬移 — helper (blink)

id `50089603`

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
