# Krisha

<img src="../img/kibo/500537.png" width="256" alt="Krisha">

JP セレーシャ · id `500537` · element Wood Attribute, Light · tier 8 · race Fantasy, Spirit · role Healing

> A mysterious Kibo that symbolizes "gold" and "abundance." Some say it embodies the will of the elements and nature itself. Krisha governs the Star Vessel energy of "maturation" and "transmutation," turning intangible wishes into full ears of wheat or gleaming gold. It's said to appear only in the "Golden Land of Plenty" and never set foot outside it. The truth is the other way around: wherever Krisha goes becomes a Golden Land of Plenty.

[← index](../README.md) · [Kibo Arena version](../arena/Krisha.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 40–60 |
| [Farming](../farm/README.md#farming) | 40–60 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 12 min | 5 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 1 point (only after a step of *Beneath the Dark Tempest*: 1)

  <img src="../img/spawn/500537_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Bountiful Field — Special Skill

<img src="../img/skill/tex_icon_petskill_500537_01_8.png" width="48" alt="">

id `50053701` · JP 豊穣領域 · internal 丰收领域 · element Light

Creates a Bountiful Field that continuously heals all allies and increases their ATK and DEF.

> Creates a field of abundance for 7.5s. Every 0.5s, restores HP to allies in the field equal to {0} of this Kibo's Max HP. Increases their ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}. Also increases their DEF by {4}, plus {5} for every 1000 base Max HP, up to {6}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} | {6} |
|---|---|---|---|---|---|---|---|
| 1 | 0.5% | 1.5% | 0.2% | 7.5% | 3.6% | 0.4% | 18% |
| 2 | 0.6% | 1.5% | 0.2% | 9% | 3.6% | 0.5% | 21.6% |
| 3 | 0.8% | 1.5% | 0.3% | 11.3% | 3.6% | 0.7% | 27% |
| 4 | 1% | 1.5% | 0.3% | 13.5% | 3.6% | 0.8% | 32.4% |
| 5 | 1.1% | 1.5% | 0.4% | 15% | 3.6% | 0.9% | 36% |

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

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Goddess of Harvest] - Golden Domain*

  | Lv | duration |
  |---|---|
  | 1 | 7.6 s |
  | 2 | 7.6 s |
  | 3 | 7.6 s |
  | 4 | 7.6 s |
  | 5 | 7.6 s |

  <details><summary>raw data</summary>

  element `500537001` (ConfigTAreaElementParams) · combineType Cover, elementType Area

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

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - Domain BUFF - Kibo effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500537007` (ConfigTBuffElementParams) · combineType Block, combineNumber -1, elementType BuffElement

  </details>

- **Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - domain healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.5% of base Max HP[4] of source |
  | 2 | none | 0.6% of base Max HP[4] of source |
  | 3 | none | 0.8% of base Max HP[4] of source |
  | 4 | none | 1% of base Max HP[4] of source |
  | 5 | none | 1.1% of base Max HP[4] of source |

  <details><summary>raw data</summary>

  element `500537002` (ConfigTDamageElementParams) · combineType Block, elementType DamageElement

  damage: formula 2053 `(source.MAXHP[4]*A)/10000+H`

  Lv1: valueParam `1#50\|2#0\|7#10000\|8#0`

  Lv2: valueParam `1#60\|2#0\|7#10000\|8#0`

  Lv3: valueParam `1#80\|2#0\|7#10000\|8#0`

  Lv4: valueParam `1#100\|2#0\|7#10000\|8#0`

  Lv5: valueParam `1#110\|2#0\|7#10000\|8#0`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - domain - attack increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(7.5, 1.5 + 0.000171 × base Max HP[4] of source)% |
  | 2 | -1 (as stored) | min(9, 1.5 + 0.000214 × base Max HP[4] of source)% |
  | 3 | -1 (as stored) | min(11.3, 1.5 + 0.00028 × base Max HP[4] of source)% |
  | 4 | -1 (as stored) | min(13.5, 1.5 + 0.000343 × base Max HP[4] of source)% |
  | 5 | -1 (as stored) | min(15, 1.5 + 0.000386 × base Max HP[4] of source)% |

  <details><summary>raw data</summary>

  element `500537004` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#171\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#214\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#280\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#343\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#386\|2#1500\|7#10000\|8#150`

  </details>

- **DEF +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - domain - defense increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(18, 3.6 + 0.000411 × base Max HP[4] of source)% |
  | 2 | -1 (as stored) | min(21.6, 3.6 + 0.000514 × base Max HP[4] of source)% |
  | 3 | -1 (as stored) | min(27, 3.6 + 0.000669 × base Max HP[4] of source)% |
  | 4 | -1 (as stored) | min(32.4, 3.6 + 0.000823 × base Max HP[4] of source)% |
  | 5 | -1 (as stored) | min(36, 3.6 + 0.000926 × base Max HP[4] of source)% |

  <details><summary>raw data</summary>

  element `500537009` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#411\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#514\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#669\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#823\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#926\|2#3600\|7#10000\|8#360`

  </details>

## Skills

### Radiant Salvo — Skill

<img src="../img/skill/tex_icon_petskill_508003_8.png" width="48" alt="">

id `508003` · JP 輝光乱射 · internal 辉光四射 · element Light

Fires a series of homing light orbs at the target, dealing Light DMG.

> Fires 7 homing radiant orbs at the target in succession, dealing {0} of ATK as Light DMG per 1 orb that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 25% | 0% | 0% |
| 2 | 30% | 0% | 0% |
| 3 | 37.5% | 0% | 0% |
| 4 | 44.9% | 0% | 0% |
| 5 | 49.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Radiant Orb - Damage — 35% - Light attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of current ATK[0] of self |
  | 2 | none | 30% of current ATK[0] of self |
  | 3 | none | 37.5% of current ATK[0] of self |
  | 4 | none | 44.9% of current ATK[0] of self |
  | 5 | none | 49.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701350` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2500\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3750\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4490\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4990\|2#0\|3#0\|7#10000`

  </details>

### Rapid Leaf Blades — Skill

<img src="../img/skill/tex_icon_petskill_505006_4.png" width="48" alt="">

id `505063` · JP 葉刃速射 · internal 飞叶速射 · element Wood Attribute

Fires multiple blades to either side. They fly toward enemies, dealing Wood DMG and increasing the Wood DMG those enemies take.

> Launches several flying blades to either side. They curve toward enemies, dealing {0} of ATK as Wood DMG per 1 blade. Also inflicts "Wood DMG Taken Up (S)", increasing enemies' Wood DMG Taken by {1} for 16s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 7.7% | 4.5% |
| 2 | 9.3% | 4.5% |
| 3 | 11.6% | 4.5% |
| 4 | 13.9% | 4.5% |
| 5 | 15.5% | 4.5% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spirit Wood Starfall - Damage — 7% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.7% of current ATK[0] of self |
  | 2 | none | 9.3% of current ATK[0] of self |
  | 3 | none | 11.6% of current ATK[0] of self |
  | 4 | none | 13.9% of current ATK[0] of self |
  | 5 | none | 15.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50506301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#770\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#930\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1160\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1390\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1550\|2#0\|3#0\|7#10000`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wood element resistance decreased by 1 — Wood element resistance decreased by [4.5%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -450 |
  | 2 | 16 s | -450 |
  | 3 | 16 s | -450 |
  | 4 | 16 s | -450 |
  | 5 | 16 s | -450 |

  <details><summary>raw data</summary>

  element `540058` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WOOD_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## Co-op Attack

### Power of Plenty — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_8.png" width="48" alt="">

id `50053704` · JP 豊穣の力 · internal 丰收之力 · element Light

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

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

  element `500537000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

### 光-解密技能 — slot 507

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light Attribute Decryption — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-光 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700108`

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

id `50053702` · element Light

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

### Golden Eternity — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520184` · JP 黄金の永遠 · internal 黄金永恒

When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

> When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main buff*
  - then applies element `520184002`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main control character BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `520184001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main control character BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `520184002` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - main control character damage taken trigger*
  - chance roll: formula 274 `IF(self.CURRENT_HEALTH<Z,1,0)` → `IF(self.CURRENT_HEALTH<11,1,0)`
  - condition 8 with param 22
  - then applies element `520184005`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*
  - then applies element `520184011`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `520184003` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `520184005` (ConfigTBuffElementParams) · combineType Cover, frequency -1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - continuous heal trigger*
  - then applies element `520184008`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - Healing effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520184007` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - Healing effect*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `520184008` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#3000\|2#0`

  </details>

- **Lock Hp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - HP lock effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520184006` (ConfigTLockHpElementParams) · combineType Cover, elementType LockHpElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - add again after main control character cooldown ends*
  - chance roll: formula 209 `IF(target.CURRENT_HEALTH/target.MAXHP[0]<Z/10000,1,0)` → `IF(target.CURRENT_HEALTH/target.MAXHP[0]<0/10000,1,0)`

  duration: 1

  <details><summary>raw data</summary>

  element `520184004` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `520184011` (ConfigTImmuneElementParams) · combineType Cover, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main control character BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `510162502` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - main control character damage taken trigger*
  - chance roll: formula 211 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<25/10000,1,0)`
  - then applies element `510162505`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*
  - then applies element `510162504`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - add again after main control character cooldown ends*
  - then applies element `510162507`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `510162503` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `510162505` (ConfigTBuffElementParams) · combineType Cover, frequency -1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - add again after main control character cooldown ends*
  - chance roll: formula 209 `IF(target.CURRENT_HEALTH/target.MAXHP[0]<Z/10000,1,0)` → `IF(target.CURRENT_HEALTH/target.MAXHP[0]<0/10000,1,0)`

  duration: 1

  <details><summary>raw data</summary>

  element `510162504` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: 1

  <details><summary>raw data</summary>

  element `510162507` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Lock Hp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - early HP lock effect*

  duration: 1

  <details><summary>raw data</summary>

  element `510162506` (ConfigTLockHpElementParams) · combineType Cover, elementType LockHpElement

  </details>

- **Lock Hp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - early HP lock effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520184009` (ConfigTLockHpElementParams) · combineType Cover, elementType LockHpElement

  </details>

[other Kibo with this trait](../traits/Golden_Eternity.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Earth's Kindness](../factors/Earths_Kindness.md) (`536012`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
