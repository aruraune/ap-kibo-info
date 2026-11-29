# Titterbat

JP ニャバット · id `500180` · element Dark · tier 4 · race Fantasy, Spirit · role Support

> A short-tempered Kibo, highly sensitive to light and sound. Titterbat can hover for long periods. When one notices another Kibo approaching, it slips behind it and waits for its guard to drop before startling it with an eerie "smile."

[← index](../README.md) · [Kibo Arena version](../arena/Titterbat.md)

## Special Skill

### Deafening Sound Wave — Special Skill

id `50018001` · JP 喧騒の音波 · internal 喧哗音波 · element Dark

Releases a sound wave that deals Dark DMG to enemies and increases Dark allies' ATK. Also grants all allies 1 Dark Mark.

> Releases a sound wave that deals up to {0} of ATK as Dark DMG to enemies ahead. Increases Dark allies' ATK by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}, for 16s. Grants all allies 1 Dark Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 118.2% | 0.9% | 0.1% | 4.5% |
| 2 | 141.4% | 0.9% | 0.2% | 5.4% |
| 3 | 176.7% | 0.9% | 0.2% | 6.8% |
| 4 | 212.5% | 0.9% | 0.3% | 8.1% |
| 5 | 235.7% | 0.9% | 0.3% | 9% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500180000` | Damage | 【正式】专属1喧哗音波 持续攻击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1380\|2#0\|7#10000` | `1#1650\|2#0\|7#10000` | `1#2060\|2#0\|7#10000` | `1#2480\|2#0\|7#10000` | `1#2750\|2#0\|7#10000` |
| `500180001` | Damage | 【正式】专属1喧哗音波 收尾 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3540\|2#0\|7#10000` | `1#4240\|2#0\|7#10000` | `1#5310\|2#0\|7#10000` | `1#6370\|2#0\|7#10000` | `1#7070\|2#0\|7#10000` |
| `500180007` | ChangeProperty | 暗属性加攻 | 16 s | combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1385\|2#450\|7#10000\|8#90` | `1#1731\|2#540\|7#10000\|8#90` | `1#2269\|2#680\|7#10000\|8#90` | `1#2769\|2#810\|7#10000\|8#90` | `1#3115\|2#900\|7#10000\|8#90` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Ghostfire Orb — Skill

id `509017` · JP 幽火の玉 · internal 鬼火 · element Dark

Fires 2 Ghostfire Orbs at the enemy, dealing Dark DMG and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Fires 2 slow-moving Ghostfire Orbs at enemies, dealing {0} of ATK as Dark DMG on hit and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {1} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {2} of the inflicter's ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.4% | 2.2% | 4.4% |
| 2 | 5.2% | 2.6% | 5.2% |
| 3 | 6.6% | 3.3% | 6.6% |
| 4 | 7.8% | 3.9% | 7.9% |
| 5 | 8.8% | 4.4% | 8.7% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `509002144` | Damage | 【正式】鬼火-伤害 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#220\|2#0\|3#0\|7#10000` | `1#260\|2#0\|3#0\|7#10000` | `1#330\|2#0\|3#0\|7#10000` | `1#390\|2#0\|3#0\|7#10000` | `1#440\|2#0\|3#0\|7#10000` |
| `509002150` | Damage | 诅咒-(宠物)鬼火-伤害 终结伤害 (施法者的20%攻击力) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` |
| `509002151` | Damage | 诅咒-(宠物)鬼火-伤害 每跳伤害 (施法者的10%攻击力) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#220\|2#0\|3#0\|7#10000` | `1#260\|2#0\|3#0\|7#10000` | `1#330\|2#0\|3#0\|7#10000` | `1#390\|2#0\|3#0\|7#10000` | `1#440\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Shadow Might — Skill

id `509002` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701354` | Damage | 【正式】暗魂影爆阵-伤害 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Shadow of Titterbat — Co-op Attack

id `50018004` · JP ニャバットの影 · internal 嘻哈蝠影 · element Dark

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
| `500180002` | Damage | 【正式】宠物嘻哈蝙合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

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

id `50018003`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Acidic Fluids — Trait

id `5101319` · JP 強酸の体液 · internal 强酸体液

Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

> Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131902` | ChangeProperty | 每秒减少目标100%自身破韧值的韧性 | 10 s | maxCount -1, combineType Cover, frequency 1, attributeID BREAK_VALUE, calculateType Extra, elementType ChangePropertyElement | `1#-10000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Acidic_Fluids.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Innate factor pool: [Cheerleader III](../factors/Cheerleader_III.md) (`532085`)
- Innate factor pool: [Cooperative I](../factors/Cooperative_I.md) (`532074`)
- Innate factor pool: [Cooperative II](../factors/Cooperative_II.md) (`532075`)
- Innate factor pool: [Cooperative III](../factors/Cooperative_III.md) (`532076`)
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
