# Magmalos

<img src="../img/kibo/500085.png" width="256" alt="Magmalos">

JP マグマロス · id `500085` · element Fire Attribute, Earth · tier 4 · race Unique, Beast · role Support

> Magmalos can't see very well, so it often bumps its head on rocks. It's always the rock that cracks. If a person or a Kibo throws a stone to tease it, the stone will bounce off the shell and hit them in the face. That's how hard the shell is.

[← index](../README.md) · [Kibo Arena version](../arena/Magmalos.md)

## Evolution

| <img src="../img/kibo/500083.png" width="96" alt=""><br>[Grago](../kibo/Grago.md) | → Lv30 | <img src="../img/kibo/500084.png" width="96" alt=""><br>[Almaro](../kibo/Almaro.md) | → Lv60, Scorching Lava ×1 | <img src="../img/kibo/500085.png" width="96" alt=""><br>**Magmalos** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Kindling | 25–40 |

Home talents: Innate Refiner I–III, Reliable Light Eater I–III, Refining Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 2 points

  <img src="../img/spawn/500085_100.jpg" width="480" alt="Sprout Valley">

- **Sprout Valley - Medium** — 1 point

## Special Skill

### Scorching Meteor — Special Skill

<img src="../img/skill/tex_icon_petskill_500083_02_1.png" width="48" alt="">

id `50008503` · JP 灼熱の隕星 · internal 炽火陨星 · element Fire Attribute

Attacks enemies and sets the area ablaze, dealing Fire DMG. Also increases all allies' DEF.

> Curls into a ball and rolls into enemies, dealing {0} of ATK as Fire DMG 3 times. Increases all allies' DEF by {1}, plus {2} for every 100 base DEF this Kibo has, up to {3}, for 16s. Then sets the area ablaze, dealing {4} of ATK as Fire DMG to enemies every 1s for 10s.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 139.4% | 3.6% | 1.8% | 18% | 69.7% |
| 2 | 167.3% | 3.6% | 2.3% | 21.6% | 83.6% |
| 3 | 209.1% | 3.6% | 2.9% | 27% | 104.5% |
| 4 | 250.9% | 3.6% | 3.6% | 32.4% | 125.4% |
| 5 | 278.8% | 3.6% | 4.1% | 36% | 139.4% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 2 Rolling Meteor - Explosion damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 139.4% of current ATK[0] of self |
  | 2 | none | 167.3% of current ATK[0] of self |
  | 3 | none | 209.1% of current ATK[0] of self |
  | 4 | none | 250.9% of current ATK[0] of self |
  | 5 | none | 278.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500085031` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#13940\|2#0\|7#10000`

  Lv2: valueParam `1#16730\|2#0\|7#10000`

  Lv3: valueParam `1#20910\|2#0\|7#10000`

  Lv4: valueParam `1#25090\|2#0\|7#10000`

  Lv5: valueParam `1#27880\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Magmalos Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500085042` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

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
  *Developer note (machine-translated): [Final] Increase Team Defense*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(18, 3.6 + 0.018 × base DEF[4] of source)% |
  | 2 | 16 s | min(21.6, 3.6 + 0.0225 × base DEF[4] of source)% |
  | 3 | 16 s | min(27, 3.6 + 0.02925 × base DEF[4] of source)% |
  | 4 | 16 s | min(32.4, 3.6 + 0.036 × base DEF[4] of source)% |
  | 5 | 16 s | min(36, 3.6 + 0.0405 × base DEF[4] of source)% |

  <details><summary>raw data</summary>

  element `500085050` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2072 `F_MIN(B,(source.DEF[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#18000\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#22500\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#29250\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#36000\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#40500\|2#3600\|7#10000\|8#360`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 2 Rolling Meteor - Burn damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 69.7% of current ATK[0] of self |
  | 2 | none | 83.6% of current ATK[0] of self |
  | 3 | none | 104.5% of current ATK[0] of self |
  | 4 | none | 125.4% of current ATK[0] of self |
  | 5 | none | 139.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500085033` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6970\|2#0\|7#10000`

  Lv2: valueParam `1#8360\|2#0\|7#10000`

  Lv3: valueParam `1#10450\|2#0\|7#10000`

  Lv4: valueParam `1#12540\|2#0\|7#10000`

  Lv5: valueParam `1#13940\|2#0\|7#10000`

  </details>

