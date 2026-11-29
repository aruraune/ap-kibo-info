# Owlnighter

JP ニィトール · id `500355` · element Dark · tier 4 · race Unique, Feather · role One Hit

> Owlnighter teaches young Nyahoo all kinds of skills and takes a share of their catch in return. Now and then, a Kibo of another species joins the class.

[← index](../README.md) · [Kibo Arena version](../arena/Owlnighter.md)

## Special Skill

### Shadow Knockdown — Special Skill

id `50035501` · JP 暗影の叩き落とし · internal 暗影下压 · element Dark

Attacks enemies for Dark DMG and increases their Dark DMG Taken.

> Pounces on and slams enemies 3 times. The first 2 hits deal up to {0} of ATK as Dark DMG. The last 1 deals {1} of ATK as Dark DMG. Also increases enemy Dark DMG Taken by {2} for 16s. The increase rises by {3} per 100 of this Kibo's base EX Power, up to {4}.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 757.6% | 820.9% | 1.5% | 0.4% | 7.5% |
| 2 | 909.2% | 985.1% | 1.5% | 0.5% | 9% |
| 3 | 1136.4% | 1231.2% | 1.5% | 0.7% | 11.3% |
| 4 | 1364% | 1477.4% | 1.5% | 0.8% | 13.5% |
| 5 | 1515.2% | 1641.5% | 1.5% | 0.9% | 15% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500355001` | Damage | 【正式】夜猫鸮 暗影下压 伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18940\|2#0\|7#10000` | `1#22730\|2#0\|7#10000` | `1#28410\|2#0\|7#10000` | `1#34100\|2#0\|7#10000` | `1#37880\|2#0\|7#10000` |
| `500355003` | Damage | 【正式】夜猫鸮 暗影下压 结尾追加 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#21050\|2#0\|7#10000` | `1#25260\|2#0\|7#10000` | `1#31570\|2#0\|7#10000` | `1#37880\|2#0\|7#10000` | `1#42090\|2#0\|7#10000` |
| `500355012` | ChangeProperty | 暗元素抗性下降 (暗元素抗性下降【超限强度20%+20】，持续16秒) | 16 s | combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-4000\|2#-750\|7#10000\|8#-150` | `1#-5000\|2#-900\|7#10000\|8#-150` | `1#-6533\|2#-1130\|7#10000\|8#-150` | `1#-8000\|2#-1350\|7#10000\|8#-150` | `1#-9000\|2#-1500\|7#10000\|8#-150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Dark Shot — Skill

id `509016` · JP ダークショット · internal 暗能射击 · element Dark

Summons an array of dark lasers above the enemy, dealing Dark DMG.

> Charges up, then summons an array of Dark Lasers above the target location and fires them straight down. On hitting the ground, deals {0} of ATK as Dark DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 85.2% | % | 0% |
| 2 | 102.3% | % | 0% |
| 3 | 127.8% | % | 0% |
| 4 | 153.4% | % | 0% |
| 5 | 170.4% | % | 0% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50901602` | Damage | 【正式】大轨道炮爆炸伤害 (20%攻击) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8520\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` | `1#12780\|2#0\|3#0\|7#10000` | `1#15340\|2#0\|3#0\|7#10000` | `1#17040\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Shadow Barrage — Skill

id `509001` · JP 暗影連射 · internal 暗影连射 · element Dark

Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701353` | Damage | 【正式】暗魂影-伤害 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Owlnighter's Charge — Co-op Attack

id `50035504` · JP ニィトールの突撃 · internal 夜鸮冲击 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
| `500355000` | Damage | 【正式】小暮鸮合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Shadow Dive — Mounted Skill

id `50035507` · JP シャドウダイブ · internal 影跃坠袭 · element Dark

Dismounts on activation. Leaps high and crashes down at the target location, dealing {0} of ATK as Dark DMG to enemies.

> Dismounts on activation. Leaps high and crashes down at the target location, dealing {0} of ATK as Dark DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 977.3% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500355010` | Damage | 【坐骑】夜猫鸮 暗影下压 伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#97730\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 暗-解密技能 — world skill: Attack

id `509101` · element Dark

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-暗 — world skill: Mining

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

id `700309`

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

id `50035503`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Rending Claws — Trait

id `5101204` · JP 引き裂きの爪 · internal 撕裂之爪

When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

> When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510120402` | Damage | 20%概率额外造成10%攻击力的无属性伤害 | n/a | combineType Cover, elementType DamageElement | `1#4600\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Rending_Claws.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Steady I](../factors/Steady_I.md) (`532062`)
- Innate factor pool: [Steady II](../factors/Steady_II.md) (`532063`)
- Innate factor pool: [Steady III](../factors/Steady_III.md) (`532064`)
- Innate factor pool: [Proactive I](../factors/Proactive_I.md) (`532059`)
- Innate factor pool: [Proactive II](../factors/Proactive_II.md) (`532060`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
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
