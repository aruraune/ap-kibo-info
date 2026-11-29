# Searock

JP シーロック · id `500098` · element Water Attribute · tier 5 · race Fantasy, Elemental · role Support

> It gathers stone and other materials to build itself a new body and intimidate other creatures. It won't strike first, but meet it with hostility and it can lash out with a current powerful enough to smash a rock wall.

[← index](../README.md) · [Kibo Arena version](../arena/Searock.md)

## Special Skill

### Stream Attack — Special Skill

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500098001` | Damage | 【正式】专属1-岩流旋风 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6280\|2#0\|7#10000` | `1#7540\|2#0\|7#10000` | `1#9420\|2#0\|7#10000` | `1#11310\|2#0\|7#10000` | `1#12560\|2#0\|7#10000` |
| `500098013` | ChangeProperty | 水岩卫-水属性友军防御力提升 (持续8s，提升水岩卫防御力的10%+5%) | 114.514 s | combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#11440\|2#0\|7#10000` | `1#11440\|2#0\|7#10000` | `1#11440\|2#0\|7#10000` | `1#11440\|2#0\|7#10000` | `1#11440\|2#0\|7#10000` |
| `500098015` | ChangeProperty | 水属性友军防御力增加 (持续16s) | 16 s | combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#18000\|2#1800\|7#10000\|8#360` | `1#22500\|2#2160\|7#10000\|8#360` | `1#29250\|2#2700\|7#10000\|8#360` | `1#36000\|2#3240\|7#10000\|8#360` | `1#40500\|2#3600\|7#10000\|8#360` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Baptism of the Deep — Skill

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50206301` | Damage | 【正式】水流L3-渊流洗礼伤害 (23%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1530\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` | `1#2300\|2#0\|3#0\|7#10000` | `1#2760\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Water Bomb — Skill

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50201201` | Damage | 【正式】水弹L2-水球伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Searock's Heavy Strike — Co-op Attack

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500098000` | Damage | 【正式】宠物水岩卫合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Tidal Wave Charge — Mounted Skill

id `50009806` · JP 潮波の突撃 · internal 坐骑技能 · element Water Attribute

Dismounts when used. Charges forward and rams enemies for up to {0} of ATK as Water DMG.

> Dismounts when used. Charges forward and rams enemies for up to {0} of ATK as Water DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 927.9% | 3.6% | 1.3% | 24% |

**Cooldown in battle:** 30 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500098012` | Damage | 【正式】坐骑技能伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#30930\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### Water - Puzzle Skill — world skill: Attack

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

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

id `5101107` · JP 岩甲 · internal 岩甲

Increases own DEF by 28%.

> Increases own DEF by 28%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510110701` | ChangeProperty | 岩甲 (自身防御力上升50%。) | -0.001 s | maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#2800\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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
