# Foundy

<img src="../img/kibo/500209.png" width="256" alt="Foundy">

JP ファウンディ · id `500209` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

> Foundy have beautiful blue-green coats and move through the forest with light, graceful steps. Most are said to understand the language of Elves and will stand shoulder to shoulder with them against an enemy if need be.

[← index](../README.md) · [Kibo Arena version](../arena/Foundy.md)

## Evolution

| <img src="../img/kibo/500207.png" width="96" alt=""><br>[Kinoka](../kibo/Kinoka.md) | → Lv40 | <img src="../img/kibo/500208.png" width="96" alt=""><br>[Browdy](../kibo/Browdy.md) | → Lv60 | <img src="../img/kibo/500209.png" width="96" alt=""><br>**Foundy** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Logging](../farm/README.md#logging) | 30–45 |

Home talents: [Logging Pioneer](../home-talents/Logging_Pioneer.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater.md) I–III, [Logging Intuition](../home-talents/Logging_Intuition.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |
| <img src="../img/material/308010.png" width="48" alt=""> | [Rich Milk](../materials/Rich_Milk.md) | 3 | 30 min | 6 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 9 points

  <img src="../img/spawn/500209_101.jpg" width="480" alt="Fleece City">

- **Evergreen Ward Lv. 3** — 1 point
- **Evergreen Ward Lv. 4** — 1 point
- **Evergreen Ward Lv. 5** — 1 point
- **Blazing Ward Lv. 4** — 1 point
- **TBD 2 Lv. 4** — 1 point
- **TBD 2 Lv. 5** — 1 point

## Special Skill

### Forest Guardian's Bind — Special Skill

<img src="../img/skill/tex_icon_petskill_500209_01_4.png" width="48" alt="">

id `50020901` · JP 森の守護者の拘束 · internal 森境束缚 · element Wood Attribute

Attacks enemies for Wood DMG and inflicts "Bind". Also increases Wood allies' ATK and grants all allies 1 Wood Mark. "Bind": The target cannot move.

> Summons a thicket. Its thorny vines hit enemies 2 times, each dealing {0} of ATK as Wood DMG, and inflict "Bind" for 5s. Increases Wood allies' ATK by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}, for 8s. Grants all allies 1 Wood Mark. "Bind": The target cannot move.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 17.8% | 0.9% | 0.1% | 4.5% |
| 2 | 21.4% | 0.9% | 0.2% | 5.4% |
| 3 | 26.7% | 0.9% | 0.2% | 6.8% |
| 4 | 32.1% | 0.9% | 0.3% | 8.1% |
| 5 | 35.6% | 0.9% | 0.3% | 9% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Forest Deer Forest Bind Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.8% of current ATK[0] of self |
  | 2 | none | 21.4% of current ATK[0] of self |
  | 3 | none | 26.7% of current ATK[0] of self |
  | 4 | none | 32.1% of current ATK[0] of self |
  | 5 | none | 35.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500209001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1780\|2#0\|7#10000`

  Lv2: valueParam `1#2140\|2#0\|7#10000`

  Lv3: valueParam `1#2670\|2#0\|7#10000`

  Lv4: valueParam `1#3210\|2#0\|7#10000`

  Lv5: valueParam `1#3560\|2#0\|7#10000`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood-attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `550` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **MASTERY_INC flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood ball sustained overlimit crit increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `554` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Forest Deer-All-team Wood element damage increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | min(4.5, 0.9 + 0.001385 × base ATK[4] of source)% |
  | 2 | 8 s | min(5.4, 0.9 + 0.001731 × base ATK[4] of source)% |
  | 3 | 8 s | min(6.8, 0.9 + 0.002269 × base ATK[4] of source)% |
  | 4 | 8 s | min(8.1, 0.9 + 0.002769 × base ATK[4] of source)% |
  | 5 | 8 s | min(9, 0.9 + 0.003115 × base ATK[4] of source)% |

  <details><summary>raw data</summary>

  element `500209010` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 999, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2075 `F_MIN(B,(source.ATK[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#1385\|2#450\|7#10000\|8#90`

  Lv2: valueParam `1#1731\|2#540\|7#10000\|8#90`

  Lv3: valueParam `1#2269\|2#680\|7#10000\|8#90`

  Lv4: valueParam `1#2769\|2#810\|7#10000\|8#90`

  Lv5: valueParam `1#3115\|2#900\|7#10000\|8#90`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Forest Deer Forest Binding Control Effect*

  | Lv | duration |
  |---|---|
  | 1 | 5 s |
  | 2 | 5 s |
  | 3 | 5 s |
  | 4 | 5 s |
  | 5 | 5 s |

  <details><summary>raw data</summary>

  element `500209002` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 11 `A` (ms)

  </details>

## Skills

### Ring of Thorns — Skill

<img src="../img/skill/tex_icon_PetSkillPool_505083_4.png" width="48" alt="">

id `505083` · JP 茨の包囲 · internal 荆棘围猎 · element Wood Attribute

Fires 3 homing thorns that explode on hit and raise spikes from the ground, dealing Wood DMG and inflicting "Laceration". "Laceration": Deals continuous Non-elemental DMG to the target.

> Fires 3 homing thorns that track the target from different directions. They explode on hit and thrust up Rock Pillars, dealing {0} of ATK as Wood DMG to enemies and inflicting "Laceration" for 30s. "Laceration": Per 1 stack, the target takes {1} of the inflicter's ATK as Non-elemental DMG every second.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 28.4% | 2% | 0% |
| 2 | 34.1% | 2% | 0% |
| 3 | 42.6% | 2% | 0% |
| 4 | 51.1% | 2% | 0% |
| 5 | 56.8% | 2% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Multi-root Pierce-Damage — 35% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 28.4% of current ATK[0] of self |
  | 2 | none | 34.1% of current ATK[0] of self |
  | 3 | none | 42.6% of current ATK[0] of self |
  | 4 | none | 51.1% of current ATK[0] of self |
  | 5 | none | 56.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50508301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2840\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3410\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#4260\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5680\|2#0\|3#0\|7#10000`

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dot Damage Universal Bleed*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 2 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 3 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 4 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 5 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |

  <details><summary>raw data</summary>

  element `14003` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 3, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600014` Fx, `500764021` Fx

</details>

### Energy Shot — Skill

<img src="../img/skill/tex_icon_petskill_505001_4.png" width="48" alt="">

id `505131` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 3 Energy Shots that slowly home in on enemies and deal Wood DMG.

> Fires 3 Energy Shots that slowly home in on enemies, dealing {0} of ATK as Wood DMG per 1 shot.

| Lv | {0} |
|---|---|
| 1 | 21.9% |
| 2 | 26.2% |
| 3 | 32.8% |
| 4 | 39.3% |
| 5 | 43.7% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Energy Orb Rework - damage — 12.5% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50513101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Co-op Attack

### Foundy's Gore — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50020904` · JP ファウンディの角突き · internal 森境顶角 · element Wood Attribute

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
  *Developer note (machine-translated): [Final] Kibo Forestdeer combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500209000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Forest Earthshaker — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50020905_4.png" width="48" alt="">

id `50020905` · JP 森の地鳴らし · internal 宠物合击技能 · element Wood Attribute

Stomps the ground, dealing up to {0} of ATK as Wood DMG to nearby enemies and 1200 DMG to trees.

> Stomps the ground, dealing up to {0} of ATK as Wood DMG to nearby enemies and 1200 DMG to trees.

| Lv | {0} |
|---|---|
| 1 | 183.2% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Controller Vibration - Pet - Ultimate Cast - Light — L1, 0.15s*

  duration: 1

  <details><summary>raw data</summary>

  element `512004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Forest Deer mount skill damage*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500209007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#18320\|2#0\|7#10000`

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

id `50020903`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Forest Blessing — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101307` · JP 森の祝福 · internal 森林祝福

Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

> Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Forest Blessing — When gaining a Wood attribute mark, all Wood attribute units on the team gain 3% Overlimit Crit for 20s.*
  - condition 13 with param 550
  - then applies element `510130702`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*
  - then applies element `510130702`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*

  duration: 1

  <details><summary>raw data</summary>

  element `510130701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*

  duration: 1 · amount: 20 s

  <details><summary>raw data</summary>

  element `510130702` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

[other Kibo with this trait](../traits/Forest_Blessing.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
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
