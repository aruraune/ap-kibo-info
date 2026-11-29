# Salamand

JP サラマンド · id `500058` · element Fire Attribute · tier 4 · race Unique, Feather · role Attack

> A member of the ancient "Winged Dragon" Kibo lineage. Clever and perceptive, it favors dry places and tries to drive Water Kibo out of its territory.

[← index](../README.md) · [Kibo Arena version](../arena/Salamand.md)

## Special Skill

### Flamefeather Arrow — Special Skill

id `50005801` · JP 焔羽の鋭矢 · internal 焰翎利箭 · element Fire Attribute

Attacks enemies for Fire DMG. Consumes 1 Fire Mark to deal EX DMG 1 time.

> Fires 7 flame feathers in a spread, dealing {0} of ATK as Fire DMG per 1 feather to enemies. If the central feather hits an enemy, can consume 1 Fire Mark to deal EX DMG 1 time.

| Lv | {0} |
|---|---|
| 1 | 232.7% |
| 2 | 279.2% |
| 3 | 349% |
| 4 | 418.8% |
| 5 | 465.4% |

**Cooldown in battle:** 24 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Salamand - Exclusive 1 - Fire Feather Arrow — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 232.7% of ATK[0] of self |
  | 2 | none | 279.2% of ATK[0] of self |
  | 3 | none | 349% of ATK[0] of self |
  | 4 | none | 418.8% of ATK[0] of self |
  | 5 | none | 465.4% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500058004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#23270\|2#0\|7#10000`

  Lv2: valueParam `1#27920\|2#0\|7#10000`

  Lv3: valueParam `1#34900\|2#0\|7#10000`

  Lv4: valueParam `1#41880\|2#0\|7#10000`

  Lv5: valueParam `1#46540\|2#0\|7#10000`

  </details>

## Skills

### Explosive Fireball — Skill

id `501006` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires 1 large Fireball from above at the target location. It splits into embers that scatter around the area. They explode after a delay or when an enemy approaches, dealing Fire DMG.

> Fires 1 large Fireball from above at the target location, dealing up to {0} of ATK as Fire DMG. It splits into embers that scatter around the area, dealing {1} of ATK as Fire DMG per 1 ember. The embers explode after a delay or when enemies approach, dealing {2} of ATK as Fire DMG per 1 explosion.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 34% | 21.3% | 14.9% |
| 2 | 41% | 25.6% | 17.9% |
| 3 | 51.2% | 32% | 22.4% |
| 4 | 61.4% | 38.3% | 26.8% |
| 5 | 68.2% | 42.6% | 29.8% |

**Cooldown in battle:** 17 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Mine - Explosion damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of ATK[0] of self |
  | 2 | none | 20.5% of ATK[0] of self |
  | 3 | none | 25.6% of ATK[0] of self |
  | 4 | none | 30.7% of ATK[0] of self |
  | 5 | none | 34.1% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100601` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Mine - Sub-mine Explosion damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 14.9% of ATK[0] of self |
  | 2 | none | 17.9% of ATK[0] of self |
  | 3 | none | 22.4% of ATK[0] of self |
  | 4 | none | 26.8% of ATK[0] of self |
  | 5 | none | 29.8% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100602` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1490\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1790\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2240\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2680\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2980\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Mine - Large Fireball Collision damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of ATK[0] of self |
  | 2 | none | 20.5% of ATK[0] of self |
  | 3 | none | 25.6% of ATK[0] of self |
  | 4 | none | 30.7% of ATK[0] of self |
  | 5 | none | 34.1% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100603` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Mine - Small Fireball Collision damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.3% of ATK[0] of self |
  | 2 | none | 25.6% of ATK[0] of self |
  | 3 | none | 32% of ATK[0] of self |
  | 4 | none | 38.3% of ATK[0] of self |
  | 5 | none | 42.6% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100604` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2130\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3200\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4260\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Blazing Meteor - damage — 70% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 314.7% of ATK[0] of self |
  | 2 | none | 377.6% of ATK[0] of self |
  | 3 | none | 472% of ATK[0] of self |
  | 4 | none | 566.4% of ATK[0] of self |
  | 5 | none | 629.3% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701397` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#31470\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#37760\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#47200\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#56640\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#62930\|2#0\|3#0\|7#10000`

  </details>

### Sweeping Flames — Skill

id `501041` · JP 火炎掃射 · internal 火焰扫射 · element Fire Attribute

Sweeps flames back and forth across a rectangular area ahead, dealing Fire DMG.

> Sweeps flames back and forth across a rectangular area ahead, dealing {0} of ATK as Fire DMG per 1 pass.

| Lv | {0} |
|---|---|
| 1 | 1.8% |
| 2 | 2.2% |
| 3 | 2.7% |
| 4 | 3.3% |
| 5 | 3.6% |

**Cooldown in battle:** 4 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Breath - base damage — 35% - Fire Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1.8% of ATK[0] of self |
  | 2 | none | 2.2% of ATK[0] of self |
  | 3 | none | 2.7% of ATK[0] of self |
  | 4 | none | 3.3% of ATK[0] of self |
  | 5 | none | 3.6% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50104101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#180\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#220\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#270\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#330\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#360\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Salamand's Ram — Co-op Attack

id `50005804` · JP サラマンドの体当たり · internal 焰翎撞击 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies ahead, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauges.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of ATK[0] of self |
  | 2 | none | 351.6% of ATK[0] of self |
  | 3 | none | 452% of ATK[0] of self |
  | 4 | none | 552.5% of ATK[0] of self |
  | 5 | none | 652.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500058006` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Flame Burst — Mounted Skill

id `50005805` · JP 爆炎 · internal 宠物坐骑技能 · element Fire Attribute

Fires a large Fireball forward, dealing {0} of ATK as Fire DMG to enemies.

> Fires a large Fireball forward, dealing {0} of ATK as Fire DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 101.8% |

**Cooldown in battle:** 5 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Big Fireball - Damage — 70% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 101.8% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500058013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#10180\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

id `700301`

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

id `50005803`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### First Strike Fang — Trait

id `5101306` · JP 先制の牙 · internal 先制之牙

After entering combat, increases DEF Penetration by 40% for 16s.

> After entering combat, increases DEF Penetration by 40% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Priority Fang — Against targets with HP above 70%, defense penetration increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 4000 |

  <details><summary>raw data</summary>

  element `510130601` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#4000\|2#0`

  </details>

[other Kibo with this trait](../traits/First_Strike_Fang.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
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
