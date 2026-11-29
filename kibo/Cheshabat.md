# Cheshabat

JP チェシャバット · id `500181` · element Dark · tier 4 · race Fantasy, Spirit · role Support

> A Kibo that lives in dimly lit places. Cheshabat can stay aloft for a long time and move without a sound. When one notices another Kibo approaching, it first tries to scare it away. If that fails, it gets angry. The smile vanishes from its face, and it resorts to rougher measures, including attacking outright.

[← index](../README.md) · [Kibo Arena version](../arena/Cheshabat.md)

## Special Skill

### Tremor Sound Wave — Special Skill

id `50018101` · JP 激震の音波 · internal 汹涌音波 · element Dark

Releases a sound wave that deals Dark DMG to enemies and increases Dark allies' ATK. Also grants all allies 1 Dark Mark.

> Releases a sound wave that deals up to {0} of ATK as Dark DMG to enemies ahead. Increases Dark allies' ATK by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}, for 16s. Grants all allies 1 Dark Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 147.3% | 0.9% | 0.1% | 4.5% |
| 2 | 177.2% | 0.9% | 0.2% | 5.4% |
| 3 | 221.3% | 0.9% | 0.2% | 6.8% |
| 4 | 265.4% | 0.9% | 0.3% | 8.1% |
| 5 | 294.6% | 0.9% | 0.3% | 9% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500181001` | Damage | 【正式】专属1汹涌音波 持续攻击L | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#630\|2#0\|7#10000` | `1#760\|2#0\|7#10000` | `1#950\|2#0\|7#10000` | `1#1140\|2#0\|7#10000` | `1#1260\|2#0\|7#10000` |
| `500181002` | Damage | 【正式】专属1汹涌音波 收尾 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2580\|2#0\|7#10000` | `1#3100\|2#0\|7#10000` | `1#3870\|2#0\|7#10000` | `1#4640\|2#0\|7#10000` | `1#5160\|2#0\|7#10000` |
| `500181005` | Damage | 【正式】专属1汹涌音波 持续攻击R | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#630\|2#0\|7#10000` | `1#760\|2#0\|7#10000` | `1#950\|2#0\|7#10000` | `1#1140\|2#0\|7#10000` | `1#1260\|2#0\|7#10000` |
| `500181006` | Damage | 【正式】专属1汹涌音波 收尾第一击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2580\|2#0\|7#10000` | `1#3100\|2#0\|7#10000` | `1#3870\|2#0\|7#10000` | `1#4640\|2#0\|7#10000` | `1#5160\|2#0\|7#10000` |
| `500181014` | ChangeProperty | 暗属性加攻 | 16 s | combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1385\|2#450\|7#10000\|8#90` | `1#1731\|2#540\|7#10000\|8#90` | `1#2269\|2#680\|7#10000\|8#90` | `1#2769\|2#810\|7#10000\|8#90` | `1#3115\|2#900\|7#10000\|8#90` |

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

### Shadow Blast — Skill

id `509005` · JP 暗影爆破 · internal 暗影爆破 · element Dark

Fires 1 large shadow ball at enemies, dealing Dark DMG. Then creates a shadow vortex that draws in nearby enemies and deals Dark DMG.

> Fires 1 large shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit. Also creates a shadow vortex that pulls nearby enemies in, then explodes and deals {1} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 34.1% | 51.1% | 0% |
| 2 | 40.9% | 61.4% | 0% |
| 3 | 51.1% | 76.7% | 0% |
| 4 | 61.4% | 92% | 0% |
| 5 | 68.2% | 102.3% | 0% |

**Cooldown in battle:** 16 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50900803` | Damage | 【正式】巨暗球爆炸-击飞 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3410\|2#0\|3#0\|7#10000` | `1#4090\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#6820\|2#0\|3#0\|7#10000` |
| `50900804` | Damage | 【正式】巨暗球-吸引击飞 (5%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#7670\|2#0\|3#0\|7#10000` | `1#9200\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Cheshabat's Shadow — Co-op Attack

id `50018104` · JP チェシャバットの影 · internal 笑面蝠影 · element Dark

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
| `500181000` | Damage | 【正式】宠物笑面蝙合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Eerie Sound Wave — Mounted Skill

id `50018106` · JP 幽鳴の音波 · internal 幽鸣声波 · element Dark

Sweeps the area ahead with sound waves, dealing up to {0} of ATK as Dark DMG to enemies.

> Sweeps the area ahead with sound waves, dealing up to {0} of ATK as Dark DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 305.4% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500181013` | Damage | 【正式】坐骑采矿技能 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#30540\|2#0\|7#10000` |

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

id `50018103`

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
