# Luporime

<img src="../img/kibo/500022.png" width="256" alt="Luporime">

JP フィンヴォルフ · id `500022` · element Ice · tier 4 · race Unique, Beast · role Attack

> A Luporime's most striking feature is the winglike growth of icicles on its back. Unfussy by nature, it is well suited to life in a pack. By helping one another, Luporimes withstand harsh conditions, forming ranks to block the bitter wind and keep warm through winter.

[← index](../README.md) · [Kibo Arena version](../arena/Luporime.md)

## Evolution

| <img src="../img/kibo/500020.png" width="96" alt=""><br>[Snowpup](../kibo/Snowpup.md) | → Lv30 | <img src="../img/kibo/500021.png" width="96" alt=""><br>[Ysgar](../kibo/Ysgar.md) | → Lv60 | <img src="../img/kibo/500022.png" width="96" alt=""><br>**Luporime** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Logging | 40–60 |

Home talents: Logging Pioneer I–III, Reliable Light Eater I–III, Logging Intuition I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Rapids Ward Lv. 2** — 1 point
- **Rapids Ward Lv. 3** — 1 point
- **Rapids Ward Lv. 4** — 1 point
- **Bittercold Wall Lv. 2** — 1 point
- **Bittercold Wall Lv. 3** — 1 point
- **Bittercold Wall Lv. 4** — 1 point
- **Bittercold Wall Lv. 5** — 1 point

## Special Skill

### Frost Blade — Special Skill

<img src="../img/skill/tex_icon_petskill_500021_02_5.png" width="48" alt="">

id `50002201` · JP フロストブレード · internal 霜刃横扫 · element Ice

Attacks enemies in front, dealing Ice DMG.

> Sweeps the area ahead, dealing up to {0} of ATK as Ice DMG to enemies.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1152.3% | 4% |
| 2 | 1382.7% | 4% |
| 3 | 1728.3% | 4% |
| 4 | 2074.2% | 4% |
| 5 | 2304.6% | 4% |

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Luporime-exclusive 1-Frost Blade Sweep damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 384.1% of current ATK[0] of self |
  | 2 | none | 460.9% of current ATK[0] of self |
  | 3 | none | 576.1% of current ATK[0] of self |
  | 4 | none | 691.4% of current ATK[0] of self |
  | 5 | none | 768.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500022061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#38410\|2#0\|7#10000`

  Lv2: valueParam `1#46090\|2#0\|7#10000`

  Lv3: valueParam `1#57610\|2#0\|7#10000`

  Lv4: valueParam `1#69140\|2#0\|7#10000`

  Lv5: valueParam `1#76820\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): A5\|freeze frame\|*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500022068` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Luporime - Exclusive 1 - Snow Wolf Sweep screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500022069` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Luporime - Exclusive 1 - Frostblade Sweep - small freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500022067` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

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
  *Developer note (machine-translated): [Pet] Ice Blade Hound - basic attack - blade throw — 35*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 384.1% of current ATK[0] of self |
  | 2 | none | 460.9% of current ATK[0] of self |
  | 3 | none | 576.1% of current ATK[0] of self |
  | 4 | none | 691.4% of current ATK[0] of self |
  | 5 | none | 768.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `300082006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#38410\|2#0\|7#10000`

  Lv2: valueParam `1#46090\|2#0\|7#10000`

  Lv3: valueParam `1#57610\|2#0\|7#10000`

  Lv4: valueParam `1#69140\|2#0\|7#10000`

  Lv5: valueParam `1#76820\|2#0\|7#10000`

  </details>

## Skills

### Ice Blade Slash — Skill

<img src="../img/skill/tex_icon_petskill_503008_5.png" width="48" alt="">

id `503008` · JP 氷刃斬り · internal 冰刃斩 · element Ice

Slashes ahead, dealing Ice DMG to enemies in range.

> Slashes forward, dealing {0} of ATK as Ice DMG to enemies in the area 3 times.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 13.1% | 0% | 0% |
| 2 | 15.7% | 0% | 0% |
| 3 | 19.7% | 0% | 0% |
| 4 | 23.6% | 0% | 0% |
| 5 | 26.2% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Blade Slash - damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK[0] of self |
  | 2 | none | 15.7% of current ATK[0] of self |
  | 3 | none | 19.7% of current ATK[0] of self |
  | 4 | none | 23.6% of current ATK[0] of self |
  | 5 | none | 26.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701378` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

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

### Ice Pillar Rain — Skill

<img src="../img/skill/tex_icon_PetSkillPool_503093_5.png" width="48" alt="">

id `503093` · JP 氷柱の雨 · internal 冰锥雨 · element Ice

Creates a field of ice centered on enemies and continuously rains down ice pillars. Deals Ice DMG on hit.

> Creates a field of ice around the enemy, then rains down 12 small Ice Pillars inside it, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 113.6% | 0% | 0% |
| 2 | 136.4% | 0% | 0% |
| 3 | 170.4% | 0% | 0% |
| 4 | 204.8% | 0% | 0% |
| 5 | 227.2% | 0% | 0% |

**Cooldown in battle:** 16 s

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
  *Developer note (machine-translated): [Final] Blizzard-bullet damage-direct hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 20.5% of current ATK[0] of self |
  | 3 | none | 25.6% of current ATK[0] of self |
  | 4 | none | 30.7% of current ATK[0] of self |
  | 5 | none | 34.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50309301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Blizzard-bullet damage-detonation*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 11.4% of current ATK[0] of self |
  | 2 | none | 13.6% of current ATK[0] of self |
  | 3 | none | 17% of current ATK[0] of self |
  | 4 | none | 20.5% of current ATK[0] of self |
  | 5 | none | 22.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50309302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1140\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1360\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2050\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2270\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Luporime's Slash — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_5.png" width="48" alt="">

id `50002204` · JP フィンヴォルフの斬撃 · internal 霜刃斩击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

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

  element `500022055` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Luporime's Roar — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50002205_5.png" width="48" alt="">

id `50002209` · JP フィンヴォルフの咆哮 · internal 宠物坐骑技能 · element Ice

Roars upward, dealing up to {0} of ATK as Ice DMG to nearby enemies. Reduces their Movement Speed by 15% for 10s.

> Roars upward, dealing up to {0} of ATK as Ice DMG to nearby enemies. Reduces their Movement Speed by 15% for 10s.

| Lv | {0} |
|---|---|
| 1 | 366.8% |

**Cooldown in battle:** 12 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Skill screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500022074` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Luporime-roar damage-first hit — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 146.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500022072` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14660\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Mount] - Roar - Slow*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -0.15 |

  <details><summary>raw data</summary>

  element `500022075` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Luporime-roar damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 36.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500022073` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3670\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 50002207 — slot 401

id `50002207`

*No in-game name or description: the game has no player text for this skill.*

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-开心-冰 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700306`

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

id `50002203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### First Strike Fang — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101306` · JP 先制の牙 · internal 先制之牙

After entering combat, increases DEF Penetration by 40% for 16s.

> After entering combat, increases DEF Penetration by 40% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Add trigger to monster*
  - then applies element `510130601`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510130605` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Priority Fang — Against targets with HP above 70%, defense penetration increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 4000 |

  <details><summary>raw data</summary>

  element `510130601` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#4000\|2#0`

  </details>

[other Kibo with this trait](../traits/First_Strike_Fang.md)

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
