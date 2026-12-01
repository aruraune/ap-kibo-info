# Kukulk

<img src="../img/kibo/500306.png" width="256" alt="Kukulk">

JP クックルク · id `500306` · element Wind, Water Attribute · tier 6 · race Unique, Feather · role Attack

Variant name: Variant Kukulk

> Kukulk has grown much taller and heavier, and its gaze is sharper, too. Growing up has given it more to worry about. Even its call has changed to a cool "Coo," as if reflecting its newfound maturity.

[← index](../README.md) · [Kibo Arena version](../arena/Kukulk.md)

## Evolution

| <img src="../img/kibo/500304.png" width="96" alt=""><br>[Kuku](../kibo/Kuku.md) | → Lv40 | <img src="../img/kibo/500305.png" width="96" alt=""><br>[Kukul](../kibo/Kukul.md) | → Lv60 | <img src="../img/kibo/500306.png" width="96" alt=""><br>**Kukulk** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Smithing | 40–60 |

Home talents: Reliable Light Eater I–III, Forging Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 2 points

  <img src="../img/spawn/500306_100.jpg" width="480" alt="Sprout Valley">

- **Tutorial - Metsa SSR** — 1 point
- **Tutorial - Cathbelle SR** — 1 point

## Special Skill

### Whirlwind Flurry — Special Skill

<img src="../img/skill/tex_icon_petskill_500306_02_2.png" width="48" alt="">

id `50030601` · JP 旋風乱舞 · internal 与风共舞 · element Wind

Continuously pulls in enemies, dealing Wind DMG. On hit, gains "Wind Dance". "Wind Dance": Increases ATK.

> Creates a storm that continually draws enemies in, dealing up to {0} of ATK as Wind DMG to enemies in the area. Gains "Wind Dance" on hit. When the storm ends, deals an additional hit of up to {1} of ATK as Wind DMG to enemies in the area. "Wind Dance": Increases ATK by {2} per 1 stack. Lasts 16s, max 15 stacks.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1363.6% | 340.4% | 1.2% |
| 2 | 1635.2% | 408.8% | 1.2% |
| 3 | 2044% | 510.8% | 1.2% |
| 4 | 2452.8% | 613.2% | 1.2% |
| 5 | 2724.4% | 681.2% | 1.2% |

**Cooldown in battle:** 30 s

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
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - burst — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 85.1% of current ATK[0] of self |
  | 2 | none | 102.2% of current ATK[0] of self |
  | 3 | none | 127.7% of current ATK[0] of self |
  | 4 | none | 153.3% of current ATK[0] of self |
  | 5 | none | 170.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500306003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8510\|2#0\|7#10000`

  Lv2: valueParam `1#10220\|2#0\|7#10000`

  Lv3: valueParam `1#12770\|2#0\|7#10000`

  Lv4: valueParam `1#15330\|2#0\|7#10000`

  Lv5: valueParam `1#17030\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku Windplay - freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500306004` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (long duration)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600016` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger*
  - condition 13 with param 500306001
  - then applies element `500306010`

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `500306009` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Hit grants attack boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1.2% |
  | 2 | 16 s | 1.2% |
  | 3 | 16 s | 1.2% |
  | 4 | 16 s | 1.2% |
  | 5 | 16 s | 1.2% |

  <details><summary>raw data</summary>

  element `500306010` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 15, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#120\|2#0\|7#10000`

  Lv2: valueParam `1#120\|2#0\|7#10000`

  Lv3: valueParam `1#120\|2#0\|7#10000`

  Lv4: valueParam `1#120\|2#0\|7#10000`

  Lv5: valueParam `1#120\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - damage over time — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 48.7% of current ATK[0] of self |
  | 2 | none | 58.4% of current ATK[0] of self |
  | 3 | none | 73% of current ATK[0] of self |
  | 4 | none | 87.6% of current ATK[0] of self |
  | 5 | none | 97.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500306001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4870\|2#0\|7#10000`

  Lv2: valueParam `1#5840\|2#0\|7#10000`

  Lv3: valueParam `1#7300\|2#0\|7#10000`

  Lv4: valueParam `1#8760\|2#0\|7#10000`

  Lv5: valueParam `1#9730\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Windplay continuous pull*

  | Lv | duration |
  |---|---|
  | 1 | 0.2 s |
  | 2 | 0.2 s |
  | 3 | 0.2 s |
  | 4 | 0.2 s |
  | 5 | 0.2 s |

  <details><summary>raw data</summary>

  element `500306002` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

  </details>

## Skills

### Whirlwind Array — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504033_2.png" width="48" alt="">

id `504033` · JP 旋風陣列 · internal 旋风阵列 · element Wind

Summons 4 orbiting tornadoes that merge into a large tornado at the end, dealing Wind DMG to enemies.

> Summons 4 tornadoes that circle the enemy. Each tornado deals up to {0} of ATK as Wind DMG every 1s, lasting 1s. They then merge into a large tornado that deals up to {1} of ATK as Wind DMG every 1s, lasting 3.2s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 12.2% | 73.6% | 0% |
| 2 | 14.7% | 88% | 0% |
| 3 | 18.4% | 110.4% | 0% |
| 4 | 22% | 132% | 0% |
| 5 | 24.5% | 147.2% | 0% |

**Cooldown in battle:** 26 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Eye of the Wind God - large tornado damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 9.2% of current ATK[0] of self |
  | 2 | none | 11% of current ATK[0] of self |
  | 3 | none | 13.8% of current ATK[0] of self |
  | 4 | none | 16.5% of current ATK[0] of self |
  | 5 | none | 18.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50403302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#920\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1380\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1650\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1840\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Eye of the Wind God - small tornado damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12.2% of current ATK[0] of self |
  | 2 | none | 14.7% of current ATK[0] of self |
  | 3 | none | 18.4% of current ATK[0] of self |
  | 4 | none | 22% of current ATK[0] of self |
  | 5 | none | 24.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50403301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1220\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1470\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1840\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2200\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2450\|2#0\|3#0\|7#10000`

  </details>

