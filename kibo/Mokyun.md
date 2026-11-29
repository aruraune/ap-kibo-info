# Mokyun

JP モーキュン · id `500371` · element Wind · tier 3 · race Unique, Feather · role Support

> Mokyun is a balloon-shaped Kibo often seen in Fleece City as the mascot of the Ozzy Troupe. Its round, inflated body is hollow, so it floats naturally. Gentle and friendly, it has long lived alongside the sapient peoples.

[← index](../README.md) · [Kibo Arena version](../arena/Mokyun.md)

## Special Skill

### Mokyun's Express Delivery — Special Skill

id `50037101` · JP モーキュンの速達 · internal 摩空速运 · element Wind

Restores HP to all allies and increases their EX Power.

> Heals all allies for {0} of this Kibo's Max HP and increases their EX Power by {1} for 16s. The bonus rises by {2} per 100 of this Kibo's base EX Power, up to {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 4.2% | 1.5% | 0.4% | 7.5% |
| 2 | 5% | 1.5% | 0.5% | 9% |
| 3 | 6.3% | 1.5% | 0.7% | 11.3% |
| 4 | 7.5% | 1.5% | 0.8% | 13.5% |
| 5 | 8.4% | 1.5% | 0.9% | 15% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500371014` | ChangeProperty | 提高超限强度 | 16 s | combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement | `1#4000\|2#750\|7#10000\|8#150` | `1#5000\|2#900\|7#10000\|8#150` | `1#6533\|2#1130\|7#10000\|8#150` | `1#8000\|2#1350\|7#10000\|8#150` | `1#9000\|2#1500\|7#10000\|8#150` |
| `500371015` | Damage | 回血 | n/a | combineType Cover, elementType DamageElement | `1#420\|2#0\|7#10000` | `1#500\|2#0\|7#10000` | `1#630\|2#0\|7#10000` | `1#750\|2#0\|7#10000` | `1#840\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Wind Scattershot — Skill

id `504066` · JP 風弾の散弾 · internal 风弹散射 · element Wind

Fires 3 Wind Shots, dealing Wind DMG to enemies.

> Fires 3 Wind Shots forward, dealing {0} of ATK as Wind DMG per 1 shot to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.5% | 0% | 0% |
| 2 | 6.6% | 0% | 0% |
| 3 | 8.2% | 0% | 0% |
| 4 | 9.8% | 0% | 0% |
| 5 | 10.9% | 0% | 0% |

**Cooldown in battle:** 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50406601` | Damage | 【正式】风散弹-伤害 (70%-风属性) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#550\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#820\|2#0\|3#0\|7#10000` | `1#980\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Double Spiral Wind Shot — Skill

id `504062` · JP ダブル螺旋風弾 · internal 双旋风弹 · element Wind

Fires 2 spiraling wind shots, dealing Wind DMG to enemies. After every 4 uses, the 5th use fires 1 whirlwind shot to deal Wind DMG.

> Fires 2 Spiral Wind Shots at enemies, dealing up to {0} of ATK as Wind DMG over 3.5s. After every 4 uses of this skill, the 5th use fires 1 Whirlwind Shot that deals up to {1} of ATK as Wind DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 41.6% | 94.4% | 0% |
| 2 | 50.4% | 113.2% | 0% |
| 3 | 63.2% | 141.6% | 0% |
| 4 | 75.2% | 170% | 0% |
| 5 | 84% | 188.8% | 0% |

**Cooldown in battle:** 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50406204` | Damage | 【正式】旋风弹-伤害 (35%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` |
| `50406205` | Damage | 【正式】旋风弹-爆炸伤害 (17%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3540\|2#0\|3#0\|7#10000` | `1#4250\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Mokyun's Strike — Co-op Attack

id `50037103` · JP モーキュンの一撃 · internal 摩空一击 · element Wind

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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
| `500371004` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 风-解密技能 — world skill: Attack

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-风 — world skill: Mining

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

id `700303`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 摩空球-宠物大招瞬移 — helper (blink)

id `50037102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Wind Pressure — Trait

id `5101322` · JP 風圧 · internal 风压

After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

> After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510132202` | ChangeProperty | 自身及搭档获得风属性伤害提升小，持续8秒； | 8 s | maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#900\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Wind_Pressure.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Rational I](../factors/Rational_I.md) (`532089`)
- Innate factor pool: [Rational II](../factors/Rational_II.md) (`532090`)
- Innate factor pool: [Rational III](../factors/Rational_III.md) (`532091`)
- Innate factor pool: [Patient I](../factors/Patient_I.md) (`532098`)
- Innate factor pool: [Patient II](../factors/Patient_II.md) (`532099`)
- Innate factor pool: [Patient III](../factors/Patient_III.md) (`532100`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
