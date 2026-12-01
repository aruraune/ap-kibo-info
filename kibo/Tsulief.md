# Tsulief

<img src="../img/kibo/500047.png" width="256" alt="Tsulief">

JP ツリィフ · id `500047` · element Wood Attribute · tier 2 · race Fantasy, Spirit · role Healing

Variant name: Variant Tsulief

> Graceful and gifted, Tsulief wear pale yellow flowers on their heads and always carry harps made from vines. They're cheerful and friendly, and enjoy playing beautiful music to interact with nearby creatures. On a fine day, there's nothing they like more than strolling through the forest and playing a soothing tune.

[← index](../README.md) · [Kibo Arena version](../arena/Tsulief.md)

## Evolution

| <img src="../img/kibo/500046.png" width="96" alt=""><br>[Tsumo](../kibo/Tsumo.md) | → Lv30 | <img src="../img/kibo/500047.png" width="96" alt=""><br>**Tsulief** | → Lv60 | <img src="../img/kibo/500048.png" width="96" alt=""><br>[Tsurnefi](../kibo/Tsurnefi.md) |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 15–30 |
| [Farming](../farm/README.md#farming) | 15–30 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Innate Miller](../home-talents/Innate_Miller.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Milling Pioneer](../home-talents/Milling_Pioneer.md) I–III, [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 12 min | 5 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 12 min | 5 |
| <img src="../img/material/360005.png" width="48" alt=""> | [Honey](../materials/Honey.md) | 3 | 30 min | 6 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 23 points (only after a step of *The Promised Wishing Star*: 1)

  <img src="../img/spawn/500047_100.jpg" width="480" alt="Sprout Valley">

- **Sprout Valley - Medium** — 7 points
- **Sprout Valley - Low** — 4 points
- **Uncharted Woodland** — 2 points (only after a step of *Trail of the First Star*: 2)

  <img src="../img/spawn/500047_102.jpg" width="480" alt="Uncharted Woodland">

- **Evergreen Ward Lv. 2** — 1 point
- **Blazing Ward Lv. 1** — 1 point
- **Blazing Ward Lv. 2** — 1 point
- **Blazing Ward Lv. 3** — 1 point
- **TBD 2 Lv. 2** — 1 point
- **TBD 2 Lv. 3** — 1 point

## Special Skill

### Tsulief's Bloom — Special Skill

<img src="../img/skill/tex_icon_petskill_500048_02_4.png" width="48" alt="">

id `50004705` · JP ツリィフの開花 · internal 灵朵绽放 · element Wood Attribute

Creates a field of Wood energy that continuously restores HP to allies in range.

> Creates a field of Wood energy for 10s. Every 2s, restores HP to allies in the area equal to {0} of this Kibo's Max HP.

| Lv | {0} |
|---|---|
| 1 | 1.1% |
| 2 | 1.3% |
| 3 | 1.6% |
| 4 | 2% |
| 5 | 2.2% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): Tsulief - Tranquility - recovery — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1.1% of current Max HP[0] of self |
  | 2 | none | 1.3% of current Max HP[0] of self |
  | 3 | none | 1.6% of current Max HP[0] of self |
  | 4 | none | 2% of current Max HP[0] of self |
  | 5 | none | 2.2% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500047006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#110\|2#0\|7#10000`

  Lv2: valueParam `1#130\|2#0\|7#10000`

  Lv3: valueParam `1#160\|2#0\|7#10000`

  Lv4: valueParam `1#200\|2#0\|7#10000`

  Lv5: valueParam `1#220\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`500047010` Fx

</details>

## Skills

### Blossom Shot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_505121_4.png" width="48" alt="">

id `505121` · JP 開花の魔弾 · internal 绽放飞弹 · element Wood Attribute

Summons 1 Flower Cannon nearby. It fires missiles at enemies in several volleys, dealing Wood DMG.

> Summons 1 Flower Cannon nearby that fires missiles in several volleys, dealing {0} of ATK as Wood DMG per 1 volley.

| Lv | {0} |
|---|---|
| 1 | 5.5% |
| 2 | 6.6% |
| 3 | 8.2% |
| 4 | 9.8% |
| 5 | 10.9% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 500047009*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.5% of current ATK[0] of self |
  | 2 | none | 6.6% of current ATK[0] of self |
  | 3 | none | 8.2% of current ATK[0] of self |
  | 4 | none | 9.8% of current ATK[0] of self |
  | 5 | none | 10.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50512101` (ConfigTDamageElementParams) · maxCount 9999, combineType Coexist, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#550\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#820\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#980\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1090\|2#0\|3#0\|7#10000`

  </details>

### Floating Missile Barrage — Skill

<img src="../img/skill/tex_icon_petskill_505009_4.png" width="48" alt="">

id `505112` · JP 浮遊連弾 · internal 浮游连弹 · element Wood Attribute

Fires multiple energy missiles in succession, dealing Wood DMG to enemies. On the 5th attack, fires 1 additional giant energy missile.

> Fires several energy missiles in succession, dealing {0} of ATK as Wood DMG per 1 missile. On the 5th attack, fires 1 additional giant energy missile, dealing {1} of ATK as Wood DMG.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 2% | 21% |
| 2 | 2.4% | 25.2% |
| 3 | 2.9% | 31.5% |
| 4 | 3.5% | 37.8% |
| 5 | 3.9% | 42% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - five-shot mini tracking - damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current ATK[0] of self |
  | 2 | none | 2.4% of current ATK[0] of self |
  | 3 | none | 2.9% of current ATK[0] of self |
  | 4 | none | 3.5% of current ATK[0] of self |
  | 5 | none | 3.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50511201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#200\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#240\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#290\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#350\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#390\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon Large - tracking - damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21% of current ATK[0] of self |
  | 2 | none | 25.2% of current ATK[0] of self |
  | 3 | none | 31.5% of current ATK[0] of self |
  | 4 | none | 37.8% of current ATK[0] of self |
  | 5 | none | 42% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50511202` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2520\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3780\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4200\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Co-op Attack

### Tsulief's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50004703` · JP ツリィフの突撃 · internal 木灵冲击 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): [Final] Blooming Missile - damage — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500047009` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

  duration: 1 · damage: none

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

id `50004704` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Photosynthetic Leaves — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101401` · JP 光合成の葉 · internal 光合叶片

Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

> Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Photosynthesis — Increases ATK and DEF by 0.25% per second, up to 100%, removed when leaving the field.*
  - condition 8 with param 2
  - then applies element `510140101`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Photosynthesis — Increase ATK by 0.25% per second, up to 100%*
  - then applies element `510140103`: **DEF +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Photosynthesis — Increase DEF by 0.25% per second, up to 100%*

  duration: 1

  <details><summary>raw data</summary>

  element `510140102` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Photosynthesis — Increase ATK by 0.25% per second, up to 100%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510140101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 40, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#60\|2#0`

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Photosynthesis — Increase DEF by 0.25% per second, up to 100%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510140103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 40, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#60\|2#0`

  </details>

[other Kibo with this trait](../traits/Photosynthetic_Leaves.md)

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
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