## Skills

### Flame Pillar Collapse — Skill

<img src="../img/skill/tex_icon_PetSkillPool_501023_1.png" width="48" alt="">

id `501023` · JP 火柱崩壊 · internal 裂解火柱 · element Fire Attribute

Raises 1 Flame Pillar at the target location, then spreads more Flame Pillars outward, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG. Then spreads 4 Flame Pillars around it, dealing {1} of ATK as Fire DMG per 1 pillar.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 17% | 17.1% |
| 2 | 20.5% | 20.5% |
| 3 | 25.6% | 25.6% |
| 4 | 30.7% | 30.7% |
| 5 | 34.1% | 34.1% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600012` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spreading Fire Pillar - pillar center burst - damage — 35% - Fire Attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 20.5% of current ATK[0] of self |
  | 3 | none | 25.6% of current ATK[0] of self |
  | 4 | none | 30.7% of current ATK[0] of self |
  | 5 | none | 34.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spreading Fire Pillar - small fireball collision damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.7% of current ATK[0] of self |
  | 2 | none | 12.8% of current ATK[0] of self |
  | 3 | none | 16% of current ATK[0] of self |
  | 4 | none | 19.2% of current ATK[0] of self |
  | 5 | none | 21.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1070\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1280\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1600\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1920\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2130\|2#0\|3#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spreading Fire Pillar - landing splash damage — 70% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.4% of current ATK[0] of self |
  | 2 | none | 7.7% of current ATK[0] of self |
  | 3 | none | 9.6% of current ATK[0] of self |
  | 4 | none | 11.5% of current ATK[0] of self |
  | 5 | none | 12.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102303` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#640\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#770\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#960\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1280\|2#0\|3#0\|7#10000`

  </details>

### Multi Rock Pillar — Skill

<img src="../img/skill/tex_icon_petskill_506012_3.png" width="48" alt="">

id `506032` · JP 多重岩柱 · internal 多重地刺 · element Earth

Uses Rock Pillar Thrust 3 times in succession, dealing Earth DMG to enemies in range.

> Unleashes Rock Pillar Thrust under enemies 3 times in succession, each dealing {0} of ATK as Earth DMG to enemies in range per 1 thrust.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ground Spike L2 - Damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK[0] of self |
  | 2 | none | 21% of current ATK[0] of self |
  | 3 | none | 26.2% of current ATK[0] of self |
  | 4 | none | 31.5% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50603201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Magmalos's Ram — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_3.png" width="48" alt="">

id `50008504` · JP マグマロスの体当たり · internal 熔岩撞击 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): Combo damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500085041` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Spinning Flame Ring — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50008505_1.png" width="48" alt="">

id `50008505` · JP 炎輪の回転 · internal 坐骑功能 · element Fire Attribute

Dismounts when used. Charges up and rolls forward, dealing up to {0} of ATK as Fire DMG to enemies.

> Dismounts when used. Charges up and rolls forward, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 977.4% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Magmalos Mount Skill — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500085049` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#32580\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700301`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Earth attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-地 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700104`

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

id `50008501`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Burning Shell — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101102` · JP 燃える外殻 · internal 燃火外壳

Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

> Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Burning Shell — Defense increased by 30%, when taking damage, chance to apply Burn to target*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>9000,1,0)`
  - then applies element `14002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dot damage generic burn*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 16 s | 4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `14002` (ConfigTDotDamageElementParams) · maxCount -1, combineType Cover, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Defense +30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 18% |

  <details><summary>raw data</summary>

  element `510110202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1800\|2#0`

  </details>

[other Kibo with this trait](../traits/Burning_Shell.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cooperative I](../factors/Cooperative_I.md) (`532074`)
- Innate factor pool: [Cooperative II](../factors/Cooperative_II.md) (`532075`)
- Innate factor pool: [Cooperative III](../factors/Cooperative_III.md) (`532076`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Innate factor pool: [Cheerleader III](../factors/Cheerleader_III.md) (`532085`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
