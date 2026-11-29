# Kaea

JP カエア · id `500752` · element Water Attribute · tier 5 · race Unique, Beast · role Support

> Kaea was born on a farm outside Fleece. While still little, Kaea was taken in by the former director of Carnon Sanatorium, who placed the young Kibo in Anais's care. Over time, Kaea grew into a dependable Star Link companion, helping Anais treat patients and ease their families' worries. Anais made the medical bag Kaea carries, and whenever Anais needs help, Kaea is the first to rush to her side. Sometimes Anais feels that Kaea protects her just as much as she protects Kaea.

[← index](../README.md) · [Kibo Arena version](../arena/Kaea.md)

## Special Skill

### Rainbow Rain — Special Skill

id `50075201` · JP 虹の雨 · internal 彩虹之雨 · element Water Attribute

Summons a field that increases DEF and Healing Received for allies inside.

> Summons a field for 10s. Increases the DEF of allies inside by {0}, plus {1} for every 100 base DEF this Kibo has, up to {2}. Also grants allies inside "Healing Received Up (S)", increasing Healing Received by {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 3.6% | 1.8% | 18% | 4% |
| 2 | 3.6% | 2.3% | 21.6% | 4% |
| 3 | 3.6% | 2.9% | 27% | 4% |
| 4 | 3.6% | 3.6% | 32.4% | 4% |
| 5 | 3.6% | 4.1% | 36% | 4% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500752006` | ChangeProperty | 盖娅-受到治疗增益1 (受到治疗效果提升【10%】，持续4秒) | 4 s | combineType Block, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement | `1#29250\|2#2700\|7#10000\|8#360` | `` | `` | `` | `` |
| `500752008` | ChangeProperty | 盖娅-物理防御增益1 (物理防御提升释放者的【20%】，持续2秒) | 3 s | combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#18000\|2#1800\|7#10000\|8#360` | `1#22500\|2#2160\|7#10000\|8#360` | `1#29250\|2#2700\|7#10000\|8#360` | `1#36000\|2#3240\|7#10000\|8#360` | `1#40500\|2#3600\|7#10000\|8#360` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Water Shot Launch — Skill

id `502013` · JP 水弾発射 · internal 弹射水弹 · element Water Attribute

Fires a large bouncing Water Orb at enemies. It splashes and rebounds on hitting the ground, dealing Water DMG.

> Fires 1 large bouncing water ball at enemies, dealing {0} of ATK as Water DMG. Every time it hits the ground, it splashes and bounces, dealing {1} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17% | 68.2% | 0% |
| 2 | 20.4% | 81.8% | 0% |
| 3 | 25.6% | 102.3% | 0% |
| 4 | 30.7% | 122.7% | 0% |
| 5 | 34.1% | 136.3% | 0% |

**Cooldown in battle:** 17 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50201301` | Damage | 【正式】水弹L3-水爆弹伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1700\|2#0\|3#0\|7#10000` | `1#2040\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50201302` | Damage | 【正式】水弹L3-波浪伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6820\|2#0\|3#0\|7#10000` | `1#8180\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` | `1#12270\|2#0\|3#0\|7#10000` | `1#13630\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Healing Bubble — Skill

id `502112` · JP 治癒バブル · internal 治愈泡泡 · element Water Attribute

Fires healing bubbles at allies, restoring their HP.

> Fires 1 Healing Bubble at an ally, restoring HP equal to {0} of this Kibo's Max HP.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 2.1% | 0% | 0% |
| 2 | 2.5% | 0% | 0% |
| 3 | 3.2% | 0% | 0% |
| 4 | 3.8% | 0% | 0% |
| 5 | 4.2% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50211201` | Damage | 【正式】治疗水泡L2-泡泡治疗 (10% 生命值上限) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#210\|2#0\|3#0\|7#10000` | `1#250\|2#0\|3#0\|7#10000` | `1#320\|2#0\|3#0\|7#10000` | `1#380\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Kaea's Charge — Co-op Attack

id `50075203` · JP カエアの突進 · internal 盖娅冲撞 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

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
| `500752001` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Blessing of Tidal Rain — Mounted Skill

id `50075205` · JP 潮雨の祝福 · internal 盖娅-坐骑技能 · element Water Attribute

Dismounts on activation and flies up into the sky to rain down a blessing. Increases DEF by {0} and Healing Received by {1} for allies in the area. Adds {2} to the bonuses for every 1000 base Max HP this Kibo has, up to {3}, for 10s.

> Dismounts on activation and flies up into the sky to rain down a blessing. Increases DEF by {0} and Healing Received by {1} for allies in the area. Adds {2} to the bonuses for every 1000 base Max HP this Kibo has, up to {3}, for 10s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 3.6% | 3.6% | 0.7% | 27% |

**Cooldown in battle:** 30 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500752016` | ChangeProperty | 盖娅-受到治疗增益1 (受到治疗效果提升【10%】，持续4秒) | 4 s | combineType Block, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement | `1#669\|2#2700\|7#10000\|8#360` |
| `500752017` | ChangeProperty | 坐骑盖娅-物理防御增益1 (物理防御提升释放者的【20%】，持续4秒) | 4 s | combineType Block, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#669\|2#2700\|7#10000\|8#360` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### Water - Puzzle Skill — world skill: Attack

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

id `700302`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 盖娅-宠物大招瞬移 — helper (blink)

id `50075202`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Water Spray — Trait

id `5101308` · JP 飛び散る水しぶき · internal 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130802` | ChangeProperty | 全队水属性伤害提高2%，最高提高20% | -0.001 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#290\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Water_Spray.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
