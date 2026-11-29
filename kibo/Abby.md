# Abby

JP アビィ · id `500264` · element Water Attribute, Wood Attribute · tier 0 · race Special Lifeforms · role 

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md) · [Kibo Arena version](../arena/Abby.md)

## Special Skill

### 阿比-大招 — Special Skill

id `50026401` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500264004` | Damage | 水龙激流-伤害-远击飞 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20000\|2#0\|7#10000` |
| `500264006` | Damage | 水龙激流-伤害-击退 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20000\|2#0\|7#10000` |
| `500264018` | Damage | 水龙激流-伤害-远击飞 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20000\|2#0\|7#10000` |
| `500264019` | Damage | 水龙激流-伤害-击退 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Water Pillar Chain — Skill

id `502074` · JP 水柱連環 · internal 连环水柱 · element Water Attribute

Repeatedly raises Water Pillars near enemies for a short time, dealing Water DMG.

> For a short time, repeatedly raises Water Pillars at random points near enemies, dealing {0} of ATK as Water DMG per 1 pillar.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 40.8% | 0% | 0% |
| 2 | 48.9% | 0% | 0% |
| 3 | 61.2% | 0% | 0% |
| 4 | 73.4% | 0% | 0% |
| 5 | 81.6% | 0% | 0% |

**Cooldown in battle:** 26 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50207401` | Damage | 【正式】水柱L4-水柱伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4080\|2#0\|3#0\|7#10000` | `1#4890\|2#0\|3#0\|7#10000` | `1#6120\|2#0\|3#0\|7#10000` | `1#7340\|2#0\|3#0\|7#10000` | `1#8160\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Rapid Water Shots — Skill

id `502032` · JP 水弾速射 · internal 水弹速射 · element Water Attribute

Fires a rapid barrage of small water balls at enemies, dealing Water DMG.

> Rapidly fires 6 small Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 8.7% | 0% | 0% |
| 2 | 10.5% | 0% | 0% |
| 3 | 13.1% | 0% | 0% |
| 4 | 15.7% | 0% | 0% |
| 5 | 17.5% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50203201` | Damage | 【正式】水弹L2-水弹伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### 阿比-合击技能 — Co-op Attack

id `50026403` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500264015` | Damage | 【宠物】精灵龙 - 合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20000\|2#0\|7#10000` |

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

### 木-解密技能 — slot 507

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡-沟通-木 — slot 508

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 阿比-大招瞬移 — helper (blink)

id `50026402`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Pure of Heart — Trait

id `536018` · JP 純粋無垢 · internal 澄澈如水

Increases this Kibo's Water DMG by 20%.

> Increases this Kibo's Water DMG by 20%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

[other Kibo with this trait](../traits/Pure_of_Heart.md)
