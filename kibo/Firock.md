# Firock

JP フィーロック · id `500212` · element Fire Attribute · tier 5 · race Fantasy, Elemental · role Support

> Firock retain the calm disposition they had as Fidro and rarely start a fight. Anger one, though, and it quickly turns dangerous, hurling countless rocks wreathed in searing flames at its enemy.

[← index](../README.md) · [Kibo Arena version](../arena/Firock.md)

## Special Skill

### Explosive Rock Ward — Special Skill

id `50021201` · JP 爆岩の守護 · internal 爆岩护盾 · element Fire Attribute

Slams the ground, dealing Fire DMG to enemies and creating a shield that counterattacks. Also grants all allies 1 Fire Mark.

> Slams the ground, dealing up to {0} of ATK as Fire DMG to nearby enemies. Raises a shield that blocks attacks and explodes when an enemy touches it, dealing {1} of this Kibo's ATK as Fire DMG to enemies in the area. Also grants all allies 1 Fire Mark.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 291.9% | 194.5% |
| 2 | 350.1% | 233.4% |
| 3 | 437.7% | 291.8% |
| 4 | 525.3% | 350.1% |
| 5 | 583.5% | 389% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500212000` | Damage | 【正式】专属1-火岩护盾砸地伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9730\|2#0\|7#10000` | `1#11670\|2#0\|7#10000` | `1#14590\|2#0\|7#10000` | `1#17510\|2#0\|7#10000` | `1#19450\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Flame Pillar Collapse — Skill

id `501023` · JP 火柱崩壊 · internal 裂解火柱 · element Fire Attribute

Raises 1 Flame Pillar at the target location, then spreads more Flame Pillars outward, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG. Then spreads 4 Flame Pillars around it, dealing {1} of ATK as Fire DMG per 1 pillar.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 17% | 17.1% |
| 2 | 20.5% | 20.5% |
| 3 | 25.6% | 25.6% |
| 4 | 30.7% | 30.7% |
| 5 | 34.1% | 34.1% |

**Cooldown in battle:** 17 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50102301` | Damage | 【正式】扩散火柱火柱中心爆发-伤害 (35%-火属性) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50102302` | Damage | 【正式】扩散火柱-小火球碰撞伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1070\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` | `1#1600\|2#0\|3#0\|7#10000` | `1#1920\|2#0\|3#0\|7#10000` | `1#2130\|2#0\|3#0\|7#10000` |
| `50102303` | Damage | 【正式】扩散火柱-落地溅射伤害 (70%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#640\|2#0\|3#0\|7#10000` | `1#770\|2#0\|3#0\|7#10000` | `1#960\|2#0\|3#0\|7#10000` | `1#1150\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Scattering Fireball — Skill

id `501005` · JP 飛散する火球 · internal 飞溅火球 · element Fire Attribute

Fires 1 large Fireball from above at the target location. On impact, it scatters 3 small Fireballs backward, dealing Fire DMG.

> Fires 1 large Fireball from the air at the target location, dealing {0} of ATK as Fire DMG. On impact it explodes, dealing {1} of ATK as Fire DMG and scattering 3 small Fireballs behind it. Per 1 Fireball, deals {2} of ATK as Fire DMG, then explodes on impact for {3} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 10.5% | 13.1% | 13.1% | 15.7% |
| 2 | 12.6% | 15.7% | 15.7% | 18.9% |
| 3 | 15.7% | 19.7% | 19.7% | 23.6% |
| 4 | 18.9% | 23.6% | 23.6% | 28.3% |
| 5 | 21% | 26.2% | 26.2% | 31.5% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50100501` | Damage | 【正式】分裂大火球-爆炸伤害 (25%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |
| `50100502` | Damage | 【正式】分裂大火球-小火球爆炸伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |
| `50100503` | Damage | 【正式】分裂大火球-碰撞伤害 (25%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `50100504` | Damage | 【正式】分裂大火球-分裂火球碰撞伤害 (25%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |
| `50701316` | Damage | 【正式】焰弹连发-伤害 (35%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3500\|2#0\|3#0\|7#10000` | `1#4200\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#6990\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Firock's Heavy Strike — Co-op Attack

id `50021204` · JP フィーロックの重撃 · internal 火卫重击 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500212003` | Damage | 【正式】宠物火岩灵合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Scorching Charge — Mounted Skill

id `50021206` · JP 灼焔の突進 · internal 火岩卫-坐骑技能 · element Fire Attribute

Dismounts on activation. Charges forward and rams enemies, dealing up to {0} of ATK as Fire DMG.

> Dismounts on activation. Charges forward and rams enemies, dealing up to {0} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 399% | 3.6% | 1.3% | 24% |

**Cooldown in battle:** 30 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500212006` | Damage | 【正式】坐骑技能砸地伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#13300\|2#0\|7#10000` |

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

### 宠物大招瞬移 — helper (blink)

id `50021203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Rock Armor — Trait

id `5101107` · JP 岩甲 · internal 岩甲

Increases own DEF by 28%.

> Increases own DEF by 28%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510110701` | ChangeProperty | 岩甲 (自身防御力上升50%。) | -0.001 s | maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#2800\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Rock_Armor.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
