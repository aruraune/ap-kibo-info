# Thundel

<img src="../img/kibo/500174.png" width="256" alt="Thundel">

JP サンデル · id `500174` · element Lightning · tier 1 · race Fantasy, Elemental · role Attack

> Thundel draw in lightning and bend it to their will. They dislike tranquil, unchanging surroundings and do their best to break the stillness with noise or brilliant flashes.

[← index](../README.md) · [Kibo Arena version](../arena/Thundel.md)

## Evolution

| <img src="../img/kibo/500173.png" width="96" alt=""><br>[Thundy](../kibo/Thundy.md) | → Lv20 | <img src="../img/kibo/500174.png" width="96" alt=""><br>**Thundel** | → Lv40 | <img src="../img/kibo/500175.png" width="96" alt=""><br>[Voltest](../kibo/Voltest.md) |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Element](../farm/README.md#element) | 30–45 |

Home talents: [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Lightning Element Master](../home-talents/Lightning_Element_Master.md) I–III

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

- **Sprout Valley** — 4 points

  <img src="../img/spawn/500174_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Lightning Spirit's Ring — Special Skill

<img src="../img/skill/tex_icon_petskill_500175_01_7.png" width="48" alt="">

id `50017402` · JP 雷霊の鳴環 · internal 灵偶雷环 · element Lightning

Attacks enemies, dealing Lightning DMG to nearby enemies. Consumes 1 Lightning Mark to inflict 10 stacks of "Shock" on enemies. "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's action.

> Expands a ring of lightning that hits nearby enemies up to 4 times, dealing {0} of ATK as Lightning DMG per 1 hit. Consumes 1 Lightning Mark to inflict 10 stacks of "Shock" on the first enemy hit. "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 268.3% | 2.3% |
| 2 | 321.9% | 2.3% |
| 3 | 402.4% | 2.3% |
| 4 | 482.9% | 2.3% |
| 5 | 536.6% | 2.3% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Thundel - exclusive 2 - damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 268.3% of current ATK[0] of self |
  | 2 | none | 321.9% of current ATK[0] of self |
  | 3 | none | 402.4% of current ATK[0] of self |
  | 4 | none | 482.9% of current ATK[0] of self |
  | 5 | none | 536.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500174002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#26830\|2#0\|7#10000`

  Lv2: valueParam `1#32190\|2#0\|7#10000`

  Lv3: valueParam `1#40240\|2#0\|7#10000`

  Lv4: valueParam `1#48290\|2#0\|7#10000`

  Lv5: valueParam `1#53660\|2#0\|7#10000`

  </details>

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Consume 1 Tuning to add Paralysis*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500174007` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis buff*

  | Lv | duration |
  |---|---|
  | 1 | 9.5 s |
  | 2 | 9.5 s |
  | 3 | 9.5 s |
  | 4 | 9.5 s |
  | 5 | 9.5 s |

  <details><summary>raw data</summary>

  element `600075` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 10, exitBattleClear True, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis buff - trigger*
  - then applies element `600071`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Final] Lightning element - universal paralysis buff - interrupt effect*

  | Lv | duration |
  |---|---|
  | 1 | 9.5 s |
  | 2 | 9.5 s |
  | 3 | 9.5 s |
  | 4 | 9.5 s |
  | 5 | 9.5 s |

  <details><summary>raw data</summary>

  element `600070` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, exitBattleClear True, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis - clear stacked layers after trigger*

  | Lv | duration |
  |---|---|
  | 1 | 11 s |
  | 2 | 11 s |
  | 3 | 11 s |
  | 4 | 11 s |
  | 5 | 11 s |

  <details><summary>raw data</summary>

  element `600074` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis - for stacking*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |
  | 2 | 30 s |
  | 3 | 30 s |
  | 4 | 30 s |
  | 5 | 30 s |

  <details><summary>raw data</summary>

  element `600073` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 10, exitBattleClear True, elementType BuffElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis buff - interrupt effect*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8% of current ATK[0] of self |
  | 2 | none | 8% of current ATK[0] of self |
  | 3 | none | 8% of current ATK[0] of self |
  | 4 | none | 8% of current ATK[0] of self |
  | 5 | none | 8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `600071` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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

### Lightning Orb Volley — Skill

<img src="../img/skill/tex_icon_petskill_507001_7.png" width="48" alt="">

id `507081` · JP 雷球連発 · internal 雷球连射 · element Lightning

Fires a series of small Thunder Balls, dealing Lightning DMG to enemies.

> Fires 4 small Thunder Balls in succession. Each 1 deals {0} of ATK as Lightning DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 5.5% |
| 2 | 6.6% |
| 3 | 8.2% |
| 4 | 9.8% |
| 5 | 10.9% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Shot - Damage — 7%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.5% of current ATK[0] of self |
  | 2 | none | 6.6% of current ATK[0] of self |
  | 3 | none | 8.2% of current ATK[0] of self |
  | 4 | none | 9.8% of current ATK[0] of self |
  | 5 | none | 10.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50708101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#550\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#820\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#980\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1090\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Co-op Attack

### Thundel Thunder Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50017404` · JP サンデルの雷撃 · internal 灵偶雷击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Calls down lightning on the enemy's location, dealing {0} of ATK as Lightning DMG and heavy damage to the enemy's Posture Gauge.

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
  *Developer note (machine-translated): Thundel - break damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500174001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700305`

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

id `50017403`

*No in-game name or description: the game has no player text for this skill.*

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
- Innate factor pool: [Fierce I](../factors/Fierce_I.md) (`532050`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
