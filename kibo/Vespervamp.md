# Vespervamp

JP ナイトフォール · id `500360` · element Dark, Wind · tier 6 · race Fantasy, Spirit · role Attack

Variant name: Variant Vespervamp

> A mysterious nightmare deep in the Mist-Veiled Forest, said to hide by day and emerge at night. Like the thick mist that blankets the night, it lets no one make out its true nature.

[← index](../README.md) · [Kibo Arena version](../arena/Vespervamp.md)

## Special Skill

### Shadow Claw Strike — Special Skill

id `50036001` · JP 暗影の爪撃 · internal 暗影爪袭 · element Dark

Increases this Kibo's CRIT Rate and that of its Dark partner. Then repeatedly attacks enemies for Dark DMG and restores this Kibo's HP. Also inflicts "Laceration" on enemies. "Laceration": Deals Non-elemental DMG to the target every 1s.

> Increases own CRIT Rate and that of its Dark partner by {0} for 16s. The bonus rises by {1} per 100 of this Kibo's base ATK, up to {2}. Claws enemies for up to {3} of ATK as Dark DMG, then dives from the air for up to {4} of ATK as Dark DMG. The dive inflicts "Laceration" on hit. Also restores own HP equal to {5} of ATK. "Laceration": Deals Non-elemental DMG equal to {6} of the source Kibo's ATK every 1s (max 3 stacks, lasts 30s).

| Lv | {0} | {1} | {2} | {3} | {4} | {5} | {6} |
|---|---|---|---|---|---|---|---|
| 1 | 1.5% | 0.2% | 7.5% | 501.6% | 501.6% | 100% | 2% |
| 2 | 1.5% | 0.3% | 9% | 601.8% | 602% | 100% | 2% |
| 3 | 1.5% | 0.4% | 11.3% | 752.4% | 752.4% | 100% | 2% |
| 4 | 1.5% | 0.5% | 13.5% | 903% | 902.8% | 100% | 2% |
| 5 | 1.5% | 0.5% | 15% | 1003.2% | 1003.2% | 100% | 2% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500360001` | Damage | 蝙蝠-快速三连抓-爪击1(宠物） (15、击退2) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8360\|2#0\|7#10000` | `1#10030\|2#0\|7#10000` | `1#12540\|2#0\|7#10000` | `1#15050\|2#0\|7#10000` | `1#16720\|2#0\|7#10000` |
| `500360004` | Damage | 快速三连抓-砸地 (15、击飞3) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12540\|2#0\|7#10000` | `1#15050\|2#0\|7#10000` | `1#18810\|2#0\|7#10000` | `1#22570\|2#0\|7#10000` | `1#25080\|2#0\|7#10000` |
| `500360303` | Damage | 【正式】流血伤害 | n/a | combineType Cover, elementType DamageElement | `1#4920\|2#0\|7#10000` | `1#5910\|2#0\|7#10000` | `1#7380\|2#0\|7#10000` | `1#8860\|2#0\|7#10000` | `1#9850\|2#0\|7#10000` |
| `500360329` | Damage | 蝙蝠-吸血 (吸血) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10000` | `1#10000` | `1#10000` | `1#10000` | `1#10000` |
| `500360330` | ChangeProperty | 专属暴击率增加 (暴击率增加) | 16 s | combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#2308\|2#750\|7#10000\|8#150` | `1#2885\|2#900\|7#10000\|8#150` | `1#3769\|2#1130\|7#10000\|8#150` | `1#4615\|2#1350\|7#10000\|8#150` | `1#5192\|2#1500\|7#10000\|8#150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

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

### Wind Pillar Barrage — Skill

id `504053` · JP 風柱連発 · internal 多重风柱 · element Wind

Conjures successive cyclones, then summons 1 Wind Pillar to deal Wind DMG to enemies.

> Summons cyclones at the target location in succession. Per 1 cyclone, deals {0} of ATK as Wind DMG to enemies 1 time. Finally summons 1 Wind Pillar that continuously deals up to {1} of ATK as Wind DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.7% | 23.5% | 0% |
| 2 | 5.7% | 28.5% | 0% |
| 3 | 7.1% | 35.5% | 0% |
| 4 | 8.5% | 42.5% | 0% |
| 5 | 9.5% | 47.5% | 0% |

**Cooldown in battle:** 17 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50405301` | Damage | 【正式】气旋-伤害 (17%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#470\|2#0\|3#0\|7#10000` | `1#570\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` | `1#850\|2#0\|3#0\|7#10000` | `1#950\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Vespervamp Strike — Co-op Attack

id `50036003` · JP ナイトフォールの打撃 · internal 怯影打击 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500360005` | Damage | 【正式】怯影之翼合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Niybat's Raging Tide — Mounted Skill

id `50036007` · JP ニィバットの狂潮 · internal 夜蝠狂潮 · element Dark

Frenzies and summons a flock of bats to attack nearby enemies, dealing up to {0} of ATK as Dark DMG.

> Frenzies and summons a flock of bats to attack nearby enemies, dealing up to {0} of ATK as Dark DMG.

| Lv | {0} |
|---|---|
| 1 | 1525.2% |

**Cooldown in battle:** 30 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500360324` | Damage | 【正式】坐骑技能 - 伤害 (15、击退2) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2460\|2#0\|7#10000` |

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

### 风-解密技能 — slot 507

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-风 — slot 508

id `700103`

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

id `50036002` · element Dark

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Wild Bite — Trait

id `5101210` · JP 野性の咬撃 · internal 野性撕咬

Grants this Kibo 7% Lifesteal.

> Grants this Kibo 7% Lifesteal.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510121001` | ChangeProperty | 吸血牙 (自身吸血增加15%) | -0.001 s | maxCount -1, combineType Cover, attributeID LEECH, calculateType Extra, elementType ChangePropertyElement | `1#700\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Wild_Bite.md)

### Shadow Dance — Trait

id `5101615` · JP 影舞 · internal 影舞

When attacking an enemy affected by "Laceration", increases this Kibo's CRIT DMG by 22%.

> When attacking an enemy affected by "Laceration", increases this Kibo's CRIT DMG by 22%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510161502` | ? | (no config asset) |  |  | `1#2200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Shadow_Dance.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lying in Wait](../factors/Lying_in_Wait.md) (`536019`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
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
