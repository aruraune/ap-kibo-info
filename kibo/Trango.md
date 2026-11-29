# Trango

JP トランゴ · id `500206` · element Light · tier 3 · race Unique, Scale · role Support

Variant name: Variant Trango

> A very gentle Kibo found all over the world. Trango are good at carrying loads and like to pile food or anything interesting on their backs. The trouble is, it always falls off along the way.

[← index](../README.md) · [Kibo Arena version](../arena/Trango.md)

## Special Skill

### Earthquake Reverberation — Special Skill

id `50020601` · JP 地揺れの残響 · internal 震地回响 · element Light

Deals Light DMG to nearby enemies and increases all allies' ATK. Also grants all allies 1 Light Mark.

> Stomps the ground, dealing up to {0} of ATK as Light DMG to nearby enemies. Increases all allies' ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}, for 8s. Grants all allies 1 Light Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 157.2% | 0.9% | 0.1% | 4.5% |
| 2 | 188.7% | 0.9% | 0.1% | 5.4% |
| 3 | 235.8% | 0.9% | 0.2% | 6.8% |
| 4 | 282.9% | 0.9% | 0.2% | 8.1% |
| 5 | 314.4% | 0.9% | 0.2% | 9% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500206002` | Shield | 驮驮回响 护盾效果 | n/a | combineType Cover, elementType ShieldElement | `1#270\|2#10000\|7#10000` | `1#310\|2#10000\|7#10000` | `1#350\|2#10000\|7#10000` | `1#400\|2#10000\|7#10000` | `1#440\|2#10000\|7#10000` |
| `500206003` | Damage | 驮驮回响伤害 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#5240\|2#0\|7#10000` | `1#6290\|2#0\|7#10000` | `1#7860\|2#0\|7#10000` | `1#9430\|2#0\|7#10000` | `1#10480\|2#0\|7#10000` |
| `500206004` | ChangeProperty | 驮驮回响 加伤效果 (效果为1%驮驮龙攻击力+100) | 16 s | combineType Cover, attributeID ATK, calculateType Extra, checkType Away, elementType ChangePropertyElement | `1#130\|2#0\|7#10000` | `1#150\|2#0\|7#10000` | `1#170\|2#0\|7#10000` | `1#190\|2#0\|7#10000` | `1#210\|2#0\|7#10000` |
| `500206013` | ChangeProperty | 驮驮回响 根据自身生命上限加攻击力 (8s) | 8 s | combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, checkType Away, elementType ChangePropertyElement | `1#103\|2#450\|7#10000\|8#90` | `1#129\|2#540\|7#10000\|8#90` | `1#169\|2#680\|7#10000\|8#90` | `1#206\|2#810\|7#10000\|8#90` | `1#231\|2#900\|7#10000\|8#90` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Light Orb Barrage — Skill

id `508022` · JP 光体連射 · internal 光体连射 · element Light

Fires 3 bursts of light at enemies, dealing Light DMG.

> Gathers light and fires 3 masses of light at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.5% | 0% | 0% |
| 2 | 63% | 0% | 0% |
| 3 | 78.6% | 0% | 0% |
| 4 | 94.5% | 0% | 0% |
| 5 | 105% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50802201` | Damage |  【正式】- 宠物伤害 - 光飞弹 | n/a | combineType Cover, elementType DamageElement | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Piercing Laser — Skill

id `508051` · JP 貫通レーザー · internal 穿透光束 · element Light

Fires a Piercing Laser at enemies, dealing Light DMG.

> Gathers light and fires a piercing laser at enemies, dealing up to {0} of ATK as Light DMG on hit.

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
| `50805101` | Damage |  【正式】- 宠物伤害 - 激光  | n/a | combineType Cover, elementType DamageElement | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Trango's Crushing Pressure — Co-op Attack

id `50020604` · JP トランゴの重圧 · internal 驮驮重压 · element Light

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
| `500206000` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Energy Saver — Mounted Skill

id `50020606` · JP 省エネ体質 · internal 驮驮龙-坐骑技能 · element Light

Passive: Moving consumes no Fullness. Dashing consumes less Fullness.

> Passive: Moving consumes no Fullness. Dashing consumes less Fullness.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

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

id `50020603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Polarizing Hide — Trait

id `5101311` · JP 偏光表皮 · internal 折光表皮

Increases all allies' Light EX DMG by 22%.

> Increases all allies' Light EX DMG by 22%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131101` | ChangeProperty | 折光皮毛 (全队光超限伤害提高20%。) | -0.001 s | maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement | `1#2200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Polarizing_Hide.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Caring I](../factors/Caring_I.md) (`532086`)
- Innate factor pool: [Caring II](../factors/Caring_II.md) (`532087`)
- Innate factor pool: [Caring III](../factors/Caring_III.md) (`532088`)
- Innate factor pool: [Altruistic I](../factors/Altruistic_I.md) (`532101`)
- Innate factor pool: [Altruistic II](../factors/Altruistic_II.md) (`532102`)
- Innate factor pool: [Altruistic III](../factors/Altruistic_III.md) (`532103`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
