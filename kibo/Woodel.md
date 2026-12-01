# Woodel

<img src="../img/kibo/500148.png" width="256" alt="Woodel">

JP ウッデル · id `500148` · element Wood Attribute · tier 1 · race Fantasy, Elemental · role Attack

> Woodel are adept at manipulating plants and move with a light step. The pair of clover leaves on their heads bob whenever they move and droop when they're feeling low. They look much softer than ordinary leaves.

[← index](../README.md) · [Kibo Arena version](../arena/Woodel.md)

## Evolution

| <img src="../img/kibo/500147.png" width="96" alt=""><br>[Woody](../kibo/Woody.md) | → Lv20 | <img src="../img/kibo/500148.png" width="96" alt=""><br>**Woodel** | → Lv40 | <img src="../img/kibo/500149.png" width="96" alt=""><br>[Vindest](../kibo/Vindest.md) |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Element](../farm/README.md#element) | 20–35 |
| [Farming](../farm/README.md#farming) | 20–35 |

Home talents: [Wood Element Master](../home-talents/Wood_Element_Master.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302023.png" width="48" alt=""> | [Elemental Sand](../materials/Elemental_Sand.md) | 1 | 12 min | 5 |
| <img src="../img/material/302026.png" width="48" alt=""> | [Elemental Lump](../materials/Elemental_Lump.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 13 points (only after a step of *The Promised Wishing Star*: 1)

  <img src="../img/spawn/500148_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Creeping Vines — Special Skill

<img src="../img/skill/tex_icon_petskill_500149_01_4.png" width="48" alt="">

id `50014801` · JP しのびよる蔓 · internal 突袭枝蔓 · element Wood Attribute

Attacks enemies, dealing Wood DMG. Consumes 1 Wood Mark to inflict "Bind" on enemies. "Bind": The target cannot move.

> Summons branches to attack enemies ahead, dealing {0} of ATK as Wood DMG 3 times. Consumes 1 Wood Mark to inflict "Bind" for 1.5s. "Bind": The target cannot move.

| Lv | {0} |
|---|---|
| 1 | 315.4% |
| 2 | 378.5% |
| 3 | 473.1% |
| 4 | 567.7% |
| 5 | 630.8% |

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Woodel - Damage — 70% - Wood Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 315.4% of current ATK[0] of self |
  | 2 | none | 378.5% of current ATK[0] of self |
  | 3 | none | 473.1% of current ATK[0] of self |
  | 4 | none | 567.7% of current ATK[0] of self |
  | 5 | none | 630.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500148002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#31540\|2#0\|7#10000`

  Lv2: valueParam `1#37850\|2#0\|7#10000`

  Lv3: valueParam `1#47310\|2#0\|7#10000`

  Lv4: valueParam `1#56770\|2#0\|7#10000`

  Lv5: valueParam `1#63080\|2#0\|7#10000`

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

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Resonance Echo consumption*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500148005` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bind Control effect*

  | Lv | duration |
  |---|---|
  | 1 | 1.5 s |
  | 2 | 1.5 s |
  | 3 | 1.5 s |
  | 4 | 1.5 s |
  | 5 | 1.5 s |

  <details><summary>raw data</summary>

  element `500148006` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 11 `A` (ms)

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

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

### Woodel's Wooden Orb — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50014804` · JP ウッデルの木球 · internal 灵偶木球 · element Wood Attribute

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Vinewood Sprite - break damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500148001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

### 木灵偶-宠物大招瞬移 — helper (blink)

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50014803` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 5 s

## Traits (fixed for this Kibo)

### Energy Body — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101302` · JP エネルギー体 · internal 能量体

Increases this Kibo's and partner Energy recovery rate by 12%.

> Increases this Kibo's and partner Energy recovery rate by 12%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SPGETUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Energy recovery boost of self and partner character increased by 12%.*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130201` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1200\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger*
  - then applies element `510130201`: **SPGETUP flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Energy recovery boost of self and partner character increased by 12%.*
  - then applies element `510130201`: **SPGETUP flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Energy recovery boost of self and partner character increased by 12%.*

  duration: 1

  <details><summary>raw data</summary>

  element `510130202` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

[other Kibo with this trait](../traits/Energy_Body.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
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
