# Snowmy

JP スノウミー · id `500080` · element Ice · tier 6 · race Fantasy, Spirit · role One Hit

> Dense tufts of fur on Snowmy's cheeks are coated in icicles, so at first glance they look like soft-serve ice cream ears. Its real ears are the two on top of its head.

[← index](../README.md) · [Kibo Arena version](../arena/Snowmy.md)

## Special Skill

### Curse of Snow — Special Skill

id `50008003` · JP 雪の呪い · internal 雪咒 · element Ice

Increases Ice allies' Break Efficiency, then repeatedly deals Ice DMG to enemies. Also grants all allies 1 Ice Mark.

> Grants Ice allies "Break Efficiency Up (S)", increasing Break Efficiency by {0} for 16s. Then rains 4 Ice Spears down on enemies, dealing {1} of ATK as Ice DMG per 1 hit. Also grants all allies 1 Ice Mark.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 12.5% | 101% |
| 2 | 12.5% | 121.2% |
| 3 | 12.5% | 151.5% |
| 4 | 12.5% | 181.8% |
| 5 | 12.5% | 202% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500080001` | Damage | 专属2-伤害 (高击飞) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10100\|2#0\|7#10000` | `1#12120\|2#0\|7#10000` | `1#15150\|2#0\|7#10000` | `1#18180\|2#0\|7#10000` | `1#20200\|2#0\|7#10000` |
| `500080002` | ChangeProperty | 专属2-冰抗下降 (20) | 20 s | combineType Cover, combineNumber -1, frequency 1, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#3500\|2#0\|7#10000` | `1#4200\|2#0\|7#10000` | `1#5250\|2#0\|7#10000` | `1#6300\|2#0\|7#10000` | `1#7000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Snowball Barrage — Skill

id `503031` · JP 雪玉連発 · internal 雪球连发 · element Ice

Fires 3 snowballs at enemies, dealing Ice DMG on hit.

> Fires 3 snowballs at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.8% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.4% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50303101` | Damage | 【正式】雪球-伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1640\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2190\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Giant Snowball — Skill

id `503042` · JP 大雪玉 · internal 大雪球 · element Ice

Launches 1 Giant Snowball at the enemy. It rolls straight along the ground and grows larger, dealing Ice DMG to enemies in the area on impact.

> Fires 1 large snowball at enemies. It grows as it rolls straight ahead. On hit, deals up to {0} of ATK as Ice DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 42% | 0% | 0% |
| 2 | 50.3% | 0% | 0% |
| 3 | 62.9% | 0% | 0% |
| 4 | 75.5% | 0% | 0% |
| 5 | 83.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50304201` | Damage | 【正式】大雪球 弱引爆伤害 (15%) | n/a | combineType Cover, elementType DamageElement | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `50304202` | Damage | 【正式】大雪球 强 引爆伤害 (25%) | n/a | combineType Cover, elementType DamageElement | `1#4200\|2#0\|3#0\|7#10000` | `1#5030\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7550\|2#0\|3#0\|7#10000` | `1#8390\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Snowmy's Thrust — Co-op Attack

id `50008004` · JP スノウミーの刺撃 · internal 绒耳刺击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires an Ice Pillar at enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauges.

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
| `500080004` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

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

id `50008001`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Clever and Cute — Trait

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510151401` | ChangeProperty | 幻灵 (登场时，攻击提升30%，持续5秒。) | 16 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#1400\|2#0` |
| `510151402` | ChangeProperty | 幻灵 (登场时，破韧提升30%，持续5秒。) | 16 s | maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Clever_and_Cute.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unrivaled Strength](../factors/Unrivaled_Strength.md) (`536027`)
- Recommended: [Valiant I](../factors/Valiant_I.md) (`533052`)
- Recommended: [Valiant II](../factors/Valiant_II.md) (`533053`)
- Recommended: [Valiant III](../factors/Valiant_III.md) (`533054`)
- Recommended: [Indomitable I](../factors/Indomitable_I_533055.md) (`533055`)
- Recommended: [Indomitable II](../factors/Indomitable_II_533056.md) (`533056`)
- Recommended: [Indomitable III](../factors/Indomitable_III_533057.md) (`533057`)
- Recommended: [Stubborn I](../factors/Stubborn_I.md) (`533091`)
- Recommended: [Stubborn II](../factors/Stubborn_II.md) (`533092`)
- Recommended: [Stubborn III](../factors/Stubborn_III.md) (`533093`)
- Recommended: [Belligerent I](../factors/Belligerent_I.md) (`533094`)
- Recommended: [Belligerent II](../factors/Belligerent_II.md) (`533095`)
- Recommended: [Belligerent III](../factors/Belligerent_III.md) (`533096`)
