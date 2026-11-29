# Seaclid

JP シークリッド · id `500359` · element Fire Attribute · tier 0 · race Special Lifeforms · role 

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md) · [Kibo Arena version](../arena/Seaclid.md)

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

### Bubble Attack — Skill

id `502007` · JP バブルアタック · internal 泡泡攻击 · element Water Attribute

Fires a bubble at the target, dealing Water DMG.

> Fires 3 bubbles at the target, dealing {0} of ATK as Water DMG per 1 bubble that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 175% | 0% | 0% |
| 2 | 210% | 0% | 0% |
| 3 | 262.5% | 0% | 0% |
| 4 | 315% | 0% | 0% |
| 5 | 350% | 0% | 0% |

**Cooldown in battle:** 8 s

### Water Shot Blast — Skill

id `502003` · JP 水弾ブラスト · internal 爆裂水球 · element Water Attribute

Fires a homing water orb at the target. It explodes on hit, dealing Water DMG to enemies in range.

> Fires a large homing Water Orb at the target. It explodes on hit, dealing {0} of ATK as Water DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87% | 0% | 0% |
| 2 | 104.4% | 0% | 0% |
| 3 | 130.5% | 0% | 0% |
| 4 | 156.6% | 0% | 0% |
| 5 | 174% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `502002101` | Damage | 【擂台临时】烈焰弹（水属性）-伤害 (160%-水属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` |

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

### 阿比-大招瞬移 — helper (blink)

id `50026402`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Dragonfire — Trait

id `520169` · JP 竜炎 · internal 龙炎

At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

> At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520169002` | ChangeProperty | 专属技能伤害增加60% | -0.001 s | maxCount -1, combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement | `1#5400\|2#0` |
| `520169004` | ChangeProperty | -18增伤 | -0.001 s | maxCount -1, combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement | `1#-1800\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Dragonfire.md)
