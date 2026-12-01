# Tweech

<img src="../img/kibo/500605.png" width="256" alt="Tweech">

JP ツイーチ · id `500605` · element Wind · tier 4 · race Unique, Feather · role Healing

> Round little birds that often sit together in rows, Tweech are famous chatterboxes. Their quick, short calls never seem to stop, and their faces are wonderfully expressive. They chatter to socialize or to get the attention of other Kibo and intelligent folk. Perhaps only food and sleep can keep them quiet.

[← index](../README.md) · [Kibo Arena version](../arena/Tweech.md)

## Evolution

| <img src="../img/kibo/500605.png" width="96" alt=""><br>**Tweech** | → Lv60 | <img src="../img/kibo/500606.png" width="96" alt=""><br>[Homiro](../kibo/Homiro.md) |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Tending](../farm/README.md#tending) | 35–55 |
| [Farming](../farm/README.md#farming) | 35–55 |

Home talents: [Hunting Pioneer](../home-talents/Hunting_Pioneer.md) I–III, [Hatching Boost](../home-talents/Hatching_Boost.md) I–III, [Hunting Intuition](../home-talents/Hunting_Intuition.md) I–III, [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302020.png" width="48" alt=""> | [Sharp Beak](../materials/Sharp_Beak.md) | 1 | 18 min | 3.33 |
| <img src="../img/material/302013.png" width="48" alt=""> | [Speckled Flight Feather](../materials/Speckled_Flight_Feather.md) | 1 | 18 min | 3.33 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 34 points

  <img src="../img/spawn/500605_101.jpg" width="480" alt="Fleece City">

- **Tutorial - Cathbelle SR** — 1 point
- **Tutorial - Morwyn SSR** — 1 point
- **Tutorial - Mitty SR** — 1 point

## Special Skill

### Healing Dust — Special Skill

<img src="../img/skill/tex_icon_petskill_500606_01_2.png" width="48" alt="">

id `50060502` · JP 癒しの粉塵 · internal 治愈粉尘 · element Wind

Continuously restores HP to nearby allies.

> Circles its partner, healing nearby allies up to 3 times. Restores {0} of this Kibo's Max HP per 1 heal.

| Lv | {0} |
|---|---|
| 1 | 1.8% |
| 2 | 2.2% |
| 3 | 2.7% |
| 4 | 3.3% |
| 5 | 3.6% |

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Healing — target 8%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1.8% of current Max HP[0] of self |
  | 2 | none | 2.2% of current Max HP[0] of self |
  | 3 | none | 2.7% of current Max HP[0] of self |
  | 4 | none | 3.3% of current Max HP[0] of self |
  | 5 | none | 3.6% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500605005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 263 `(self.MAXHP[0]*C)/10000`

  Lv1: valueParam `2#0\|3#180\|7#10000`

  Lv2: valueParam `2#0\|3#220\|7#10000`

  Lv3: valueParam `2#0\|3#270\|7#10000`

  Lv4: valueParam `2#0\|3#330\|7#10000`

  Lv5: valueParam `2#0\|3#360\|7#10000`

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

### Breeze Shot — Skill

<img src="../img/skill/tex_icon_petskill_504012_2.png" width="48" alt="">

id `504012` · JP そよ風弾 · internal 小风弹 · element Wind

Fires a wind shot at the target, dealing Wind DMG.

> Fires 3 Breeze Shots at enemies in succession, dealing {0} of ATK as Wind DMG per 1 shot to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 2.9% | 0% | 0% |
| 2 | 3.5% | 0% | 0% |
| 3 | 4.4% | 0% | 0% |
| 4 | 5.2% | 0% | 0% |
| 5 | 5.8% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Turret - Small Wind Bomb - damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.9% of current ATK[0] of self |
  | 2 | none | 3.5% of current ATK[0] of self |
  | 3 | none | 4.4% of current ATK[0] of self |
  | 4 | none | 5.2% of current ATK[0] of self |
  | 5 | none | 5.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50401201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#290\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#350\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#580\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

### Wind Blade Expansion — Skill

<img src="../img/skill/tex_icon_petskill_504014_2.png" width="48" alt="">

id `504014` · JP 風刃の拡張 · internal 扩散风刃 · element Wind

Sends a growing wind blade toward the target, dealing Wind DMG.

> Fires 1 growing Wind Blade at the target, dealing {0} of ATK as Wind DMG per 1 hit. Can hit up to 12 times.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 29.1% | 0% | 0% |
| 2 | 35% | 0% | 0% |
| 3 | 43.7% | 0% | 0% |
| 4 | 52.4% | 0% | 0% |
| 5 | 58.3% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon-Spread Wind Blade-Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 29.1% of current ATK[0] of self |
  | 2 | none | 35% of current ATK[0] of self |
  | 3 | none | 43.7% of current ATK[0] of self |
  | 4 | none | 52.4% of current ATK[0] of self |
  | 5 | none | 58.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50401401` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2910\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#4370\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5830\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Co-op Attack

### Tweech's Ambush — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50060505` · JP ツイーチの突襲 · internal 啾啾突袭 · element Wind

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): Tweech combo skill*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500605004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50060503`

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
- Innate factor pool: [Persistent I](../factors/Persistent_I.md) (`532092`)
- Innate factor pool: [Persistent II](../factors/Persistent_II.md) (`532093`)
- Innate factor pool: [Persistent III](../factors/Persistent_III.md) (`532094`)
- Innate factor pool: [Indomitable I](../factors/Indomitable_I.md) (`532095`)
- Innate factor pool: [Indomitable II](../factors/Indomitable_II.md) (`532096`)
- Innate factor pool: [Indomitable III](../factors/Indomitable_III.md) (`532097`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
