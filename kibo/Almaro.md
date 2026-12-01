# Almaro

<img src="../img/kibo/500084.png" width="256" alt="Almaro">

JP アルマロ · id `500084` · element Fire Attribute, Earth · tier 4 · race Unique, Beast · role Support

> Almaro's defenses keep most predators away, leaving it plenty of time to itself. To other Kibo, digging holes or lounging around might not seem like much of a life. But just as its bony plates turn aside attacks, Almaro is sure enough of itself to shrug off whatever anyone says.

[← index](../README.md) · [Kibo Arena version](../arena/Almaro.md)

## Evolution

| <img src="../img/kibo/500083.png" width="96" alt=""><br>[Grago](../kibo/Grago.md) | → Lv30 | <img src="../img/kibo/500084.png" width="96" alt=""><br>**Almaro** | → Lv60, Scorching Lava ×1 | <img src="../img/kibo/500085.png" width="96" alt=""><br>[Magmalos](../kibo/Magmalos.md) |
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

- **Sprout Valley** — 7 points

  <img src="../img/spawn/500084_100.jpg" width="480" alt="Sprout Valley">

- **Sprout Valley - Medium** — 1 point

## Special Skill

### Blazing Leap — Special Skill

<img src="../img/skill/tex_icon_petskill_500083_02_1.png" width="48" alt="">

id `50008403` · JP 烈火の躍撃 · internal 炎火跃击 · element Fire Attribute

Attacks enemies for Fire DMG and increases all allies' DEF.

> Curls into a ball and rolls into enemies, dealing {0} of ATK as Fire DMG 3 times. Increases all allies' DEF by {1}, plus {2} for every 100 base DEF this Kibo has, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 261.3% | 3.6% | 1.8% | 18% |
| 2 | 313.6% | 3.6% | 2.3% | 21.6% |
| 3 | 392% | 3.6% | 2.9% | 27% |
| 4 | 470.4% | 3.6% | 3.6% | 32.4% |
| 5 | 522.7% | 3.6% | 4.1% | 36% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 2 Flame Rolling Ball - Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 261.3% of current ATK[0] of self |
  | 2 | none | 313.6% of current ATK[0] of self |
  | 3 | none | 392% of current ATK[0] of self |
  | 4 | none | 470.4% of current ATK[0] of self |
  | 5 | none | 522.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500084031` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#26130\|2#0\|7#10000`

  Lv2: valueParam `1#31360\|2#0\|7#10000`

  Lv3: valueParam `1#39200\|2#0\|7#10000`

  Lv4: valueParam `1#47040\|2#0\|7#10000`

  Lv5: valueParam `1#52270\|2#0\|7#10000`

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

  element `500084043` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2072 `F_MIN(B,(source.DEF[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#18000\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#22500\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#29250\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#36000\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#40500\|2#3600\|7#10000\|8#360`

  </details>

## Skills

### Spreading Flame Pillars — Skill

<img src="../img/skill/tex_icon_PetSkillPool_501023_1.png" width="48" alt="">

id `501026` · JP 火柱拡散 · internal 扩散火柱 · element Fire Attribute

Raises 1 Flame Pillar at the target location, then spreads a few Flame Pillars around it, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG. Then spreads 2 more Flame Pillars outward, dealing {1} of ATK as Fire DMG per 1 pillar.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 15.7% | 28.9% |
| 2 | 18.9% | 34.6% |
| 3 | 23.6% | 43.3% |
| 4 | 28.3% | 52% |
| 5 | 31.5% | 57.7% |

**Cooldown in battle:** 10 s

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
  *Developer note (machine-translated): [Final] Spreading Fire Pillar (Small) Fire Pillar Center Burst - Damage — 35% - Fire Attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15.7% of current ATK[0] of self |
  | 2 | none | 18.9% of current ATK[0] of self |
  | 3 | none | 23.6% of current ATK[0] of self |
  | 4 | none | 28.3% of current ATK[0] of self |
  | 5 | none | 31.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102604` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1890\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3150\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spreading Fire Pillar (Small) - Small Fireball Collision Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.9% of current ATK[0] of self |
  | 2 | none | 9.4% of current ATK[0] of self |
  | 3 | none | 11.8% of current ATK[0] of self |
  | 4 | none | 14.2% of current ATK[0] of self |
  | 5 | none | 15.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102605` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#940\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1180\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1420\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1570\|2#0\|3#0\|7#10000`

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
  *Developer note (machine-translated): [Final] Spreading Fire Pillar (Small) Small Fire Pillar Center Burst - Damage — 35% - Fire Attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21% of current ATK[0] of self |
  | 2 | none | 25.2% of current ATK[0] of self |
  | 3 | none | 31.5% of current ATK[0] of self |
  | 4 | none | 37.8% of current ATK[0] of self |
  | 5 | none | 42% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102606` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2520\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3780\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4200\|2#0\|3#0\|7#10000`

  </details>

### Rock Pillar — Skill

<img src="../img/skill/tex_icon_petskill_506011_3.png" width="48" alt="">

id `506031` · JP 岩柱 · internal 地刺 · element Earth

Uses Rock Pillar Thrust, dealing Earth DMG to enemies in range.

> Thrusts a Rock Pillar up from beneath the enemy, dealing {0} of ATK as Earth DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Earth Spike L1 - Damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50603101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Almaro's Ram — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50008404` · JP アルマロの体当たり · internal 覆甲撞击 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Earth DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): Combo damage s*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500084041` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

id `50008401`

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
