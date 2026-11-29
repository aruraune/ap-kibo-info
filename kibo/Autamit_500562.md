# Autamit

JP オータミット · id `500562` · element Earth · tier 0 · race Fantasy, Automaton · role Attack

> Autamit's eyebrows and eyes always droop, giving it a sad face. The expression never changes, whatever it's actually feeling. It expresses itself through body language and attacks anything that might threaten farmland with relentless persistence.

[← index](../README.md) · [Kibo Arena version](../arena/Autamit_500562.md)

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500470005` | Damage | 挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |
| `500470006` | Damage | 挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |
| `500470028` | Damage | 挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |
| `500470035` | Damage | 挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#32580\|2#0\|7#10000` | `1#39090\|2#0\|7#10000` | `1#48860\|2#0\|7#10000` | `1#58640\|2#0\|7#10000` | `1#65150\|2#0\|7#10000` |
| `500470041` | ChangeProperty | 地属性抗性下降10% | 6 s | combineType Cover, combineNumber 1, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50603301` | Damage | 【正式】地刺L3-伤害（宠物） (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#770\|2#0\|3#0\|7#10000` | `1#930\|2#0\|3#0\|7#10000` | `1#1160\|2#0\|3#0\|7#10000` | `1#1390\|2#0\|3#0\|7#10000` | `1#1550\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Stone Throw — Skill

id `506051` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at enemies, dealing {0} of ATK as Earth DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50605101` | Damage | 【正式】L1投石-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500470019` | Damage | 宠物迅狼合击技能（击破break）子弹 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

### 520080 — Trait

id `520080`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/520080.md)

### 520062 — Trait

id `520062`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/520062.md)
