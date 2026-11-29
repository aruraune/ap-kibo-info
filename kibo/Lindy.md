# Lindy

JP リンディ · id `500517` · element Wood Attribute · tier 5 · race Fantasy, Spirit · role Attack

> A grown Lindy has far greater control over Wood energy. The sprout it had on its head when young has grown into something resembling a hat. It's part of Lindy's body, and only those it trusts are allowed to touch it. Its "wooden staff" was grown from a young branch of the tree it protects, and Lindy treasures it above all else.

[← index](../README.md) · [Kibo Arena version](../arena/Lindy.md)

## Special Skill

### Thorn Growth — Special Skill

id `50051701` · JP 荊棘の生長 · internal 荆棘生长 · element Wood Attribute

Consumes 1 Wood Mark to gain "CRIT DMG Up (L)", increasing CRIT DMG. Also releases a large number of seeds that deal Wood DMG to enemies in the area.

> Consumes 1 Wood Mark to gain "CRIT DMG Up (L)", increasing own CRIT DMG by {0} for 16s. Then leaps into the air and fires 8 seeds at enemy locations. Each time a seed pierces an enemy, deals {1} of ATK as Wood DMG. On hitting the ground, the seed sprouts thorns that deal {2} of ATK as Wood DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 9% | 41.1% | 98.6% |
| 2 | 9% | 49.3% | 118.3% |
| 3 | 9% | 61.6% | 147.9% |
| 4 | 9% | 73.9% | 177.4% |
| 5 | 9% | 82.1% | 197.1% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500517007` | Damage | 【正式】散射荆棘-子弹伤害 (35%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4110\|2#0\|7#10000` | `1#4930\|2#0\|7#10000` | `1#6160\|2#0\|7#10000` | `1#7390\|2#0\|7#10000` | `1#8210\|2#0\|7#10000` |
| `500517008` | Damage | 【正式】散射荆棘-荆棘伤害 (35%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9860\|2#0\|7#10000` | `1#11830\|2#0\|7#10000` | `1#14790\|2#0\|7#10000` | `1#17740\|2#0\|7#10000` | `1#19710\|2#0\|7#10000` |
| `500517012` | ChangeProperty | 暴击伤害增加 | 3 s | combineType Cover, combineNumber 1, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#3200\|2#0\|7#10000` | `1#3840\|2#0\|7#10000` | `1#4800\|2#0\|7#10000` | `1#5760\|2#0\|7#10000` | `1#6400\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Seed Burst — Skill

id `505031` · JP 種バースト · internal 种子连射 · element Wood Attribute

Fires a barrage of seeds into the area ahead, dealing Wood DMG to enemies.

> Rapidly fires seeds into the area ahead, dealing up to {0} of ATK as Wood DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 52.8% |
| 2 | 62.4% |
| 3 | 79.2% |
| 4 | 94.8% |
| 5 | 104.4% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50503101` | Damage | 【正式】种子连射-伤害 (7%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Seed Blast — Skill

id `505033` · JP 種ブラスト · internal 爆破种子 · element Wood Attribute

Fires 1 seed that splits and explodes on hitting an enemy, dealing Wood DMG.

> Fires 1 seed. On hitting an enemy, it splits into smaller seeds that explode. The initial hit deals {0} of ATK as Wood DMG, and the smaller seeds deal {1} of ATK as Wood DMG per 1 hit.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 15.7% | 6.1% |
| 2 | 18.9% | 7.3% |
| 3 | 23.6% | 9.2% |
| 4 | 28.3% | 11% |
| 5 | 31.5% | 12.2% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50503301` | Damage | 【正式】种子散爆弹1-伤害 (20%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |
| `50503302` | Damage | 【正式】种子爆弹伤害-7%伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#610\|2#0\|3#0\|7#10000` | `1#730\|2#0\|3#0\|7#10000` | `1#920\|2#0\|3#0\|7#10000` | `1#1100\|2#0\|3#0\|7#10000` | `1#1220\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Lindy's Heavy Strike — Co-op Attack

id `50051704` · JP リンディの重撃 · internal 蓬蓬重击 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500517006` | Damage | 林蓬蓬合击伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 木-解密技能 — world skill: Attack

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-木 — world skill: Mining

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-木 — world skill: Swift Step

id `700207`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-木 — slot 506

id `700307`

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

id `50051703`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Clever and Cute — Trait

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510151401` | ChangeProperty | 幻灵 (登场时，攻击提升30%，持续5秒。) | 16 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510151402` | ChangeProperty | 幻灵 (登场时，破韧提升30%，持续5秒。) | 16 s | maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Clever_and_Cute.md)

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
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
