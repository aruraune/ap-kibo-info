# Frogremi

JP フログレーミ · id `500370` · element Wind, Lightning · tier 4 · race Unique, Molt · role Support

> Frogremi are brimming with confidence. They control the sound waves around them to create a powerful zone where no other sound can drown them out. That's how they make sure everyone knows they've arrived!

[← index](../README.md) · [Kibo Arena version](../arena/Frogremi.md)

## Special Skill

### Tempest Register — Special Skill

id `50037001` · JP 暴風の音域 · internal 风暴音域 · element Wind

Continuously restores HP to all allies and restores Energy to Wind allies. Also grants all allies 1 Wind Mark.

> Plays music for 5s, restoring HP to all allies equal to {0} of this Kibo's Max HP every 1s and restoring {1} Energy to Wind allies. When the music ends, restores additional HP to all allies equal to {2} of this Kibo's Max HP. Also grants all allies 1 Wind Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 0.2% | 0.8% | 0.5% |
| 2 | 0.3% | 1% | 0.6% |
| 3 | 0.3% | 1.2% | 0.7% |
| 4 | 0.4% | 1.4% | 0.9% |
| 5 | 0.5% | 1.6% | 1% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500370000` | Sp | 【正式】专属1-增加能量 | n/a | combineType Cover, combineNumber 1, elementType SpElement | `1#8000\|2#0\|7#10000` | `1#1000\|2#0\|7#10000` | `1#12000\|2#0\|7#10000` | `1#14000\|2#0\|7#10000` | `1#16000\|2#0\|7#10000` |
| `500370017` | Damage | 【正式】专属-恢复 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20\|2#0\|7#10000` | `1#30\|2#0\|7#10000` | `1#30\|2#0\|7#10000` | `1#40\|2#0\|7#10000` | `1#50\|2#0\|7#10000` |
| `500370018` | Damage | 【正式】专属-恢复-最终 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#50\|2#0\|7#10000` | `1#60\|2#0\|7#10000` | `1#70\|2#0\|7#10000` | `1#90\|2#0\|7#10000` | `1#100\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Whirlwind Barrage — Skill

id `504032` · JP 旋風連射 · internal 旋风连射 · element Wind

Summons 3 tornadoes that circle around self, dealing Wind DMG to enemies.

> Summons 3 tornadoes that orbit enemies, dealing up to {0} of ATK as Wind DMG over 4.8s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 84.8% | 0% | 0% |
| 2 | 102.4% | 0% | 0% |
| 3 | 128% | 0% | 0% |
| 4 | 153.6% | 0% | 0% |
| 5 | 171.2% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50403201` | Damage | 【正式】三龙卷-伤害 (17%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#800\|2#0\|3#0\|7#10000` | `1#960\|2#0\|3#0\|7#10000` | `1#1070\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Summon Lightning — Skill

id `507041` · JP 召雷 · internal 落雷 · element Lightning

Calls down lightning, dealing Lightning DMG to enemies in range.

> Calls down lightning at the target location, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} |
|---|---|
| 1 | 21.8% |
| 2 | 26.2% |
| 3 | 32.8% |
| 4 | 39.4% |
| 5 | 43.8% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50704101` | Damage | 【正式】落雷-伤害 (8%) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1640\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2190\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Frogremi's Leap — Co-op Attack

id `50037003` · JP フログレーミの跳躍 · internal 音霸跃 · element Lightning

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
| `500370003` | Damage | 【正式】合击伤害 (挥砍) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Peaceful Companion — Mounted Skill

id `50037005` · JP 穏やかな同行 · internal 音霸蛙-坐骑技能 · element Wind

Passive: Enemies in the field do not initiate attacks against you while you are mounted.

> Passive: Enemies in the field do not initiate attacks against you while you are mounted.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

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

### 雷-解密技能 — slot 507

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-雷 — slot 508

id `700105`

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

id `50037002`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Performer — Trait

id `5101313` · JP 演奏家 · internal 演奏家

After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

> After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131302` | ChangeProperty | 友方单位附加攻击力上升10% | 24 s | maxCount -1, combineType Coexist, combineNumber 2, attributeID ATK, calculateType Percentage, checkType Away, exitBattleClear True, elementType ChangePropertyElement | `1#200\|2#0` |
| `510131303` | ? | (no config asset) |  |  | `1#-1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Performer.md)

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
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
