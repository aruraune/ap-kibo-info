# Moomo

JP モーモ · id `500244` · element Fire Attribute · tier 5 · race Unique, Beast · role Attack

> Straightforward and just, Moomo is small but never hesitates to rush over and put its own strength to use when another Kibo is in trouble.

[← index](../README.md) · [Kibo Arena version](../arena/Moomo.md)

## Special Skill

### Moomo's Charge — Special Skill

id `50024401` · JP モーモの突撃 · internal 焰哞冲击 · element Fire Attribute

Punches ahead for Fire DMG and increases this Kibo's and partner ATK.

> Charges up and punches forward, dealing up to {0} of ATK as Fire DMG to enemies. Also increases own and partner ATK by {1}. The bonus increases by {2} per 100 of this Kibo's base ATK, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 728% | 0.9% | 0.1% | 4.5% |
| 2 | 873.6% | 0.9% | 0.2% | 5.4% |
| 3 | 1092% | 0.9% | 0.2% | 6.8% |
| 4 | 1310.4% | 0.9% | 0.3% | 8.1% |
| 5 | 1456% | 0.9% | 0.3% | 9% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500244001` | Damage | 【正式】焰哞哞-专属1-烈焱冲拳 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#36400\|2#0\|7#10000` | `1#43680\|2#0\|7#10000` | `1#54600\|2#0\|7#10000` | `1#65520\|2#0\|7#10000` | `1#72800\|2#0\|7#10000` |
| `500244017` | ChangeProperty | 焰哞哞-专属1-哞哞拳-攻击力提升 (20%自身攻击力+10%) | 16 s | combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#1385\|2#450\|7#10000\|8#90` | `1#1731\|2#540\|7#10000\|8#90` | `1#2269\|2#680\|7#10000\|8#90` | `1#2769\|2#810\|7#10000\|8#90` | `1#3115\|2#900\|7#10000\|8#90` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Meteorfall — Skill

id `501014` · JP メテオフォール · internal 陨石坠落 · element Fire Attribute

Summons 1 meteor overhead and drops it on the enemy, dealing Fire DMG.

> Summons 1 meteor overhead and drops it on the enemy, dealing {0} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50101401` | Damage | 【正式】浮游炮-火属性浮游炮子弹-伤害 (17%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |
| `50101402` | Damage | 【正式】陨石-爆炸伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Flame Explosion — Skill

id `501011` · JP 火炎爆発 · internal 火焰爆发 · element Fire Attribute

Releases 1 rapidly expanding flame shockwave around itself, dealing Fire DMG.

> Releases 1 rapidly expanding shockwave of fire around self, dealing up to {0} of ATK as Fire DMG to enemies hit.

| Lv | {0} |
|---|---|
| 1 | 21.9% |
| 2 | 26.1% |
| 3 | 32.7% |
| 4 | 39.3% |
| 5 | 43.8% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50101103` | Damage | 【正式】炎爆冲击-伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Moomo's Gore — Co-op Attack

id `50024404` · JP モーモの角突き · internal 哞哞顶 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500244000` | Damage | 【正式】宠物焰哞哞合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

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

id `50024403`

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

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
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
