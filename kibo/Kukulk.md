# Kukulk

JP クックルク · id `500306` · element Wind, Water Attribute · tier 6 · race Unique, Feather · role Attack

Variant name: Variant Kukulk

> Kukulk has grown much taller and heavier, and its gaze is sharper, too. Growing up has given it more to worry about. Even its call has changed to a cool "Coo," as if reflecting its newfound maturity.

[← index](../README.md) · [Kibo Arena version](../arena/Kukulk.md)

## Special Skill

### Whirlwind Flurry — Special Skill

id `50030601` · JP 旋風乱舞 · internal 与风共舞 · element Wind

Continuously pulls in enemies, dealing Wind DMG. On hit, gains "Wind Dance". "Wind Dance": Increases ATK.

> Creates a storm that continually draws enemies in, dealing up to {0} of ATK as Wind DMG to enemies in the area. Gains "Wind Dance" on hit. When the storm ends, deals an additional hit of up to {1} of ATK as Wind DMG to enemies in the area. "Wind Dance": Increases ATK by {2} per 1 stack. Lasts 16s, max 15 stacks.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1363.6% | 340.4% | 1.2% |
| 2 | 1635.2% | 408.8% | 1.2% |
| 3 | 2044% | 510.8% | 1.2% |
| 4 | 2452.8% | 613.2% | 1.2% |
| 5 | 2724.4% | 681.2% | 1.2% |

**Cooldown in battle:** 30 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500306001` | Damage | 【正式】库库 专属1-玩风 持续伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4870\|2#0\|7#10000` | `1#5840\|2#0\|7#10000` | `1#7300\|2#0\|7#10000` | `1#8760\|2#0\|7#10000` | `1#9730\|2#0\|7#10000` |
| `500306003` | Damage | 【正式】库库 专属1-玩风 爆发 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8510\|2#0\|7#10000` | `1#10220\|2#0\|7#10000` | `1#12770\|2#0\|7#10000` | `1#15330\|2#0\|7#10000` | `1#17030\|2#0\|7#10000` |
| `500306010` | ChangeProperty | 命中加攻 | 16 s | combineType Overlying, combineNumber 15, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Whirlwind Array — Skill

id `504033` · JP 旋風陣列 · internal 旋风阵列 · element Wind

Summons 4 orbiting tornadoes that merge into a large tornado at the end, dealing Wind DMG to enemies.

> Summons 4 tornadoes that circle the enemy. Each tornado deals up to {0} of ATK as Wind DMG every 1s, lasting 1s. They then merge into a large tornado that deals up to {1} of ATK as Wind DMG every 1s, lasting 3.2s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 12.2% | 73.6% | 0% |
| 2 | 14.7% | 88% | 0% |
| 3 | 18.4% | 110.4% | 0% |
| 4 | 22% | 132% | 0% |
| 5 | 24.5% | 147.2% | 0% |

**Cooldown in battle:** 26 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50403301` | Damage | 【正式】风神之眼-小龙卷伤害 (5%攻击) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1220\|2#0\|3#0\|7#10000` | `1#1470\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` | `1#2200\|2#0\|3#0\|7#10000` | `1#2450\|2#0\|3#0\|7#10000` |
| `50403302` | Damage | 【正式】风神之眼-大龙卷伤害 (5%攻击) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#920\|2#0\|3#0\|7#10000` | `1#1100\|2#0\|3#0\|7#10000` | `1#1380\|2#0\|3#0\|7#10000` | `1#1650\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Water Shot Volley — Skill

id `502011` · JP 連射水弾 · internal 连射水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50201101` | Damage | 【正式】水弹L1-水弹伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Blazing Tail Strike — Co-op Attack

id `50030604` · JP 烈尾撃 · internal 烈尾击 · element Wind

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
| `500306000` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Whirlwind Pull — Mounted Skill

id `50030607` · JP 旋風牽引 · internal 坐骑技能 · element Wind

Dismounts on activation. Gathers a whirlwind that pulls in nearby enemies for 2.2s and deals up to {0} of ATK as Wind DMG.

> Dismounts on activation. Gathers a whirlwind that pulls in nearby enemies for 2.2s and deals up to {0} of ATK as Wind DMG.

| Lv | {0} |
|---|---|
| 1 | 976.8% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500306011` | Damage | 【正式】坐骑技能 持续伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8880\|2#0\|7#10000` |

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

### Water - Puzzle Skill — slot 507

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

### 关卡-沟通-水 — slot 508

id `700102`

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

id `50030603`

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

### Steel Tail — Trait

id `5101206` · JP 鋼の尾 · internal 钢尾

Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

> Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

[other Kibo with this trait](../traits/Steel_Tail.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Majesty](../factors/Majesty.md) (`536029`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
