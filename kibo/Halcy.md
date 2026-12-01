# Halcy

<img src="../img/kibo/500044.png" width="256" alt="Halcy">

JP ハルシィ · id `500044` · element Wind, Light · tier 5 · race Fantasy, Spirit · role Attack

Variant name: Variant Halcy

> Halcy, as Halu has grown, has richer wisdom and understanding of those around her than when she was Halu. She has developed a territorial awareness necessary for survival and even makes minor attacks. There's no significant danger, but she tries to prank anyone who enters her territory by playing pranks.

[← index](../README.md) · [Kibo Arena version](../arena/Halcy.md)

## Evolution

| <img src="../img/kibo/500043.png" width="96" alt=""><br>[Halu](../kibo/Halu.md) | → Lv30 | <img src="../img/kibo/500044.png" width="96" alt=""><br>**Halcy** | → Lv45 | <img src="../img/kibo/500045.png" width="96" alt=""><br>[Lepidelic](../kibo/Lepidelic.md) | → Lv60, Chrysalis Mirror ×1 | <img src="../img/kibo/500185.png" width="96" alt=""><br>[Phantomfly](../kibo/Phantomfly.md) |
|---|---|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 25–40 |
| [Tending](../farm/README.md#tending) | 25–40 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Innate Miller](../home-talents/Innate_Miller.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Hunting Pioneer](../home-talents/Hunting_Pioneer.md) I–III, [Hatching Boost](../home-talents/Hatching_Boost.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Milling Pioneer](../home-talents/Milling_Pioneer.md) I–III, [Hunting Intuition](../home-talents/Hunting_Intuition.md) I–III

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

- **Sprout Valley** — 12 points

  <img src="../img/spawn/500044_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 1 point

  <img src="../img/spawn/500044_101.jpg" width="480" alt="Fleece City">

- **Bittercold Wall Lv. 3** — 1 point
- **Bittercold Wall Lv. 4** — 1 point
- **TBD 1 Lv. 5** — 1 point

## Special Skill

### Halcy's Phosphorus Powder — Special Skill

<img src="../img/skill/tex_icon_petskill_500045_01_2.png" width="48" alt="">

id `50004401` · JP ハルシィの燐粉 · internal 浮蝶磷粉 · element Wind

Increases its Wind partner's EX Power and deals Wind DMG to enemies.

> Increases the Wind partner's EX Power by {0} for 16s. The bonus rises by {1} per 100 of own base EX Power, up to {2}. Also launches a whirlwind at enemies, dealing {3} of ATK as Wind DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 2.1% | 0.6% | 10.5% | 1241% |
| 2 | 2.1% | 0.7% | 12.6% | 1489.2% |
| 3 | 2.1% | 0.9% | 15.8% | 1861.5% |
| 4 | 2.1% | 1.1% | 18.9% | 2233.8% |
| 5 | 2.1% | 1.3% | 21% | 2482% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 1-Gleaming Phosphor Powder: adds overlimit crit rate based on overlimit intensity — 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(10.5, 2.1 + 0.0056 × base MASTERY[4] of source)% |
  | 2 | 16 s | min(12.6, 2.1 + 0.007 × base MASTERY[4] of source)% |
  | 3 | 16 s | min(15.8, 2.1 + 0.009133 × base MASTERY[4] of source)% |
  | 4 | 16 s | min(18.9, 2.1 + 0.0112 × base MASTERY[4] of source)% |
  | 5 | 16 s | min(21, 2.1 + 0.0126 × base MASTERY[4] of source)% |

  <details><summary>raw data</summary>

  element `500044001` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2071 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#5600\|2#1050\|7#10000\|8#210`

  Lv2: valueParam `1#7000\|2#1260\|7#10000\|8#210`

  Lv3: valueParam `1#9133\|2#1580\|7#10000\|8#210`

  Lv4: valueParam `1#11200\|2#1890\|7#10000\|8#210`

  Lv5: valueParam `1#12600\|2#2100\|7#10000\|8#210`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Floating Butterfly-Exclusive 1-Butterfly Scale Powder-Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1241% of current ATK[0] of self |
  | 2 | none | 1489.2% of current ATK[0] of self |
  | 3 | none | 1861.5% of current ATK[0] of self |
  | 4 | none | 2233.8% of current ATK[0] of self |
  | 5 | none | 2482% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500044009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#124100\|2#0\|7#10000`

  Lv2: valueParam `1#148920\|2#0\|7#10000`

  Lv3: valueParam `1#186150\|2#0\|7#10000`

  Lv4: valueParam `1#223380\|2#0\|7#10000`

  Lv5: valueParam `1#248200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Floating Butterfly-Healing-Special Effect Version — 5% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.7% of current Max HP[0] of self |
  | 2 | none | 5.5% of current Max HP[0] of self |
  | 3 | none | 6.3% of current Max HP[0] of self |
  | 4 | none | 7.1% of current Max HP[0] of self |
  | 5 | none | 7.8% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500044008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#470\|2#0\|7#10000`

  Lv2: valueParam `1#550\|2#0\|7#10000`

  Lv3: valueParam `1#630\|2#0\|7#10000`

  Lv4: valueParam `1#710\|2#0\|7#10000`

  Lv5: valueParam `1#780\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Skills

### Wind Scattershot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504066_2.png" width="48" alt="">

id `504066` · JP 風弾の散弾 · internal 风弹散射 · element Wind

Fires 3 Wind Shots, dealing Wind DMG to enemies.

> Fires 3 Wind Shots forward, dealing {0} of ATK as Wind DMG per 1 shot to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.5% | 0% | 0% |
| 2 | 6.6% | 0% | 0% |
| 3 | 8.2% | 0% | 0% |
| 4 | 9.8% | 0% | 0% |
| 5 | 10.9% | 0% | 0% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Shotgun - Damage — 70% - Wind attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.5% of current ATK[0] of self |
  | 2 | none | 6.6% of current ATK[0] of self |
  | 3 | none | 8.2% of current ATK[0] of self |
  | 4 | none | 9.8% of current ATK[0] of self |
  | 5 | none | 10.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406601` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#550\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#820\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#980\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1090\|2#0\|3#0\|7#10000`

  </details>

### Double Spiral Wind Shot — Skill

<img src="../img/skill/tex_icon_petskill_504012_2.png" width="48" alt="">

id `504062` · JP ダブル螺旋風弾 · internal 双旋风弹 · element Wind

Fires 2 spiraling wind shots, dealing Wind DMG to enemies. After every 4 uses, the 5th use fires 1 whirlwind shot to deal Wind DMG.

> Fires 2 Spiral Wind Shots at enemies, dealing up to {0} of ATK as Wind DMG over 3.5s. After every 4 uses of this skill, the 5th use fires 1 Whirlwind Shot that deals up to {1} of ATK as Wind DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 41.6% | 94.4% | 0% |
| 2 | 50.4% | 113.2% | 0% |
| 3 | 63.2% | 141.6% | 0% |
| 4 | 75.2% | 170% | 0% |
| 5 | 84% | 188.8% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Whirlwind Bomb - Trigger*
  - condition 5 with param 504062
  - then applies element `50406201`: **Switch Skill Index** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Whirlwind Bullet - switch sub-skill*
  - then applies element `50406206`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Clear trigger*

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `50406202` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Whirlwind Bullet - switch sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `50406201` (ConfigTSwitchSkillIndexElementParams) · combineType Coexist, combineNumber 1, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Clear trigger*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50406206` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Whirlwind Bullet - Damage — 35% - Wind attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.2% of current ATK[0] of self |
  | 2 | none | 6.3% of current ATK[0] of self |
  | 3 | none | 7.9% of current ATK[0] of self |
  | 4 | none | 9.4% of current ATK[0] of self |
  | 5 | none | 10.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406204` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#630\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#940\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1050\|2#0\|3#0\|7#10000`

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Clear skill switch*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50406203` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Whirlwind Bullet - Explosion Damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 23.6% of current ATK[0] of self |
  | 2 | none | 28.3% of current ATK[0] of self |
  | 3 | none | 35.4% of current ATK[0] of self |
  | 4 | none | 42.5% of current ATK[0] of self |
  | 5 | none | 47.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406205` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2830\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3540\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4250\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4720\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600012` Fx, `600025` FreezeFrame

</details>

## Co-op Attack

### Halcy's Dance — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50004404` · JP ハルシィの舞 · internal 浮蝶舞 · element Wind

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

  element `500044002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`500044003` Fx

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

id `50004403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Energizing Dust — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101601` · JP 活性燐粉 · internal 活性磷粉

After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

> After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Active Phosphor Powder — After casting a skill, Kibo and partner character ATK increases by 2%, stacking up to 6 times, lasting 30s.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510160102`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*
  - then applies element `510160102`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*

  duration: 1

  <details><summary>raw data</summary>

  element `510160101` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*

  duration: 1 · amount: 30 s

  <details><summary>raw data</summary>

  element `510160102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#170\|2#0`

  </details>

[other Kibo with this trait](../traits/Energizing_Dust.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unstoppable Momentum](../factors/Unstoppable_Momentum.md) (`536026`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
