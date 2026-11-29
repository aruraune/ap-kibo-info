# Autamit

JP オータミット · id `500470` · element Earth · tier 4 · race Fantasy, Automaton · role Attack

> Autamit's eyebrows and eyes always droop, giving it a sad face. The expression never changes, whatever it's actually feeling. It expresses itself through body language and attacks anything that might threaten farmland with relentless persistence.

[← index](../README.md) · [Kibo Arena version](../arena/Autamit.md)

## Special Skill

### Scythe Storm — Special Skill

id `50047001` · JP サイスストーム · internal 镰舞风暴 · element Earth

Deals Earth DMG to nearby enemies and increases the Earth DMG they take.

> Spins into enemies, dealing up to {0} of ATK as Earth DMG. Then leaps into the air and brings down the scythe, dealing up to {1} of ATK as Earth DMG. Inflicts "Earth DMG Taken Up (S)" on enemies hit, increasing the Earth DMG they take by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 977.4% | 814.5% | 4.5% |
| 2 | 1173% | 977.4% | 4.5% |
| 3 | 1465.8% | 1221.5% | 4.5% |
| 4 | 1759.2% | 1466% | 4.5% |
| 5 | 1954.8% | 1628.9% | 4.5% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500470005` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

- `500470006` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

- `500470028` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

- `500470035` **Damage** — 挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*39090)/10000` | `1#39090\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*48860)/10000` | `1#48860\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*58640)/10000` | `1#58640\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*65150)/10000` | `1#65150\|2#0\|7#10000` |

- `500470041` **ChangeProperty** — 地属性抗性下降10% · combineType Cover, combineNumber 1, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 6 s | `16290` | `1#16290\|2#0\|7#10000` |
  | 2 | 6 s | `19550` | `1#19550\|2#0\|7#10000` |
  | 3 | 6 s | `24430` | `1#24430\|2#0\|7#10000` |
  | 4 | 6 s | `29320` | `1#29320\|2#0\|7#10000` |
  | 5 | 6 s | `32580` | `1#32580\|2#0\|7#10000` |

## Skills

### Rock Pillar Array — Skill

id `506033` · JP 岩柱陣列 · internal 地刺阵列 · element Earth

Spreads successive Rock Pillar Thrusts in a cone ahead, dealing Earth DMG to enemies in range.

> Triggers Rock Pillar Thrust at its feet. The attack spreads ahead in a cone until it covers the entire area, dealing up to {0} of ATK as Earth DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 84.7% | 0% | 0% |
| 2 | 102.3% | 0% | 0% |
| 3 | 127.6% | 0% | 0% |
| 4 | 152.9% | 0% | 0% |
| 5 | 170.5% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50603301` **Damage** — 【正式】地刺L3-伤害（宠物） (35%-地属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(770*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#770\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(930*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#930\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1160\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1390*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1390\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1550*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1550\|2#0\|3#0\|7#10000` |

### Stone-Piercing Slash — Skill

id `506002` · JP 石穿の斬撃 · internal 岩韧斩 · element Earth

Slashes forward, dealing Earth DMG to enemies in the area.

> Slashes ahead, dealing up to {0} of ATK as Earth DMG to enemies in a cone.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.1% | 0% | 0% |
| 3 | 59.1% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.6% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701358` **Damage** — 【正式】岩韧斩-伤害 (35%-地属性-物理) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*1310)/10000` | `1#1310\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*1570)/10000` | `1#1570\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*1970)/10000` | `1#1970\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*2360)/10000` | `1#2360\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*2620)/10000` | `1#2620\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Autamit's assault — Co-op Attack

id `50047007` · JP オータミットの突襲 · internal 秋日突袭 · element Earth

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

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500470019` **Damage** — 宠物迅狼合击技能（击破break）子弹 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0\|7#10000` |

## World / fixed-slot skills

### 地-解密技能 — world skill: Attack

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-地 — world skill: Mining

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-地 — world skill: Swift Step

id `700204`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-地 — slot 506

id `700304`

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

id `50047006`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Mind's Eye — Trait

id `5101316` · JP 心眼 · internal 心眼

Increases this Kibo's CRIT DMG by 22%.

> Increases this Kibo's CRIT DMG by 22%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131601` **ChangeProperty** — 心眼 (暴击伤害提高20%) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2200` | `1#2200\|2#0` |

[other Kibo with this trait](../traits/Minds_Eye.md)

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
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
