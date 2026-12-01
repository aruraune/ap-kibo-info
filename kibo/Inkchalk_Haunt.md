# Inkchalk Haunt

<img src="../img/kibo/500558.png" width="256" alt="Inkchalk Haunt">

JP 黒白無安 · id `500558` · element Dark · tier 4 · race Fantasy, Spirit · role Support

> Just as when they were young, the two halves of an Inkchalk Haunt can't stray far from each other. They favor the Dark element, so they often linger in dim places, hunting for "malice" to feed on. Perhaps that's why their faces have grown gloomy over time. They still can't figure out why intelligent folk are growing more afraid of them. Sometimes they try to put on a friendly face, only to make the other person cry even harder...

[← index](../README.md) · [Kibo Arena version](../arena/Inkchalk_Haunt.md)

## Evolution

| <img src="../img/kibo/500557.png" width="96" alt=""><br>[Inky & Chalky](../kibo/Inky__Chalky.md) | → Lv60 | <img src="../img/kibo/500558.png" width="96" alt=""><br>**Inkchalk Haunt** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 40–60 |
| Element | 40–60 |

Home talents: Innate Spinner I–III, Innate Miller I–III, Innate Tanner I–III, Innate Element Crafter I–III, Elemental Pioneer I–III, Tanning Pioneer I–III, Spinning Pioneer I–III, Milling Pioneer I–III, Dark Element Master I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 2 points

  <img src="../img/spawn/500558_101.jpg" width="480" alt="Fleece City">

- **Tutorial - Lan Xiangzi SR** — 1 point

## Special Skill

### Soul-Draining Barrier — Special Skill

<img src="../img/skill/tex_icon_petskill_500558_01_9.png" width="48" alt="">

id `50055801` · JP 吸魂結界 · internal 摄灵领域 · element Dark

Deals Dark DMG to nearby enemies multiple times and increases all allies' CRIT DMG. Also grants all allies 1 Dark Mark.

