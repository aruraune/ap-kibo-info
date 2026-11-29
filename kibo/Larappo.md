# Larappo

JP ララッポ · id `500820` · element Lightning · tier 3 · race Fantasy, Spirit · role Support

> Larappo is Larati's mature form. Soft down charged with Lightning covers its whole body, giving a faint tingle when touched. It looks like a tiny thundercloud drifting through the air. Larappo can change its size by absorbing moisture and lightning from the air. Moisture makes it swell into a ball, slowing its flight but making it steadier. When it discharges electricity, it shrinks slightly and speeds up, darting across the night sky like a flash of lightning.

[← index](../README.md) · [Kibo Arena version](../arena/Larappo.md)

## Special Skill

### Larappo's Seed — Special Skill

id `50082001` · JP ララッポの種 · internal 雷云种子 · element Lightning

Deals continuous Lightning DMG to enemies and increases their Lightning DMG Taken.

> Fires Larappo's seeds, which stick to enemies and deal {0} of ATK as Lightning DMG 1 time every 4s (max 5 triggers). Increases enemy Lightning DMG Taken by {1} for 16s. The increase rises by {2} per 100 of this Kibo's base ATK, up to {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 387.6% | 1.5% | 0.2% | 7.5% |
| 2 | 465.1% | 1.5% | 0.3% | 9% |
| 3 | 581.4% | 1.5% | 0.4% | 11.3% |
| 4 | 697.7% | 1.5% | 0.5% | 13.5% |
| 5 | 775.2% | 1.5% | 0.5% | 15% |

**Cooldown in battle:** 30 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500820001` | Damage | 【正式】专属-间歇雷劈伤害 (15%) | n/a | combineType Cover, elementType DamageElement | `1#38760\|2#0` | `1#46510\|2#0` | `1#58140\|2#0` | `1#69770\|2#0` | `1#77520\|2#0` |
| `500820008` | ChangeProperty | 【正式】降低雷抗 | 16 s | combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-2308\|2#-750\|7#10000\|8#-150` | `1#-2885\|2#-900\|7#10000\|8#-150` | `1#-3769\|2#-1130\|7#10000\|8#-150` | `1#-4615\|2#-1350\|7#10000\|8#-150` | `1#-5192\|2#-1500\|7#10000\|8#-150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### 3x Lightning Bolt — Skill

id `507042` · JP 3連落雷 · internal 滚滚落雷 · element Lightning

Calls down 3 lightning bolts in succession ahead, dealing Lightning DMG to enemies in range per 1 bolt.

> Calls down 3 lightning bolts in succession ahead, dealing up to {0} of ATK as Lightning DMG to enemies in range per 1 bolt.

| Lv | {0} |
|---|---|
| 1 | 52.4% |
| 2 | 63% |
| 3 | 78.6% |
| 4 | 94.4% |
| 5 | 104.8% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50704201` | Damage | 【正式】滚滚落雷-伤害 (15%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Electric Lightning Spear — Skill

id `507052` · JP 射電の雷槍 · internal 射电雷矛 · element Lightning

Throws 1 lightning spear at enemies. It deals Lightning DMG on hit and sticks in the ground. It then continuously releases Chain Lightning, dealing Lightning DMG to enemies in range and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's action.

> Throws 1 lightning spear at enemies. It deals up to {0} of ATK as Lightning DMG on hit and sticks in the ground. For 6s, releases Chain Lightning every 1s. Each 1 pulse deals {1} of ATK as Lightning DMG to enemies in range and inflicts 1 stack of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's action every 3s for 9s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 10.4% | 6.9% |
| 2 | 12.6% | 8.4% |
| 3 | 15.8% | 10.5% |
| 4 | 18.8% | 12.6% |
| 5 | 21% | 14.1% |

**Cooldown in battle:** 14 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50705201` | Damage | 【正式】拘束信标-下插伤害 (5%) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` |
| `50705204` | Damage | 【正式】拘束信标-闪电链伤害 (2%) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#230\|2#0\|3#0\|7#10000` | `1#280\|2#0\|3#0\|7#10000` | `1#350\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` | `1#470\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Larappo's Strike — Co-op Attack

id `50082004` · JP ララッポの打撃 · internal 雷云打击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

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
| `500820002` | Damage | 【正式】合击技能伤害 + 击破break条 | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Roaring Thunderbolt — Mounted Skill

id `50082007` · JP 落雷轟撃 · internal 落雷轰击 · element Lightning

Calls down lightning, dealing {0} of ATK as Lightning DMG to enemies.

> Calls down lightning, dealing {0} of ATK as Lightning DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 203.6% |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500820005` | Damage | 【正式】雷霆斩-伤害 (35%-雷属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20360\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

id `700305`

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

id `50082003`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge-Storing Core — Trait

id `5101516` · JP 蓄電する芯 · internal 蓄变电芯

After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

> After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510151602` | ChangeProperty | 全队电属性友军暴击伤害提高15% | 16 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#2200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Charge-Storing_Core.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
