# Jadeion

JP ジェイディオン · id `500871` · element Ice · tier 8 · race Unique, Scale · role Support

> Jadeion lives in the deepest waters of icy seas and excels at ranged attacks and spellwork. It loves to explore the unknown and takes an interest in artifacts that have sunk into the deep. Wild Jadeion rarely come ashore.

[← index](../README.md) · [Kibo Arena version](../arena/Jadeion.md)

## Special Skill

### Frost Blossom Flurry — Special Skill

id `50087101` · JP 氷華乱舞 · internal 冰华乱舞 · element Ice

Rains ice pillars ahead, dealing Ice DMG to enemies in range and deploying an array of ice crystals. The crystals continuously fire beams of ice and explode, dealing further Ice DMG. Grants all allies 1 Ice Mark.

> Rains Ice Pillars ahead, dealing {0} of ATK as Ice DMG to enemies in the area. Then creates an array of 10 Ice Crystals. The crystals fire up to 13 icy beams in succession, dealing {1} of ATK as Ice DMG to enemies in a line. Afterward, detonates the ice trails left on the ground, dealing {2} of ATK as Ice DMG to enemies in a wide area. Grants all allies 1 Ice Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 285% | 131.6% | 855.1% |
| 2 | 342% | 157.9% | 1026.1% |
| 3 | 427.6% | 197.3% | 1282.7% |
| 4 | 513.1% | 236.8% | 1539.2% |
| 5 | 570.1% | 263.1% | 1710.2% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500871001` | Damage | 【正式】冰菱矩阵-冰系激光伤害 (X%-冰属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#13160\|7#10000` | `1#15790\|7#10000` | `1#19730\|7#10000` | `1#23680\|7#10000` | `1#26310\|7#10000` |
| `500871009` | Damage | 【正式】冰菱矩阵-起手冰矛范围伤害 (X%-冰属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#28500\|7#10000` | `1#34200\|7#10000` | `1#42760\|7#10000` | `1#51310\|7#10000` | `1#57010\|7#10000` |
| `500871010` | Damage | 【正式】冰菱矩阵-地面冰痕爆炸范围伤害 (X%-冰属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#85510\|7#10000` | `1#102610\|7#10000` | `1#128270\|7#10000` | `1#153920\|7#10000` | `1#171020\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### 3x Ice Pillar — Skill

id `503011` · JP 3連氷柱 · internal 冰锥 · element Ice

Fires multiple Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 ice pillars at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50302401` | Damage | 【正式】冰锥-伤害 (35%-冰属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Freeze Laser — Skill

id `503073` · JP 凍結レーザー · internal 冰冻光线 · element Ice

Fires a continuous, long beam at enemies, dealing Ice DMG on hit.

> Fires a continuous long beam at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 127.8% | 0% | 0% |
| 2 | 153.6% | 0% | 0% |
| 3 | 192% | 0% | 0% |
| 4 | 229.8% | 0% | 0% |
| 5 | 255.6% | 0% | 0% |

**Cooldown in battle:** 16 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50307301` | Damage | 【正式】冰激光-伤害 (35%-冰属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3200\|2#0\|3#0\|7#10000` | `1#3830\|2#0\|3#0\|7#10000` | `1#4260\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Polar Breath — Co-op Attack

id `50087103` · JP 極地の吐息 · internal 极地吐息 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires an icy beam at the target, dealing {0} of ATK as Ice DMG and heavy damage to the enemy's Posture Gauge.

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
| `500871000` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber 1, elementType DamageElement | `1#25110\|7#10000` | `1#35160\|7#10000` | `1#45200\|7#10000` | `1#55250\|7#10000` | `1#65290\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 50002207 — slot 401

id `50002207`

*No in-game name or description: the game has no player text for this skill.*

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-冰 — world skill: Swift Step

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

id `700306`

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

id `50087102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Might of the Frost King — Trait

id `5101643` · JP 極寒の王威 · internal 极寒王威

When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

> When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520201028` | ChangeProperty | 冰河诅咒-冰元素抗性下降 (冰元素抗性下降【5%+超限强度/100*2%】，持续16秒) | 16 s | combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-1467\|2#-270\|7#10000\|8#-50` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Might_of_the_Frost_King.md)

### Dragon Bloodline — Trait

id `5101201` · JP 竜族の血脈 · internal 龙族血脉

Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

> Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510120101` | ChangeProperty | 龙族血脉 (攻击与生命增加20%) | -0.001 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#470\|2#0` |
| `510120102` | ChangeProperty | 龙族血脉 (攻击与生命增加20%) | -0.001 s | maxCount -1, combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#470\|2#0` |
| `510120103` | ChangeProperty | 龙族血脉 (防御增加20%) | -0.001 s | maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#470\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Dragon_Bloodline.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Superconductor](../factors/Superconductor.md) (`536031`)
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
