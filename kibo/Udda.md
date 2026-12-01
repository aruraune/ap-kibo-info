# Udda

<img src="../img/kibo/500516.png" width="256" alt="Udda">

JP ウッダ · id `500516` · element Wood Attribute · tier 5 · race Fantasy, Spirit · role Attack

> Lively Udda loves playing in the forest, but always returns to its chosen guardian sapling when it's time to rest. Nothing matters more to Udda than that sapling's growth. It carefully dusts the leaves with its own bushy tail. Udda has a special bond with the forest it calls home. Perhaps that's why anyone who mistreats one is said to meet with bad luck in the woods.

[← index](../README.md) · [Kibo Arena version](../arena/Udda.md)

## Evolution

| <img src="../img/kibo/500516.png" width="96" alt=""><br>**Udda** | → Lv40 | <img src="../img/kibo/500517.png" width="96" alt=""><br>[Lindy](../kibo/Lindy.md) | → Lv60 | <img src="../img/kibo/500518.png" width="96" alt=""><br>[Foley](../kibo/Foley.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 45–65 |
| Farming | 45–65 |

Home talents: Innate Spinner I–III, Innate Miller I–III, Innate Tanner I–III, Spinning Pioneer I–III, Tanning Pioneer I–III, Milling Pioneer I–III, Farming Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 25 points

  <img src="../img/spawn/500516_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Seed Volley — Special Skill

<img src="../img/skill/tex_icon_petskill_500518_01_4.png" width="48" alt="">

id `50051601` · JP 種の飛射 · internal 种子飞射 · element Wood Attribute

Consumes 1 Wood Mark to gain "CRIT DMG Up (S)", increasing CRIT DMG. Also releases a large number of seeds that deal Wood DMG to enemies in the area.

> Consumes 1 Wood Mark to gain "CRIT DMG Up (S)", increasing own CRIT DMG by {0} for 16s. Then flies up and fires 8 seeds at the enemy's location. Each time a seed pierces an enemy, it deals {1} of ATK as Wood DMG.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 4.5% | 102.7% |
| 2 | 4.5% | 123.2% |
| 3 | 4.5% | 154% |
| 4 | 4.5% | 184.8% |
| 5 | 4.5% | 205.3% |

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1 stack of Wood Tuning — 1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500516003` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [General] - Crit damage increased (small) — Kibo \| Crit damage increased by [4.5%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 450 |
  | 2 | 16 s | 450 |
  | 3 | 16 s | 450 |
  | 4 | 16 s | 450 |
  | 5 | 16 s | 450 |

  <details><summary>raw data</summary>

  element `540014` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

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
  *Developer note (machine-translated): [Final] Scattering Thorns - Bullet Damage — 35% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 102.7% of current ATK[0] of self |
  | 2 | none | 123.2% of current ATK[0] of self |
  | 3 | none | 154% of current ATK[0] of self |
  | 4 | none | 184.8% of current ATK[0] of self |
  | 5 | none | 205.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500516001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10270\|2#0\|7#10000`

  Lv2: valueParam `1#12320\|2#0\|7#10000`

  Lv3: valueParam `1#15400\|2#0\|7#10000`

  Lv4: valueParam `1#18480\|2#0\|7#10000`

  Lv5: valueParam `1#20530\|2#0\|7#10000`

  </details>

- **CRI_DMG flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Crit damage increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 3 s | 3200 |
  | 2 | 3 s | 3840 |
  | 3 | 3 s | 4800 |
  | 4 | 3 s | 5760 |
  | 5 | 3 s | 6400 |

  <details><summary>raw data</summary>

  element `500516004` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3200\|2#0\|7#10000`

  Lv2: valueParam `1#3840\|2#0\|7#10000`

  Lv3: valueParam `1#4800\|2#0\|7#10000`

  Lv4: valueParam `1#5760\|2#0\|7#10000`

  Lv5: valueParam `1#6400\|2#0\|7#10000`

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

### Seed Blast — Skill

<img src="../img/skill/tex_icon_petskill_505010_4.png" width="48" alt="">

id `505033` · JP 種ブラスト · internal 爆破种子 · element Wood Attribute

Fires 1 seed that splits and explodes on hitting an enemy, dealing Wood DMG.

> Fires 1 seed. On hitting an enemy, it splits into smaller seeds that explode. The initial hit deals {0} of ATK as Wood DMG, and the smaller seeds deal {1} of ATK as Wood DMG per 1 hit.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 15.7% | 6.1% |
| 2 | 18.9% | 7.3% |
| 3 | 23.6% | 9.2% |
| 4 | 28.3% | 11% |
| 5 | 31.5% | 12.2% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Seed Scatter Bomb 1 - Damage — 20% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15.7% of current ATK[0] of self |
  | 2 | none | 18.9% of current ATK[0] of self |
  | 3 | none | 23.6% of current ATK[0] of self |
  | 4 | none | 28.3% of current ATK[0] of self |
  | 5 | none | 31.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50503301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1890\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3150\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Seed Bomb Damage - 7% Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.1% of current ATK[0] of self |
  | 2 | none | 7.3% of current ATK[0] of self |
  | 3 | none | 9.2% of current ATK[0] of self |
  | 4 | none | 11% of current ATK[0] of self |
  | 5 | none | 12.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50503302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#610\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#920\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1100\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1220\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Udda's Heavy Blow — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50051604` · JP ウッダの重撃 · internal 兜兜重击 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Udda combo damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500516008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50051603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Clever and Cute — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): On entry, ATK increased by 30% for 5s.*
  - then applies element `510151401`
  - then applies element `510151402`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510151403` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 14% |

  <details><summary>raw data</summary>

  element `510151401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1400 |

  <details><summary>raw data</summary>

  element `510151402` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Clever_and_Cute.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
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
