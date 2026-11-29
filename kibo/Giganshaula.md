# Giganshaula

JP ギガンシャウラ · id `500042` · element Earth · tier 6 · race Unique, Scale · role Attack

Variant name: Variant Giganshaula

> Giganshaula are every bit as formidable as they look, with tremendous offensive and defensive strength and an instinctive love of battle. For them, fighting is a way to settle disputes, communicate, and play.

[← index](../README.md) · [Kibo Arena version](../arena/Giganshaula.md)

## Special Skill

### Gigant Smash — Special Skill

id `50004202` · JP ギガンドスマッシュ · internal 角斗重锤 · element Earth

Increases this Kibo's ATK and that of its Earth partner, then slams the target area for Earth DMG to nearby enemies.

> Increases own ATK and that of its Earth partner by {0} for 16s. The bonus increases by {1} per 100 of this Kibo's base ATK, up to {2}. Then slams the area around the enemy, dealing up to {3} of ATK as Earth DMG to nearby enemies.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1.5% | 0.2% | 7.5% | 1995.3% |
| 2 | 1.5% | 0.3% | 9% | 2394.3% |
| 3 | 1.5% | 0.4% | 11.3% | 2992.8% |
| 4 | 1.5% | 0.5% | 13.5% | 3591.6% |
| 5 | 1.5% | 0.5% | 15% | 3990.6% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500042005` | Damage | 【正式】专属2-沸血重锤伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#66510\|2#0\|7#10000` | `1#79810\|2#0\|7#10000` | `1#99760\|2#0\|7#10000` | `1#119720\|2#0\|7#10000` | `1#133020\|2#0\|7#10000` |
| `500042224` | ChangeProperty | 【buff效果】沸血重锤攻击强化-属性变更 | -0.001 s | maxCount 99999, combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#2308\|2#750\|7#10000\|8#150` | `1#2885\|2#900\|7#10000\|8#150` | `1#3769\|2#1130\|7#10000\|8#150` | `1#4615\|2#1350\|7#10000\|8#150` | `1#5192\|2#1500\|7#10000\|8#150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Stone Spike Volley — Skill

id `506007` · JP 岩錐の散弾 · internal 岩锥散射 · element Earth

Fires several rock spikes in a cone ahead, dealing Earth DMG.

> Fires multiple Rock Spikes in a cone, dealing {0} of ATK as Earth DMG per 1 spike to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 35% | 0% | 0% |
| 2 | 42% | 0% | 0% |
| 3 | 52.4% | 0% | 0% |
| 4 | 62.9% | 0% | 0% |
| 5 | 69.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701363` | Damage | 【正式】岩锥散射-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3500\|2#0\|3#0\|7#10000` | `1#4200\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#6990\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

## Co-op Attack

### Giganshaula's fierce stab — Co-op Attack

id `50004204` · JP ギガンシャウラの猛刺 · internal 角斗猛刺 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Impales the enemy, dealing {0} of ATK as Earth DMG and heavy damage to its Posture Gauge.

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
| `500042001` | Damage | 宠物合击技能 | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Stone-Splitting Thrust — Mounted Skill

id `50004206` · JP 岩突石裂 · internal 岩突石裂 · element Earth

Releases a shockwave ahead, dealing up to {0} of ATK as Earth DMG to enemies. Deals 3600 DMG to mineral deposits and yields extra materials when breaking Windcopper Ore.

> Releases a shockwave ahead, dealing up to {0} of ATK as Earth DMG to enemies. Deals 3600 DMG to mineral deposits and yields extra materials when breaking Windcopper Ore.

| Lv | {0} |
|---|---|
| 1 | 1527% |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500042212` | Damage | 【坐骑】角斗蜥-响应技能 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#50900\|2#0\|7#10000` |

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

id `50004203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Expert Hunter — Trait

id `5101305` · JP 熟練ハンター · internal 资深猎手

Increases this Kibo's ATK by 15% when attacking a Broken enemy.

> Increases this Kibo's ATK by 15% when attacking a Broken enemy.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130501` | ChangeProperty | 暴脾气 (攻击Break的敌人时，攻击增加30%。) | -0.001 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Expert_Hunter.md)

### Gladiator — Trait

id `5101614` · JP 剣闘士 · internal 角斗者

Increases this Kibo's ATK by 10% when dealing DMG to a boss.

> Increases this Kibo's ATK by 10% when dealing DMG to a boss.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510161401` | ChangeProperty | 对首领敌人，造成伤害时攻击提高10% | -0.001 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Gladiator.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Soul of Steel](../factors/Soul_of_Steel.md) (`536028`)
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
