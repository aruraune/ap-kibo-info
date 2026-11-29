# Royle

JP ロイレー · id `500309` · element Light · tier 5 · race Unique, Beast · role Attack

> Royle is the most hot-tempered young pegasus in the Averian Pegasus Knights. Proud of its pure lineage, it is elegant in bearing and graceful in motion. Since joining Shalle, Royle has learned to use that strength to protect others. Royle is reserved around others but gentle with Shalle, and never betrays someone it has accepted as a partner. Anyone who questions Shalle's honor will earn an angry neigh on the spot.

[← index](../README.md) · [Kibo Arena version](../arena/Royle.md)

## Special Skill

### Radiant Combo — Special Skill

id `50030901` · JP 光耀連撃 · internal 光耀连袭 · element Light

Attacks enemies, dealing Light DMG.

> Fires successive piercing beams at the enemy's location, dealing up to {0} of ATK as Light DMG to enemies.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 410.4% | 8% |
| 2 | 494.8% | 8% |
| 3 | 619.6% | 8% |
| 4 | 740.4% | 8% |
| 5 | 824.8% | 8% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500309000` | Damage | 【正式】洛伊莱专属1-光羽飘落光柱伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#820\|2#0` | `1#990\|2#0` | `1#1240\|2#0` | `1#1480\|2#0` | `1#1650\|2#0` |
| `500309050` | Damage | 【正式】专属1 - 3砸伤害 (30%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4120\|2#0` | `1#4940\|2#0` | `1#6180\|2#0` | `1#7420\|2#0` | `1#8240\|2#0` |
| `500309052` | Damage | 【正式】专属1-集成光束伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2060\|2#0` | `1#2470\|2#0` | `1#3090\|2#0` | `1#3710\|2#0` | `1#4120\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Light Orb Follow-Up — Skill

id `508011` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Gathers light and fires homing light projectiles at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50801101` | Damage |  【正式】- 宠物伤害 -光球 | n/a | combineType Cover, elementType DamageElement | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Laser Barrage — Skill

id `508054` · JP レーザー連射 · internal 光线连射 · element Light

Continuously fires a beam at enemies, dealing Light DMG.

> Gathers light and fires a continuous beam at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 84.7% | 0% | 0% |
| 2 | 102.3% | 0% | 0% |
| 3 | 127.6% | 0% | 0% |
| 4 | 152.9% | 0% | 0% |
| 5 | 170.5% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50805401` | Damage | 【正式版】 - 穿透激光 - 激光受击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#770\|2#0\|3#0\|7#10000` | `1#930\|2#0\|3#0\|7#10000` | `1#1160\|2#0\|3#0\|7#10000` | `1#1390\|2#0\|3#0\|7#10000` | `1#1550\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Flash Strike — Co-op Attack

id `50030904` · JP 閃光の一撃 · internal 闪光一击 · element Light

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
| `500309067` | Damage | 合击伤害 (挥砍) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Holy Light Ward — Mounted Skill

id `50030907` · JP 聖光の護り · internal 圣光护行 · element Light

Receives light's blessing, increasing this Kibo's Movement Speed by 15% for 9s.

> Receives light's blessing, increasing this Kibo's Movement Speed by 15% for 9s.

**Cooldown in battle:** 16 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500309063` | ChangeProperty | 【坐骑】-属性变更-移动速度 | 9 s | combineType Cover, combineNumber 1, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement | `1#1500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 光-解密技能 — world skill: Attack

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-光 — world skill: Mining

id `700108`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-光 — world skill: Swift Step

id `700208`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-光 — slot 506

id `700308`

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

id `50030903`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Holy Punishment — Trait

id `520171` · JP 聖なる懲戒 · internal 神圣惩戒

Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

> Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520171002` | ChangeProperty | 降低被专属技能命中的敌人光属性抗性4.3%，最多叠加10层，持续5S， | 24 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-140\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Holy_Punishment.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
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
