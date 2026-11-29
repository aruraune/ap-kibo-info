# Kikugi

JP キクギ · id `500754` · element Earth · tier 3 · race Unique, Beast · role Healing

> Kikugi is gentle and easygoing, always taking things slow. But in an emergency, or when its Star Link partner Katalua is in danger, it turns fierce as if it were a different creature and moves startlingly fast.

[← index](../README.md) · [Kibo Arena version](../arena/Kikugi.md)

## Special Skill

### Kikugi's Ward — Special Skill

id `50075401` · JP キクギの守護 · internal 木钉专属 · element Earth

Shields allies in the area and grants all allies 1 Earth Mark.

> Shields nearby allies for {0} of this Kibo's DEF for 15s. Grants all allies 1 Earth Mark.

| Lv | {0} |
|---|---|
| 1 | 244.3% |
| 2 | 293.2% |
| 3 | 366.5% |
| 4 | 439.8% |
| 5 | 488.6% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500754001` | Shield | 护盾 (5%最大生命值) | n/a | combineType Cover, combineNumber -1, elementType ShieldElement | `1#24430\|2#10000\|7#10000` | `1#29320\|2#10000\|7#10000` | `1#36650\|2#10000\|7#10000` | `1#43980\|2#10000\|7#10000` | `1#48860\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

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

### Ground Shake — Skill

id `506061` · JP 地揺らし · internal 地震 · element Earth

Creates a wave of stored energy, then releases a shockwave that deals Earth DMG to enemies in range.

> Generates 1 wave at the designated location to build up power, dealing {0} of ATK as Earth DMG to nearby enemies. After a brief warning, releases a shockwave around itself, dealing {1} of ATK as Earth DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 10.9% | 10.9% | 0% |
| 2 | 13.1% | 13.1% | 0% |
| 3 | 16.4% | 16.4% | 0% |
| 4 | 19.7% | 19.7% | 0% |
| 5 | 21.9% | 21.9% | 0% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50606101` | Damage | 【正式】地震L1-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1640\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2190\|2#0\|3#0\|7#10000` |
| `50606102` | Damage | 【正式】地震L1-扩散波伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Heavy Attack — Co-op Attack

id `50075404` · JP ヘビーアタック · internal 木钉合击 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Earth DMG and heavy damage to their Posture Gauge.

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
| `500754000` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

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

## Helper skills

### 木钉瞬移 — helper (blink)

id `50075403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Thick Fur — Trait

id `5101105` · JP 厚い毛皮 · internal 厚实毛发

This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

> This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510110501` | ChangeProperty | 火属性受伤增加30% (火属性受伤增加30%) | -0.001 s | maxCount -1, combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-600\|2#0` |
| `510110502` | ChangeProperty | 雷属性受伤增加30% | -0.001 s | maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-600\|2#0` |
| `510110503` | ChangeProperty | 其他伤害减免增加20%-风 | -0.001 s | maxCount -1, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Thick_Fur.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Innate factor pool: [Persistent II](../factors/Persistent_II.md) (`532093`)
