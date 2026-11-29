# Broken-Fang King-Raga

JP 断牙キングラーガ · id `500613` · element Lightning, Earth · tier 0 · race Unique, Beast · role 

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md) · [Kibo Arena version](../arena/Broken-Fang_King-Raga.md)

## Special Skill

### Boar King's Rush — Special Skill

id `50023101` · JP 猪王の猛進撃 · internal 霸主奔袭 · element Lightning

Keeps charging forward and attacking enemies, dealing Lightning DMG. Also increases Lightning DMG dealt by all allies.

> Fires 1 lightning strike ahead, dealing {0} of ATK as Lightning DMG. Then charges forward wreathed in lightning, dealing up to {1} of ATK as Lightning DMG. Also increases Lightning DMG dealt by all allies by {2} for 16s. The increase rises by {3} per 100 of this Kibo's base EX Power, up to {4}.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 232% | 1160% | 2.1% | 0.6% | 10.5% |
| 2 | 278.3% | 1391.5% | 2.1% | 0.7% | 12.6% |
| 3 | 347.9% | 1739.5% | 2.1% | 0.9% | 15.8% |
| 4 | 417.5% | 2087.5% | 2.1% | 1.1% | 18.9% |
| 5 | 463.9% | 2319.5% | 2.1% | 1.3% | 21% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500231001` | Damage | 500231001 (专属) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#23200\|2#0\|7#10000` | `1#27830\|2#0\|7#10000` | `1#34790\|2#0\|7#10000` | `1#41750\|2#0\|7#10000` | `1#46390\|2#0\|7#10000` |
| `500231012` | ChangeProperty | 【正式】专属1-雷伤提高（超限） | 16 s | combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#5600\|2#1050\|7#10000\|8#210` | `1#7000\|2#1260\|7#10000\|8#210` | `1#9133\|2#1580\|7#10000\|8#210` | `1#11200\|2#1890\|7#10000\|8#210` | `1#12600\|2#2100\|7#10000\|8#210` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Raging Thunder Strike — Skill

id `507002` · JP 怒雷の閃撃 · internal 惊雷闪击 · element Lightning

Charges forward, dealing Lightning DMG to enemies in the area.

> Charges forward, dealing {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701380` | Damage | 【正式】惊雷闪击-伤害 (35%-雷属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Lightning Strike — Skill

id `507003` · JP 落雷 · element Lightning

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701381` | Damage | 【正式】落雷-伤害 (35%-雷属性-魔法) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6560\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` |
| `50701400` | Damage | 【正式】落雷-伤害 (35%-雷属性-魔法) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6560\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Raga's Tusk — Co-op Attack

id `50023104` · JP ラーガの牙 · internal 铁鬃獠牙 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Lightning DMG and heavy damage to its Posture Gauge.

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
| `500231002` | Damage | 500231002 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Sprint Crash — slot 770

id `50061301` · JP スプリントクラッシュ · internal 酷跑-撞 · element Earth

**Cooldown in battle:** 1 s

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

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-地 — slot 508

id `700104`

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

id `50023103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### 520038 — Trait

id `520038`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/520038.md)

### 520078 — Trait

id `520078`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/520078.md)
