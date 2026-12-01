# Grinmask

<img src="../img/kibo/500319.png" width="256" alt="Grinmask">

JP 笑般若 · id `500319` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role Attack

> Grinmask is a capricious Kibo that likes lurking in dim places, breathing fire as it laughs or playing pranks on children. Playful by nature, it delights in startling people. Ignore it, though, and it starts sulking before flying into a rage!

[← index](../README.md) · [Kibo Arena version](../arena/Grinmask.md)

## Evolution

| <img src="../img/kibo/500319.png" width="96" alt=""><br>**Grinmask** | → Lv40 | <img src="../img/kibo/500320.png" width="96" alt=""><br>[Wrathmask](../kibo/Wrathmask.md) | → Lv60 | <img src="../img/kibo/500321.png" width="96" alt=""><br>[Hellmask](../kibo/Hellmask.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Smithing | 10–70 |
| Element | 10–70 |

Home talents: Reliable Light Eater I–III, Forging Pioneer I–III, Elemental Pioneer I–III, Innate Element Crafter I–III, Dark Element Master I–III, Fire Element Expert I–III

## Special Skill

### Will-o'-the-Wisp Breath — Special Skill

<img src="../img/skill/tex_icon_petskill_500321_01_9.png" width="48" alt="">

id `50031901` · JP 鬼火の息 · internal 鬼火吐息 · element Dark

Attacks nearby enemies, dealing Dark DMG and increasing Dark Break Efficiency against them.

> Releases a burst of power and breathes flames forward, dealing up to {0} of ATK as Dark DMG to enemies. Inflicts "Dark Break Efficiency Up (S)" on hit, increasing Dark Break Efficiency against those enemies by {1} for 16s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1159.6% | 12.5% |
| 2 | 1391.8% | 12.5% |
| 3 | 1740.1% | 12.5% |
| 4 | 2087.7% | 12.5% |
| 5 | 2319.9% | 12.5% |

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Grinmask Buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500319004` (ConfigTBuffElementParams) · maxCount 9999, combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **WDM_DARK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Dark stance break efficiency increased by 1 [10%]*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1250 |
  | 2 | 16 s | 1250 |
  | 3 | 16 s | 1250 |
  | 4 | 16 s | 1250 |
  | 5 | 16 s | 1250 |

  <details><summary>raw data</summary>

  element `500319008` (ConfigTChangePropertyElementParams) · maxCount 9999, combineType Cover, combineNumber 1, attributeID WDM_DARK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1250\|2#0`

  Lv2: valueParam `1#1250\|2#0`

  Lv3: valueParam `1#1250\|2#0`

  Lv4: valueParam `1#1250\|2#0`

  Lv5: valueParam `1#1250\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Grinmask Flame Breath - base damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 140.8% of current ATK[0] of self |
  | 2 | none | 169% of current ATK[0] of self |
  | 3 | none | 211.3% of current ATK[0] of self |
  | 4 | none | 253.5% of current ATK[0] of self |
  | 5 | none | 281.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500319001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14080\|2#0`

  Lv2: valueParam `1#16900\|2#0`

  Lv3: valueParam `1#21130\|2#0`

  Lv4: valueParam `1#25350\|2#0`

  Lv5: valueParam `1#28170\|2#0`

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
  *Developer note (machine-translated): [Final] Grinmask Fire Ring - first explosion — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 174% of current ATK[0] of self |
  | 2 | none | 208.8% of current ATK[0] of self |
  | 3 | none | 261% of current ATK[0] of self |
  | 4 | none | 313.2% of current ATK[0] of self |
  | 5 | none | 348% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500319003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17400\|2#0`

  Lv2: valueParam `1#20880\|2#0`

  Lv3: valueParam `1#26100\|2#0`

  Lv4: valueParam `1#31320\|2#0`

  Lv5: valueParam `1#34800\|2#0`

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

### Dark Star — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509020_9.png" width="48" alt="">

id `509020` · JP 暗星 · internal 暗星 · element Dark

Fires 2 dark stars at the enemy, dealing Dark DMG.

> Fires 2 Dark Stars at enemies, dealing {0} of ATK as Dark DMG per 1 star.

| Lv | {0} |
|---|---|
| 1 | 10.9% |
| 2 | 13.1% |
| 3 | 16.4% |
| 4 | 19.7% |
| 5 | 21.9% |

**Cooldown in battle:** 1 s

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - dark floating cannon star bullet - damage — 17%-Dark element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.9% of current ATK[0] of self |
  | 2 | none | 13.1% of current ATK[0] of self |
  | 3 | none | 16.4% of current ATK[0] of self |
  | 4 | none | 19.7% of current ATK[0] of self |
  | 5 | none | 21.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50902001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1640\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2190\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Grinmask's Claws — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50031903` · JP 笑般若の爪 · internal 般若爪 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): [Final] Grinmask combo — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500319005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## World / fixed-slot skills

### 暗-解密技能 — world skill: Attack

id `509101` · element Dark

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-暗 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700309`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 火-解密技能 — slot 507

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-火 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 笑般若—瞬移 — helper (blink)

id `50031902`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Darkflame Erosion — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101609` · JP 闇炎の侵蝕 · internal 暗焰侵蚀

Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

> Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Darkflame Erosion — Attacks gradually increase own attack and reduce enemy dark/fire resistance*
  - then applies element `510160902`
  - then applies element `510160903`
  - then applies element `510160904`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510160901` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Attack increased by 1%, stacks 10 times*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 0.5% |

  <details><summary>raw data</summary>

  element `510160902` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#50\|2#0`

  </details>

- **DARK_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark resistance reduced by 1%, stacks 10 times*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -40 |

  <details><summary>raw data</summary>

  element `510160903` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-40\|2#0`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire resistance reduced by 1%, stacks 10 times*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -40 |

  <details><summary>raw data</summary>

  element `510160904` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-40\|2#0`

  </details>

[other Kibo with this trait](../traits/Darkflame_Erosion.md)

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
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
