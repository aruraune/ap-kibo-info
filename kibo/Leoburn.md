# Leoburn

JP レオバーンド · id `500216` · element Fire Attribute · tier 5 · race Unique, Beast · role Attack

> Leoburn are agile and exceptionally fast runners. They hide their presence and ambush prey, sometimes bringing it down with a single strike of their sharp claws and fangs. Fiercely independent, they are wary of every Kibo that comes near and treat their roaming grounds as their territory.

[← index](../README.md) · [Kibo Arena version](../arena/Leoburn.md)

## Special Skill

### Explosive Claws — Special Skill

id `50021601` · JP 爆破の爪 · internal 爆破爪 · element Fire Attribute

Attacks enemies for Fire DMG.

> Swings its claws fiercely ahead, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 1629% |
| 2 | 1954.5% |
| 3 | 2443.4% |
| 4 | 2931.8% |
| 5 | 3257.3% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500216002` | Damage | 【正式】烈豹-专属1-爆破爪小伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#21720\|2#0\|7#10000` | `1#26060\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` | `1#39090\|2#0\|7#10000` | `1#43430\|2#0\|7#10000` |
| `500216011` | Damage | 【正式】烈豹-专属1-爆破爪小伤害-大音效 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#32580\|2#0\|7#10000` | `1#39090\|2#0\|7#10000` | `1#48860\|2#0\|7#10000` | `1#58640\|2#0\|7#10000` | `1#65150\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50100601` | Damage | 【正式】分裂地雷-爆炸伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50100602` | Damage | 【正式】分裂地雷-子雷爆炸伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1490\|2#0\|3#0\|7#10000` | `1#1790\|2#0\|3#0\|7#10000` | `1#2240\|2#0\|3#0\|7#10000` | `1#2680\|2#0\|3#0\|7#10000` | `1#2980\|2#0\|3#0\|7#10000` |
| `50100603` | Damage | 【正式】分裂地雷-大火球碰撞伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50100604` | Damage | 【正式】分裂地雷-小火球碰撞伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3200\|2#0\|3#0\|7#10000` | `1#3830\|2#0\|3#0\|7#10000` | `1#4260\|2#0\|3#0\|7#10000` |
| `50701397` | Damage | 【正式】烈火流星-伤害 (70%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#31470\|2#0\|3#0\|7#10000` | `1#37760\|2#0\|3#0\|7#10000` | `1#47200\|2#0\|3#0\|7#10000` | `1#56640\|2#0\|3#0\|7#10000` | `1#62930\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Blazing Explosion — Skill

id `501012` · JP 烈火爆発 · internal 烈焰爆发 · element Fire Attribute

Releases 2 rapidly expanding flame shockwaves around itself, dealing Fire DMG.

> Releases 2 rapidly expanding shockwaves of fire around self, dealing up to {0} of ATK as Fire DMG to enemies hit.

| Lv | {0} |
|---|---|
| 1 | 52.4% |
| 2 | 63% |
| 3 | 78.6% |
| 4 | 94.4% |
| 5 | 105% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50101203` | Damage | 【正式】圆环炎爆冲击-伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `50101204` | Damage | 【正式】圆环炎爆冲击-大圈伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Leoburn's Fierce Strike — Co-op Attack

id `50021604` · JP レオバーンドの猛撃 · internal 烈豹猛击 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Pounces on enemies and bites, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500216009` | Damage | 烈豹奇力合击技能（击破break）伤害 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Explosive Charge — Mounted Skill

id `50021606` · JP 爆発突進 · internal 爆发奔袭 · element Fire Attribute

Rushes forward, increasing this Kibo's Movement Speed by 15% for 5s.

> Rushes forward, increasing this Kibo's Movement Speed by 15% for 5s.

**Cooldown in battle:** 12 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500216014` | ChangeProperty | 【坐骑】-属性变更-移动速度 | 5 s | combineType Cover, combineNumber 1, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement | `1#1500\|2#0\|7#10000` |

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

id `50021603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Flammable Body — Trait

id `5101226` · JP 引火体質 · internal 引火体质

Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

> Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510122601` | Trigger | 引火 (特技伤害有30%概率施加燃烧。) | n/a | maxCount -1, combineType Cover, elementType TriggerElement | `1#0\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Flammable_Body.md)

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
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
