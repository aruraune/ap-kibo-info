# Fidro

JP フィドロ · id `500211` · element Fire Attribute · tier 5 · race Fantasy, Elemental · role Support

> Fidro look like braziers. Docile Fidro are prized by travelers as a natural source of light... though a curious one may wander close without warning, so mind the burns.

[← index](../README.md) · [Kibo Arena version](../arena/Fidro.md)

## Special Skill

### Flaming Rock Ward — Special Skill

id `50021101` · JP 火岩の守護 · internal 火岩护盾 · element Fire Attribute

Slams the ground, dealing Fire DMG to enemies and creating a shield that counterattacks. Also grants all allies 1 Fire Mark.

> Slams the ground, dealing up to {0} of ATK as Fire DMG. Deploys a shield to block attacks. When an enemy touches it, the shield explodes, dealing {1} of this Kibo's ATK as Fire DMG to enemies in range. Also grants all allies 1 Fire Mark.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 218.7% | 145.9% |
| 2 | 262.5% | 175.1% |
| 3 | 328.2% | 218.8% |
| 4 | 393.9% | 262.6% |
| 5 | 437.7% | 291.8% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500211002` | Damage | 【正式】专属1-火岩护盾砸地伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7290\|2#0\|7#10000` | `1#8750\|2#0\|7#10000` | `1#10940\|2#0\|7#10000` | `1#13130\|2#0\|7#10000` | `1#14590\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Flame Pillar Barrage — Skill

id `501022` · JP 火柱連発 · internal 火柱连发 · element Fire Attribute

Raises successive Flame Pillars in a straight line ahead, dealing Fire DMG.

> Raises 6 Flame Pillars in a straight line ahead, dealing {0} of ATK as Fire DMG per 1 pillar.

| Lv | {0} |
|---|---|
| 1 | 17.5% |
| 2 | 21% |
| 3 | 26.2% |
| 4 | 31.5% |
| 5 | 35% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50102201` | Damage | 【正式】直线火柱-伤害 (35%-火属性) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Homing Fireball — Skill

id `501004` · JP 追尾する火球 · internal 追踪火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50100403` | Damage | 【正式】小火球三连-伤害 (35%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |
| `50701315` | Damage | 【正式】烈焰散射-伤害 (17%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1940\|2#0\|3#0\|7#10000` | `1#2330\|2#0\|3#0\|7#10000` | `1#2910\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` | `1#3880\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Fidro's Iron Fist — Co-op Attack

id `50021104` · JP フィドロの鉄拳 · internal 火灵冲拳 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500211001` | Damage | 【正式】宠物火岩灵合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

id `50021103`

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
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
