# Woodel

JP ウッデル · id `500148` · element Wood Attribute · tier 1 · race Fantasy, Elemental · role Attack

> Woodel are adept at manipulating plants and move with a light step. The pair of clover leaves on their heads bob whenever they move and droop when they're feeling low. They look much softer than ordinary leaves.

[← index](../README.md) · [Kibo Arena version](../arena/Woodel.md)

## Special Skill

### Creeping Vines — Special Skill

id `50014801` · JP しのびよる蔓 · internal 突袭枝蔓 · element Wood Attribute

Attacks enemies, dealing Wood DMG. Consumes 1 Wood Mark to inflict "Bind" on enemies. "Bind": The target cannot move.

> Summons branches to attack enemies ahead, dealing {0} of ATK as Wood DMG 3 times. Consumes 1 Wood Mark to inflict "Bind" for 1.5s. "Bind": The target cannot move.

| Lv | {0} |
|---|---|
| 1 | 315.4% |
| 2 | 378.5% |
| 3 | 473.1% |
| 4 | 567.7% |
| 5 | 630.8% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500148002` | Damage | 丛枝繁出-伤害 (70%-木属性-魔法) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#31540\|2#0\|7#10000` | `1#37850\|2#0\|7#10000` | `1#47310\|2#0\|7#10000` | `1#56770\|2#0\|7#10000` | `1#63080\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Blossom Shot — Skill

id `505121` · JP 開花の魔弾 · internal 绽放飞弹 · element Wood Attribute

Summons 1 Flower Cannon nearby. It fires missiles at enemies in several volleys, dealing Wood DMG.

> Summons 1 Flower Cannon nearby that fires missiles in several volleys, dealing {0} of ATK as Wood DMG per 1 volley.

| Lv | {0} |
|---|---|
| 1 | 5.5% |
| 2 | 6.6% |
| 3 | 8.2% |
| 4 | 9.8% |
| 5 | 10.9% |

**Cooldown in battle:** 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50512101` | Damage | 【正式】绽放飞弹-伤害 | n/a | maxCount 9999, combineType Coexist, combineNumber 1, elementType DamageElement | `1#550\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#820\|2#0\|3#0\|7#10000` | `1#980\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Floating Missile Barrage — Skill

id `505112` · JP 浮遊連弾 · internal 浮游连弹 · element Wood Attribute

Fires multiple energy missiles in succession, dealing Wood DMG to enemies. On the 5th attack, fires 1 additional giant energy missile.

> Fires several energy missiles in succession, dealing {0} of ATK as Wood DMG per 1 missile. On the 5th attack, fires 1 additional giant energy missile, dealing {1} of ATK as Wood DMG.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 2% | 21% |
| 2 | 2.4% | 25.2% |
| 3 | 2.9% | 31.5% |
| 4 | 3.5% | 37.8% |
| 5 | 3.9% | 42% |

**Cooldown in battle:** 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50511201` | Damage | 【正式】浮游炮-五连小追踪-伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#200\|2#0\|3#0\|7#10000` | `1#240\|2#0\|3#0\|7#10000` | `1#290\|2#0\|3#0\|7#10000` | `1#350\|2#0\|3#0\|7#10000` | `1#390\|2#0\|3#0\|7#10000` |
| `50511202` | Damage | 【正式】浮游炮大-追踪-伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2100\|2#0\|3#0\|7#10000` | `1#2520\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3780\|2#0\|3#0\|7#10000` | `1#4200\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Woodel's Wooden Orb — Co-op Attack

id `50014804` · JP ウッデルの木球 · internal 灵偶木球 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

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
| `500148001` | Damage | 蔓木灵偶-break伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 木-解密技能 — world skill: Attack

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-木 — world skill: Mining

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-木 — world skill: Swift Step

id `700207`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-木 — slot 506

id `700307`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 木灵偶-宠物大招瞬移 — helper (blink)

id `50014803` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 5 s

## Traits (fixed for this Kibo)

### Energy Body — Trait

id `5101302` · JP エネルギー体 · internal 能量体

Increases this Kibo's and partner Energy recovery rate by 12%.

> Increases this Kibo's and partner Energy recovery rate by 12%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130201` | ChangeProperty | 自身与搭档角色能量回复增幅增加12%。 | -0.001 s | combineType Cover, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement | `1#1200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Energy_Body.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Persistent I](../factors/Persistent_I.md) (`532092`)
- Innate factor pool: [Persistent II](../factors/Persistent_II.md) (`532093`)
- Innate factor pool: [Persistent III](../factors/Persistent_III.md) (`532094`)
- Innate factor pool: [Indomitable I](../factors/Indomitable_I.md) (`532095`)
- Innate factor pool: [Indomitable II](../factors/Indomitable_II.md) (`532096`)
- Innate factor pool: [Indomitable III](../factors/Indomitable_III.md) (`532097`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
