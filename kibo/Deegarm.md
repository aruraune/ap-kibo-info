# Deegarm

JP ディーガルム · id `500062` · element Dark · tier 0 · race Common · role 

> Once the leader of a pack, DeeGarm still leads Mistelf on frenzied hunts after becoming a fiendbeast. It often sends a lone Mistelf ahead to scout and lure the enemy in, then hides out of sight and waits for the right moment to ambush.

[← index](../README.md) · [Kibo Arena version](../arena/Deegarm.md)

## Skills

### Shadow Barrage — Skill

id `509001` · JP 暗影連射 · internal 暗影连射 · element Dark

Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701353` | Damage | 【正式】暗魂影-伤害 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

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

### Night Bite — slot 4

id `509004` · JP 闇夜の咬撃 · internal 恶夜撕咬 · element Dark

Bites ahead, dealing Dark DMG to enemies in range.

> Bites ahead, dealing {0} of ATK as Dark DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39% | 0% | 0% |
| 2 | 46.8% | 0% | 0% |
| 3 | 58.5% | 0% | 0% |
| 4 | 70.2% | 0% | 0% |
| 5 | 78% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701356` | Damage | 【正式】恶夜撕咬-伤害 (35%-暗属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Eye in the Mist — slot 5

id `509007` · JP 霧中の眼 · internal 迷雾之眼 · element Dark

Summons Eye in the Mist at the enemy's location. It continuously draws in nearby enemies and deals Dark DMG. When it expires, it explodes, dealing Dark DMG over a wide area.

> Summons an eye in the mist at the enemy's location, continuously drawing enemies in and dealing {0} of ATK as Dark DMG. The eye explodes when the effect ends, dealing {1} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 489% | 89.6% | 0% |
| 2 | 586.8% | 125.4% | 0% |
| 3 | 733.5% | 161.3% | 0% |
| 4 | 880.2% | 197.1% | 0% |
| 5 | 978% | 233% | 0% |

**Cooldown in battle:** 16 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500024025` | ? | (no config asset) |  |  | `1#5870\|2#0\|3#0\|7#10000` | `1#7050\|2#0\|3#0\|7#10000` | `1#8810\|2#0\|3#0\|7#10000` | `1#10570\|2#0\|3#0\|7#10000` | `1#11750\|2#0\|3#0\|7#10000` |
| `500900906` | ? | (no config asset) |  |  | `1#19580\|2#0\|3#0\|7#10000` | `1#23490\|2#0\|3#0\|7#10000` | `1#29370\|2#0\|3#0\|7#10000` | `1#35240\|2#0\|3#0\|7#10000` | `1#39160\|2#0\|3#0\|7#10000` |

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*
