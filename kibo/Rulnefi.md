# Rulnefi

<img src="../img/kibo/500166.png" width="256" alt="Rulnefi">

JP ルルネフィ · id `500166` · element Lightning · tier 2 · race Fantasy, Spirit · role Support

> Rulnefi has a high-spirited personality and a strong sense of justice. The harp grows into a bag-like shape, filled with Star Vessel energy from lightning attributes. When he sees the weak being bullied, he summons thunder to uphold justice, no matter who the opponent is, and imposes punishment.

[← index](../README.md) · [Kibo Arena version](../arena/Rulnefi.md)

## Evolution

| <img src="../img/kibo/500164.png" width="96" alt=""><br>[Reemo](../kibo/Reemo.md) | → Lv20 | <img src="../img/kibo/500165.png" width="96" alt=""><br>[Rulief](../kibo/Rulief.md) | → Lv40 | <img src="../img/kibo/500166.png" width="96" alt=""><br>**Rulnefi** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 25–40 |
| [Element](../farm/README.md#element) | 25–40 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Innate Miller](../home-talents/Innate_Miller.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Lightning Element Master](../home-talents/Lightning_Element_Master.md) I–III, [Milling Pioneer](../home-talents/Milling_Pioneer.md) I–III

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

- **Sprout Valley** — 6 points

  <img src="../img/spawn/500166_100.jpg" width="480" alt="Sprout Valley">

- **Azure Thunder Boon Lv. 1** — 1 point
- **Azure Thunder Boon Lv. 2** — 1 point
- **Skyward Ward Lv. 2** — 1 point
- **Skyward Ward Lv. 3** — 1 point

## Special Skill

### Rulnefi's Movement — Special Skill

<img src="../img/skill/tex_icon_petskill_500166_01_7.png" width="48" alt="">

id `50016602` · JP ルルネフィの楽章 · internal 雷音乐章 · element Lightning

Plays a melody of lightning, increasing Lightning DMG dealt by other allies. Also grants all allies 1 Lightning Mark.

> Plays a melody of thunder, increasing Lightning DMG dealt by other allies by {0} for 16s. The increase rises by {1} per 100 of this Kibo's base EX Power, up to {2}. Also grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1.5% | 0.4% | 7.5% |
| 2 | 1.5% | 0.5% | 9% |
| 3 | 1.5% | 0.7% | 11.3% |
| 4 | 1.5% | 0.8% | 13.5% |
| 5 | 1.5% | 0.9% | 15% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to own attack buff*

  | Lv | duration |
  |---|---|
  | 1 | 10.1 s |
  | 2 | 10.1 s |
  | 3 | 10.1 s |
  | 4 | 10.1 s |
  | 5 | 10.1 s |

  <details><summary>raw data</summary>

  element `500166005` (ConfigTImmuneElementParams) · combineType Cover, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack buff persistent effect loop playback*
  - then applies element `500166007`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Attack buff persistent display buff*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `500166006` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack buff persistent display buff*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `500166007` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **ELEC_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increase lightning-type damage bonus — Exclusive 1*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 150 + 40% of base MASTERY[4] of source |
  | 2 | 16 s | 150 + 50% of base MASTERY[4] of source |
  | 3 | 16 s | 150 + 65.33% of base MASTERY[4] of source |
  | 4 | 16 s | 150 + 80% of base MASTERY[4] of source |
  | 5 | 16 s | 150 + 90% of base MASTERY[4] of source |

  <details><summary>raw data</summary>

  element `500166010` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2051 `(source.MASTERY[4]*A)/10000+H`

  Lv1: valueParam `1#4000\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#5000\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#6533\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#8000\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#9000\|2#1500\|7#10000\|8#150`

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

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

- **CRI_DMG +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Increase crit damage — Exclusive 1*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 6.6% |
  | 2 | 10 s | 7.7% |
  | 3 | 10 s | 8.8% |
  | 4 | 10 s | 9.9% |
  | 5 | 10 s | 11% |

  <details><summary>raw data</summary>

  element `500166002` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 1, attributeID CRI_DMG, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#660\|2#0\|7#10000`

  Lv2: valueParam `1#770\|2#0\|7#10000`

  Lv3: valueParam `1#880\|2#0\|7#10000`

  Lv4: valueParam `1#990\|2#0\|7#10000`

  Lv5: valueParam `1#1100\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Increase Crit Rate — Exclusive 1*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 330 |
  | 2 | 10 s | 380 |
  | 3 | 10 s | 440 |
  | 4 | 10 s | 490 |
  | 5 | 10 s | 550 |

  <details><summary>raw data</summary>

  element `500166003` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#330\|2#0\|7#10000`

  Lv2: valueParam `1#380\|2#0\|7#10000`

  Lv3: valueParam `1#440\|2#0\|7#10000`

  Lv4: valueParam `1#490\|2#0\|7#10000`

  Lv5: valueParam `1#550\|2#0\|7#10000`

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

### Laser Beam — Skill

<img src="../img/skill/tex_icon_petskill_507022_7.png" width="48" alt="">

id `507013` · JP レーザー光線 · element Lightning

Fires a laser at the target, dealing Lightning DMG.

> Fires a laser at the target, dealing up to {0} of ATK as Lightning DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87.3% | 0% | 0% |
| 2 | 105.3% | 0% | 0% |
| 3 | 131.4% | 0% | 0% |
| 4 | 157.5% | 0% | 0% |
| 5 | 174.6% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Laser - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 9.7% of current ATK[0] of self |
  | 2 | none | 11.7% of current ATK[0] of self |
  | 3 | none | 14.6% of current ATK[0] of self |
  | 4 | none | 17.5% of current ATK[0] of self |
  | 5 | none | 19.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#970\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1170\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1460\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1940\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Rulnefi's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50016604` · JP ルルネフィの突撃 · internal 电音突击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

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

  element `500166004` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

### 电音花-宠物大招瞬移 — helper (blink)

id `50016601` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Lief — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101318` · JP リィフ · internal 花灵

Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

> Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Crit technique decreased by 20%; own and partner's tuning intensity increased by 30%.*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510131801` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1000\|2#0`

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Own and partner's tuning intensity increased by 30%.*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510131802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1300\|2#0`

  </details>

[other Kibo with this trait](../traits/Lief.md)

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
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
