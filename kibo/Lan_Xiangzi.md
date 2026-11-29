# Lan Xiangzi

JP 蘭香子 · id `198003` · element Dark, Ice · tier 0 · race  · role  · not released

[← index](../README.md) · [Kibo Arena version](../arena/Lan_Xiangzi.md)

## Special Skill

### Bountiful Field — Special Skill

id `50053701` · JP 豊穣領域 · internal 丰收领域 · element Light

Creates a Bountiful Field that continuously heals all allies and increases their ATK and DEF.

> Creates a field of abundance for 7.5s. Every 0.5s, restores HP to allies in the field equal to {0} of this Kibo's Max HP. Increases their ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}. Also increases their DEF by {4}, plus {5} for every 1000 base Max HP, up to {6}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} | {6} |
|---|---|---|---|---|---|---|---|
| 1 | 0.5% | 1.5% | 0.2% | 7.5% | 3.6% | 0.4% | 18% |
| 2 | 0.6% | 1.5% | 0.2% | 9% | 3.6% | 0.5% | 21.6% |
| 3 | 0.8% | 1.5% | 0.3% | 11.3% | 3.6% | 0.7% | 27% |
| 4 | 1% | 1.5% | 0.3% | 13.5% | 3.6% | 0.8% | 32.4% |
| 5 | 1.1% | 1.5% | 0.4% | 15% | 3.6% | 0.9% | 36% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500537002` | Damage | 丰收女神-领域治疗 | n/a | combineType Block, elementType DamageElement | `1#50\|2#0\|7#10000\|8#0` | `1#60\|2#0\|7#10000\|8#0` | `1#80\|2#0\|7#10000\|8#0` | `1#100\|2#0\|7#10000\|8#0` | `1#110\|2#0\|7#10000\|8#0` |
| `500537004` | ChangeProperty | 丰收女神-领域-攻击增加 | -0.001 s | maxCount 999999, combineType Block, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#171\|2#750\|7#10000\|8#150` | `1#214\|2#900\|7#10000\|8#150` | `1#280\|2#1130\|7#10000\|8#150` | `1#343\|2#1350\|7#10000\|8#150` | `1#386\|2#1500\|7#10000\|8#150` |
| `500537009` | ChangeProperty | 丰收女神-领域-防御增加 | -0.001 s | maxCount 999999, combineType Block, combineNumber 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#411\|2#1800\|7#10000\|8#360` | `1#514\|2#2160\|7#10000\|8#360` | `1#669\|2#2700\|7#10000\|8#360` | `1#823\|2#3240\|7#10000\|8#360` | `1#926\|2#3600\|7#10000\|8#360` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Windblade Flurry — Skill

id `504005` · JP 風刃連撃 · internal 连续风刃 · element Wind

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 29.1% | 0% | 0% |
| 2 | 35% | 0% | 0% |
| 3 | 43.7% | 0% | 0% |
| 4 | 52.4% | 0% | 0% |
| 5 | 58.3% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701306` | Damage | 【正式】连续风刃-伤害 (17%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2910\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#5830\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

## Co-op Attack

### Power of Plenty — Co-op Attack

id `50053704` · JP 豊穣の力 · internal 丰收之力 · element Light

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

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
| `500537000` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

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

### 冰-解密技能 — slot 507

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡-沟通-冰 — slot 508

id `700106`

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

id `50053702` · element Light

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Gloom Aura — Trait

id `5101312` · JP 幽闇のオーラ · internal 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131202` | ChangeProperty | 自身及搭档获得暗属性伤害提升10%，持续15秒。 | 15 s | maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Gloom_Aura.md)
