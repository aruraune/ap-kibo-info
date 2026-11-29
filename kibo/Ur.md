# Ur

JP ウル · id `500072` · element Ice · tier 4 · race Unique, Beast · role Attack

> A brave, powerful Luporime. Ur grew up in Charlulu Village alongside the hunter Terara, and the two share a deep bond. Bold and fearless, Ur never shrinks from danger and is a loyal companion you can count on.

[← index](../README.md) · [Kibo Arena version](../arena/Ur.md)

## Special Skill

### Frost Dash — Special Skill

id `50007201` · JP フロストダッシュ · internal 极寒冲刺 · element Ice

Increases this Kibo's DEF Penetration, then roars and charges forward, dealing Ice DMG and inflicting "Freeze". "Freeze": The target cannot act.

> Gains "DEF Penetration (S)", increasing own DEF Penetration by {0} for 16s. Then roars, dealing up to {1} of ATK as Ice DMG to nearby enemies. Charges at enemies, dealing up to {2} of ATK as Ice DMG and inflicting "Freeze" for 4s. "Freeze": The target cannot act.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4% | 208.8% | 208.8% |
| 2 | 4% | 250.8% | 250.8% |
| 3 | 4% | 313.2% | 313.2% |
| 4 | 4% | 376% | 375.9% |
| 5 | 4% | 417.6% | 417.9% |

**Cooldown in battle:** 18 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ur Charge-Damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 69.6% of ATK[0] of self |
  | 2 | none | 83.6% of ATK[0] of self |
  | 3 | none | 104.4% of ATK[0] of self |
  | 4 | none | 125.3% of ATK[0] of self |
  | 5 | none | 139.3% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500072001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6960\|2#0\|7#10000`

  Lv2: valueParam `1#8360\|2#0\|7#10000`

  Lv3: valueParam `1#10440\|2#0\|7#10000`

  Lv4: valueParam `1#12530\|2#0\|7#10000`

  Lv5: valueParam `1#13930\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ur Charge-Roar Damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.2% of ATK[0] of self |
  | 2 | none | 62.7% of ATK[0] of self |
  | 3 | none | 78.3% of ATK[0] of self |
  | 4 | none | 94% of ATK[0] of self |
  | 5 | none | 104.4% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500072002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#5220\|2#0\|7#10000`

  Lv2: valueParam `1#6270\|2#0\|7#10000`

  Lv3: valueParam `1#7830\|2#0\|7#10000`

  Lv4: valueParam `1#9400\|2#0\|7#10000`

  Lv5: valueParam `1#10440\|2#0\|7#10000`

  </details>

## Skills

### Ice Pillar Barrage — Skill

id `503004` · JP 氷柱連射 · internal 冰矛连射 · element Ice

Fires several ice pillars at the target, dealing Ice DMG.

> Fires 14 ice pillars in succession at the target. Each 1 pillar deals {0} of ATK as Ice DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Spear Barrage - damage — 17% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of ATK[0] of self |
  | 2 | none | 21% of ATK[0] of self |
  | 3 | none | 26.2% of ATK[0] of self |
  | 4 | none | 31.5% of ATK[0] of self |
  | 5 | none | 35% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701371` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

### Freeze Laser — Skill

id `503073` · JP 凍結レーザー · internal 冰冻光线 · element Ice

Fires a continuous, long beam at enemies, dealing Ice DMG on hit.

> Fires a continuous long beam at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 127.8% | 0% | 0% |
| 2 | 153.6% | 0% | 0% |
| 3 | 192% | 0% | 0% |
| 4 | 229.8% | 0% | 0% |
| 5 | 255.6% | 0% | 0% |

**Cooldown in battle:** 16 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Laser - Damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.3% of ATK[0] of self |
  | 2 | none | 25.6% of ATK[0] of self |
  | 3 | none | 32% of ATK[0] of self |
  | 4 | none | 38.3% of ATK[0] of self |
  | 5 | none | 42.6% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50307301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2130\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3200\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4260\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Ur Slash — Co-op Attack

id `50007204` · JP ウルの斬撃 · internal 乌尔斩击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Slashes the enemy, dealing {0} of ATK as Ice DMG and heavy damage to its Posture Gauge.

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

  element `500072007` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Luporime Charge — Mounted Skill

id `50007205` · JP フィンヴォルフの突撃 · internal 乌尔-宠物坐骑技能 · element Ice

Charges forward quickly, dealing up to {0} of ATK as Ice DMG to enemies and inflicting "Freeze" for 3s. "Freeze": The target cannot act.

> Charges forward quickly, dealing up to {0} of ATK as Ice DMG to enemies and inflicting "Freeze" for 3s. "Freeze": The target cannot act.

| Lv | {0} |
|---|---|
| 1 | 366.7% |

**Cooldown in battle:** 12 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ur-Freeze Effect*

  | Lv | duration |  |
  |---|---|
  | 1 | 3 s |  |

  <details><summary>raw data</summary>

  element `500072011` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Mount Ur Charge-Roar Damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 36.7% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500072015` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3670\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Mount Ur Charge-Damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 73.3% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500072016` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#7330\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 50002207 — slot 401

id `50002207`

*No in-game name or description: the game has no player text for this skill.*

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-冰 — world skill: Swift Step

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

id `700306`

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

id `50007203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Hunter's Nose — Trait

id `5101209` · JP ハンターの嗅覚 · internal 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Hunter's Scent — When the target has a debuff, damage increased by 15%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1400 |

  <details><summary>raw data</summary>

  element `510120901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Hunters_Nose.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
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
