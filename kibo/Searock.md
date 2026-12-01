# Searock

<img src="../img/kibo/500098.png" width="256" alt="Searock">

JP シーロック · id `500098` · element Water Attribute · tier 5 · race Fantasy, Elemental · role Support

> It gathers stone and other materials to build itself a new body and intimidate other creatures. It won't strike first, but meet it with hostility and it can lash out with a current powerful enough to smash a rock wall.

[← index](../README.md) · [Kibo Arena version](../arena/Searock.md)

## Evolution

| <img src="../img/kibo/500097.png" width="96" alt=""><br>[Seadro](../kibo/Seadro.md) | → Lv60 | <img src="../img/kibo/500098.png" width="96" alt=""><br>**Searock** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Element | 50–70 |
| Watering | 50–70 |

Home talents: Water Element Expert I–III, Elemental Pioneer I–III, Innate Element Crafter I–III, Watering Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 3 points

  <img src="../img/spawn/500098_101.jpg" width="480" alt="Fleece City">

- **Rapids Ward Lv. 5** — 1 point
- **TBD 2 Lv. 5** — 1 point

## Special Skill

### Stream Attack — Special Skill

<img src="../img/skill/tex_icon_petskill_500098_01_6.png" width="48" alt="">

id `50009801` · JP ストリームアタック · internal 水波奔涌 · element Water Attribute

Rams enemies ahead, dealing Water DMG and inflicting Taunt. Also increases Water allies' DEF and grants all allies 1 Water Mark.

> Rams forward, dealing up to {0} of ATK as Water DMG and Taunting enemies hit for 10s. Also increases Water allies' DEF by {1} for 16s. The bonus rises by {2} per 100 of this Kibo's base DEF, up to {3}. Grants all allies 1 Water Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 188.4% | 3.6% | 1.8% | 18% |
| 2 | 226.2% | 3.6% | 2.3% | 21.6% |
| 3 | 282.6% | 3.6% | 2.9% | 27% |
| 4 | 339.3% | 3.6% | 3.6% | 32.4% |
| 5 | 376.8% | 3.6% | 4.1% | 36% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - Rockflow Cyclone — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 62.8% of current ATK[0] of self |
  | 2 | none | 75.4% of current ATK[0] of self |
  | 3 | none | 94.2% of current ATK[0] of self |
  | 4 | none | 113.1% of current ATK[0] of self |
  | 5 | none | 125.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500098001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6280\|2#0\|7#10000`

  Lv2: valueParam `1#7540\|2#0\|7#10000`

  Lv3: valueParam `1#9420\|2#0\|7#10000`

  Lv4: valueParam `1#11310\|2#0\|7#10000`

  Lv5: valueParam `1#12560\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Searock freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500098006` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Searock taunt — 10s*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `500098007` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `850` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water Ball damage amplification increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `854` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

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

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Water-attribute allies' DEF increased — Lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(18, 3.6 + 0.018 × base DEF[4] of source)% |
  | 2 | 16 s | min(21.6, 3.6 + 0.0225 × base DEF[4] of source)% |
  | 3 | 16 s | min(27, 3.6 + 0.02925 × base DEF[4] of source)% |
  | 4 | 16 s | min(32.4, 3.6 + 0.036 × base DEF[4] of source)% |
  | 5 | 16 s | min(36, 3.6 + 0.0405 × base DEF[4] of source)% |

  <details><summary>raw data</summary>

  element `500098015` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2072 `F_MIN(B,(source.DEF[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#18000\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#22500\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#29250\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#36000\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#40500\|2#3600\|7#10000\|8#360`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Searock - Water-attribute allies' DEF increased — Lasts 8s, increases 10%+5% of Searock's DEF*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 114.514 s | 500 + 114.4 × base DEF[4] of source% |
  | 2 | 114.514 s | 500 + 114.4 × base DEF[4] of source% |
  | 3 | 114.514 s | 500 + 114.4 × base DEF[4] of source% |
  | 4 | 114.514 s | 500 + 114.4 × base DEF[4] of source% |
  | 5 | 114.514 s | 500 + 114.4 × base DEF[4] of source% |

  <details><summary>raw data</summary>

  element `500098013` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2052 `(source.DEF[4]*A)/10000+H`

  Lv1: valueParam `1#11440\|2#0\|7#10000`

  Lv2: valueParam `1#11440\|2#0\|7#10000`

  Lv3: valueParam `1#11440\|2#0\|7#10000`

  Lv4: valueParam `1#11440\|2#0\|7#10000`

  Lv5: valueParam `1#11440\|2#0\|7#10000`

  </details>

## Skills

### Baptism of the Deep — Skill

<img src="../img/skill/tex_icon_petskill_502008_6.png" width="48" alt="">

id `502063` · JP 淵流の洗礼 · internal 渊流洗礼 · element Water Attribute

Continuously fires a powerful jet of water forward, dealing Water DMG and increasing the Water DMG enemies take.

> Continuously fires a fierce jet of water forward, dealing up to {0} of ATK as Water DMG. Inflicts "Water DMG Taken Up (L)", increasing enemy Water DMG Taken by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 61.2% | 9% | 0% |
| 2 | 73.6% | 9% | 0% |
| 3 | 92% | 9% | 0% |
| 4 | 110.4% | 9% | 0% |
| 5 | 122.8% | 9% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Flow L3 - Abyssal Baptism Damage — 23%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15.3% of current ATK[0] of self |
  | 2 | none | 18.4% of current ATK[0] of self |
  | 3 | none | 23% of current ATK[0] of self |
  | 4 | none | 27.6% of current ATK[0] of self |
  | 5 | none | 30.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50206301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1840\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2300\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2760\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3070\|2#0\|3#0\|7#10000`

  </details>

- **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Water element resistance down 2 — Water element resistance down [9.00%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -900 |
  | 2 | 16 s | -900 |
  | 3 | 16 s | -900 |
  | 4 | 16 s | -900 |
  | 5 | 16 s | -900 |

  <details><summary>raw data</summary>

  element `540053` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

### Water Bomb — Skill

<img src="../img/skill/tex_icon_petskill_502003_6.png" width="48" alt="">

id `502012` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large water ball at enemies, dealing {0} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L2-Water orb damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK[0] of self |
  | 2 | none | 62.9% of current ATK[0] of self |
  | 3 | none | 78.7% of current ATK[0] of self |
  | 4 | none | 94.4% of current ATK[0] of self |
  | 5 | none | 104.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Searock's Heavy Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50009804` · JP シーロックの重撃 · internal 岩卫重击 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - Rock Flow Whirlwind - skill screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500098004` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Searock Combined Strike Skill (break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500098000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Tidal Wave Charge — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50009805_6.png" width="48" alt="">

id `50009806` · JP 潮波の突撃 · internal 坐骑技能 · element Water Attribute

Dismounts when used. Charges forward and rams enemies for up to {0} of ATK as Water DMG.

> Dismounts when used. Charges forward and rams enemies for up to {0} of ATK as Water DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 927.9% | 3.6% | 1.3% | 24% |

**Cooldown in battle:** 30 s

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
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Mount Skill Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 309.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500098012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#30930\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### Water - Puzzle Skill — world skill: Attack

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

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700302`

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

id `50009803`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Rock Armor — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101107` · JP 岩甲 · internal 岩甲

Increases own DEF by 28%.

> Increases own DEF by 28%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rock Armor — Own Defense increases by 50%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 28% |

  <details><summary>raw data</summary>

  element `510110701` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2800\|2#0`

  </details>

[other Kibo with this trait](../traits/Rock_Armor.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
