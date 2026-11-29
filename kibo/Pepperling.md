# Pepperling

JP カラベッコ · id `500817` · element Fire Attribute · tier 3 · race Unique, Feather · role Support

> Pepperling is the young form of Pepperbird. It loves burrowing in the soil and is fairly mild-mannered. If angered, it sometimes rams others, but it can't do any serious harm. The vegetable growing on its head is edible and said to be popular for its moderate kick. For that reason, Pepperling has its leaves plucked much more often than Pepperbird.

[← index](../README.md) · [Kibo Arena version](../arena/Pepperling.md)

## Special Skill

### It's Getting Hot — Special Skill

id `50081701` · JP 熱くなってきた · internal 太燃了 · element Fire Attribute

Deals Fire DMG to enemies and increases their Fire DMG Taken.

> Flies up and dives toward enemies, crashing into the ground. Deals {0} of ATK as Fire DMG on hit and increases enemy Fire DMG Taken by {1} for 16s. The increase rises by {2} per 100 of own base EX Power, up to {3}. Then skims along the ground and breathes fire, dealing up to {4} of ATK as Fire DMG to nearby enemies.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 148% | 1.5% | 0.4% | 7.5% | 591.9% |
| 2 | 177.6% | 1.5% | 0.5% | 9% | 710.4% |
| 3 | 222% | 1.5% | 0.7% | 11.3% | 888% |
| 4 | 266.4% | 1.5% | 0.8% | 13.5% | 1065.6% |
| 5 | 296% | 1.5% | 0.9% | 15% | 1183.8% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500817000` | Damage | 【正式】大招伤害-砸地 | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#14800\|2#0` | `1#17760\|2#0` | `1#22200\|2#0` | `1#26640\|2#0` | `1#29600\|2#0` |
| `500817003` | Damage | 【正式】大招伤害-补充 | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#19730\|2#0` | `1#23680\|2#0` | `1#29600\|2#0` | `1#35520\|2#0` | `1#39460\|2#0` |
| `500817005` | ChangeProperty | 火元素抗性下降1  (火元素抗性下降【超限强度的20%+10%】，持续16秒) | 16 s | combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-4000\|2#-750\|7#10000\|8#-150` | `1#-5000\|2#-900\|7#10000\|8#-150` | `1#-6533\|2#-1130\|7#10000\|8#-150` | `1#-8000\|2#-1350\|7#10000\|8#-150` | `1#-9000\|2#-1500\|7#10000\|8#-150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Floating Fireball — Skill

id `501051` · JP 火球浮遊 · internal 浮游火球 · element Fire Attribute

Launches 2 small Fireballs into the air and sends them toward enemies, dealing Fire DMG.

> Fires 2 small Fireballs into the air and sends them toward enemies, dealing {0} of ATK as Fire DMG per 1 Fireball.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 10.9% | 0% | 0% |
| 2 | 13.1% | 0% | 0% |
| 3 | 16.4% | 0% | 0% |
| 4 | 19.7% | 0% | 0% |
| 5 | 21.9% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50105101` | Damage | 【正式】浮游炮小火球-伤害 (35%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1640\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2190\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Meteor Smash — Skill

id `501065` · JP メテオスマッシュ · internal 陨石坠落 · element Fire Attribute

Summons 1 meteor overhead and drops it on the enemy, dealing Fire DMG.

> Summons 1 meteor overhead and drops it on the enemy, dealing {0} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50106501` | Damage | 【正式】浮游炮陨石-爆炸伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Pepperling's Charge — Co-op Attack

id `50081703` · JP カラベッコの突進 · internal 椒椒冲撞 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies ahead, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauges.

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
| `500817002` | Damage | 【正式】宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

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

### Trait — slot 603

id `5102048` · JP 特性 · internal 部署支援-技能

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 椒鸡-宠物大招瞬移 — helper (blink)

id `50081702`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge Sigil — Trait

id `5101502` · JP チャージの紋様 · internal 聚能花纹

Gaining a Mark restores 1 Energy to this Kibo.

> Gaining a Mark restores 1 Energy to this Kibo.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510150202` | Sp | 回复5点能量 | n/a | maxCount -1, combineType Cover, combineNumber -1, exitBattleClear True, elementType SpElement | `1#1\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Charge_Sigil.md)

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
- Innate factor pool: [Fierce I](../factors/Fierce_I.md) (`532050`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
