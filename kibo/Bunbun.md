# Bunbun

JP ブルル · id `500091` · element Lightning, Earth · tier 5 · race Unique, Beast · role Support

> Aside from eating and sleeping, there's nothing this Kibo likes better than digging up the ground. That's why Nono named it "Bunbun." Tough and thick-skinned, it does well in dense forests or rocky mountains. Even with a load on its back it can beat a quick retreat, making it an excellent exploring companion. For some reason, it shows no sign of growing up. Other Chonoko gradually grow into Boaraga, but Bunbun is as round and cute as ever. Perhaps it's because Bunbun is always young at heart...

[← index](../README.md) · [Kibo Arena version](../arena/Bunbun.md)

## Special Skill

### Headlong Charge — Special Skill

id `50009101` · JP 猪突猛進 · internal 猪突猛进 · element Lightning

Charges at enemies 3 times, dealing Lightning DMG and increasing all allies' Lightning DMG.

> Charges at enemies 3 times in rapid succession, dealing {0} of ATK as Lightning DMG per 1 charge. Increases all allies' Lightning DMG by {1}, plus {2} for every 100 base EX Power this Kibo has, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 309.3% | 2.1% | 0.6% | 10.5% |
| 2 | 371.1% | 2.1% | 0.7% | 12.6% |
| 3 | 463.9% | 2.1% | 0.9% | 15.8% |
| 4 | 556.7% | 2.1% | 1.1% | 18.9% |
| 5 | 618.5% | 2.1% | 1.3% | 21% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500091005` | Damage | 【正式】冲锋 (专属) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#30930\|2#0\|7#10000` | `1#37110\|2#0\|7#10000` | `1#46390\|2#0\|7#10000` | `1#55670\|2#0\|7#10000` | `1#61850\|2#0\|7#10000` |
| `500091006` | ChangeProperty | 【正式】专属1-雷伤提高（超限） | 16 s | combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#5600\|2#1050\|7#10000\|8#210` | `1#7000\|2#1260\|7#10000\|8#210` | `1#9133\|2#1580\|7#10000\|8#210` | `1#11200\|2#1890\|7#10000\|8#210` | `1#12600\|2#2100\|7#10000\|8#210` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Triple Lightning Beam — Skill

id `507032` · JP 三重雷光 · internal 三重雷束 · element Lightning

Fires 3 parallel lightning beams, dealing Lightning DMG to enemies hit.

> Fires 3 parallel lightning beams, dealing {0} of ATK as Lightning DMG per 1 beam that hits an enemy.

| Lv | {0} |
|---|---|
| 1 | 52.4% |
| 2 | 63% |
| 3 | 78.6% |
| 4 | 94.4% |
| 5 | 104.8% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50703201` | Damage | 【正式】技能池-并联电路-伤害 (5%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Summon Lightning — Skill

id `507041` · JP 召雷 · internal 落雷 · element Lightning

Calls down lightning, dealing Lightning DMG to enemies in range.

> Calls down lightning at the target location, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} |
|---|---|
| 1 | 21.8% |
| 2 | 26.2% |
| 3 | 32.8% |
| 4 | 39.4% |
| 5 | 43.8% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50704101` | Damage | 【正式】落雷-伤害 (8%) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1640\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2190\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Bunbun Attack — Co-op Attack

id `50009104` · JP ブルルアタック · internal 拱拱拱 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams forward, dealing {0} of ATK as Lightning DMG and heavy damage to enemy Posture Gauge.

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
| `500091000` | Damage | 宠物野猪合击技能（击破break）伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

id `700305`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-地 — slot 508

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

id `50009103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Elemental Horns — Trait

id `5101221` · JP 元素の角 · internal 元素之角

Increases this Kibo's All Elemental DMG dealt by 14%.

> Increases this Kibo's All Elemental DMG dealt by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510122101` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122102` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122103` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122104` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122105` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122106` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122107` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122108` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122109` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510122110` | ChangeProperty | 元素角 (全元素伤害提升20%；) | -0.001 s | maxCount -1, combineType Cover, attributeID NORMAL_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Elemental_Horns.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