> Creates a field that deals up to {0} of ATK as Dark DMG to enemies in range. Also increases all allies' CRIT DMG by {1} for 16s. The bonus increases by {2} per 10% of this Kibo's base CRIT Rate, up to {3}. Grants all allies 1 Dark Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 88.5% | 1.5% | 0.9% | 7.5% |
| 2 | 106.2% | 1.5% | 1.1% | 9% |
| 3 | 133% | 1.5% | 1.4% | 11.3% |
| 4 | 159.3% | 1.5% | 1.7% | 13.5% |
| 5 | 177% | 1.5% | 1.9% | 15% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Inkchalk Haunt damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 14.5% of current ATK[0] of self |
  | 2 | none | 17.4% of current ATK[0] of self |
  | 3 | none | 21.8% of current ATK[0] of self |
  | 4 | none | 26.1% of current ATK[0] of self |
  | 5 | none | 29% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500558000` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1450\|2#0\|7#10000`

  Lv2: valueParam `1#1740\|2#0\|7#10000`

  Lv3: valueParam `1#2180\|2#0\|7#10000`

  Lv4: valueParam `1#2610\|2#0\|7#10000`

  Lv5: valueParam `1#2900\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **CRI_DMG +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Inkchalk Haunt - Crit damage increase — Value based on own crit rate, lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(7.5, 1.5 + 0.000857 × base Crit Rate[4] of source)% |
  | 2 | 16 s | min(9, 1.5 + 0.001071 × base Crit Rate[4] of source)% |
  | 3 | 16 s | min(11.3, 1.5 + 0.0014 × base Crit Rate[4] of source)% |
  | 4 | 16 s | min(13.5, 1.5 + 0.001714 × base Crit Rate[4] of source)% |
  | 5 | 16 s | min(15, 1.5 + 0.001929 × base Crit Rate[4] of source)% |

  <details><summary>raw data</summary>

  element `500558019` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI_DMG, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2074 `F_MIN(B,(source.CRI[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#857\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#1071\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#1400\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#1714\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#1929\|2#1500\|7#10000\|8#150`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `450` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-attribute damage bonus*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 200 |
  | 2 | -1 (as stored) | 200 |
  | 3 | -1 (as stored) | 200 |
  | 4 | -1 (as stored) | 200 |
  | 5 | -1 (as stored) | 200 |

  <details><summary>raw data</summary>

  element `452` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Inkchalk Haunt - Exclusive skill final hit damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16% of current ATK[0] of self |
  | 2 | none | 19.2% of current ATK[0] of self |
  | 3 | none | 24% of current ATK[0] of self |
  | 4 | none | 28.8% of current ATK[0] of self |
  | 5 | none | 32% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500558001` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1600\|2#0\|7#10000`

  Lv2: valueParam `1#1920\|2#0\|7#10000`

  Lv3: valueParam `1#2400\|2#0\|7#10000`

  Lv4: valueParam `1#2880\|2#0\|7#10000`

  Lv5: valueParam `1#3200\|2#0\|7#10000`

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

## Skills

### Shadow Blast — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509005_9.png" width="48" alt="">

id `509005` · JP 暗影爆破 · internal 暗影爆破 · element Dark

Fires 1 large shadow ball at enemies, dealing Dark DMG. Then creates a shadow vortex that draws in nearby enemies and deals Dark DMG.

> Fires 1 large shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit. Also creates a shadow vortex that pulls nearby enemies in, then explodes and deals {1} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 34.1% | 51.1% | 0% |
| 2 | 40.9% | 61.4% | 0% |
| 3 | 51.1% | 76.7% | 0% |
| 4 | 61.4% | 92% | 0% |
| 5 | 68.2% | 102.3% | 0% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Giant Dark Orb attraction*

  | Lv | duration |
  |---|---|
  | 1 | 0.22 s |
  | 2 | 0.22 s |
  | 3 | 0.22 s |
  | 4 | 0.22 s |
  | 5 | 0.22 s |

  <details><summary>raw data</summary>

  element `50900801` (ConfigTDisplacementElementParams) · maxCount -1, combineType Cover, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Giant Dark Orb - pull knockback — 5%-dark attribute-magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 51.1% of current ATK[0] of self |
  | 2 | none | 61.4% of current ATK[0] of self |
  | 3 | none | 76.7% of current ATK[0] of self |
  | 4 | none | 92% of current ATK[0] of self |
  | 5 | none | 102.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50900804` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7670\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9200\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10230\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (extremely strong and extremely long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600021` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Giant Dark Orb explosion - knockback — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 34.1% of current ATK[0] of self |
  | 2 | none | 40.9% of current ATK[0] of self |
  | 3 | none | 51.1% of current ATK[0] of self |
  | 4 | none | 61.4% of current ATK[0] of self |
  | 5 | none | 68.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50900803` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3410\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4090\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6820\|2#0\|3#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600026` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

### Shadow Might — Skill

<img src="../img/skill/tex_icon_petskill_509002_9.png" width="48" alt="">

id `509002` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 8 s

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow Burst Formation - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK[0] of self |
  | 2 | none | 62.9% of current ATK[0] of self |
  | 3 | none | 78.7% of current ATK[0] of self |
  | 4 | none | 94.4% of current ATK[0] of self |
  | 5 | none | 104.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701354` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Power of Inkchalk Haunt — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50055803` · JP 黒白無安の力 · internal 无安之力 · element Dark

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
  *Developer note (machine-translated): [Final] Inkchalk Haunt combo — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500558003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50055802` · element Dark

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Ghostfire — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101317` · JP 幽火 · internal 幽火

Increases all allies' CRIT Rate by 9.5%.

> Increases all allies' CRIT Rate by 9.5%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ghostfire — Whole team crit rate +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 950 |

  <details><summary>raw data</summary>

  element `510131701` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#950\|2#0`

  </details>

[other Kibo with this trait](../traits/Ghostfire.md)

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
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