### Water Shot Volley — Skill

<img src="../img/skill/tex_icon_petskill_502015_6.png" width="48" alt="">

id `502011` · JP 連射水弾 · internal 连射水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 4 s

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
  *Developer note (machine-translated): [Final] Water Bomb L1 - water bomb damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Blazing Tail Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50030604` · JP 烈尾撃 · internal 烈尾击 · element Wind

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

  element `500306000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Whirlwind Pull — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50030605_2.png" width="48" alt="">

id `50030607` · JP 旋風牽引 · internal 坐骑技能 · element Wind

Dismounts on activation. Gathers a whirlwind that pulls in nearby enemies for 2.2s and deals up to {0} of ATK as Wind DMG.

> Dismounts on activation. Gathers a whirlwind that pulls in nearby enemies for 2.2s and deals up to {0} of ATK as Wind DMG.

| Lv | {0} |
|---|---|
| 1 | 976.8% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - burst — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 45% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500306003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (long duration)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600016` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] mount skill damage over time — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 88.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500306011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8880\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mount skill: continuous attraction*

  | Lv | duration |
  |---|---|
  | 1 | 0.2 s |

  <details><summary>raw data</summary>

  element `500306012` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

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

### Water - Puzzle Skill — slot 507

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

### 关卡-沟通-水 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700102`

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

id `50030603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge Sigil — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101502` · JP チャージの紋様 · internal 聚能花纹

Gaining a Mark restores 1 Energy to this Kibo.

> Gaining a Mark restores 1 Energy to this Kibo.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Soul Burn — When obtaining a mark, own energy increases by 5*
  - condition 8 with param 41
  - then applies element `510150202`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510150201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 5 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 100% |

  <details><summary>raw data</summary>

  element `510150202` (ConfigTSpElementParams) · maxCount -1, combineType Cover, combineNumber -1, exitBattleClear True, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#1\|2#0`

  </details>

[other Kibo with this trait](../traits/Charge_Sigil.md)

### Steel Tail — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101206` · JP 鋼の尾 · internal 钢尾

Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

> Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Blade Tail — On crit, apply Bleed to the target, dealing 20% of ATK as non-elemental true damage, lasting 15s, stacking up to 3 times;*
  - then applies element `14003`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510120601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dot Damage Universal Bleed*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |

  <details><summary>raw data</summary>

  element `14003` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 3, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

[other Kibo with this trait](../traits/Steel_Tail.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Majesty](../factors/Majesty.md) (`536029`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
