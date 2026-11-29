# Tsurnefi

JP ツルネフィ · id `500048` · element Wood Attribute · tier 2 · race Fantasy, Spirit · role Healing

Variant name: Variant Tsurnefi

> Tsurnefi are fairly laid-back. They like to play music as they walk, though they usually just wander around a spot they like. As they play, they call on the wind to carry pollen shed by the tufts on their branches. You can spot where a Tsurnefi has passed by the plants it favors growing in its wake.

[← index](../README.md) · [Kibo Arena version](../arena/Tsurnefi.md)

## Special Skill

### The Reverberation of Tsurnefi — Special Skill

id `50004805` · JP ツルネフィの残響 · internal 蔓音回响 · element Wood Attribute

Creates a field of Wood energy that continuously restores HP and grants shields to allies in range.

> Creates a field of Wood energy for 10s. Every 2s, restores HP to allies in the area equal to {0} of this Kibo's Max HP and shields them for 10s for {1} of this Kibo's Max HP.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1.2% | 13% |
| 2 | 1.4% | 15.6% |
| 3 | 1.7% | 19.5% |
| 4 | 2.1% | 23.5% |
| 5 | 2.3% | 26.1% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500048003` | Damage | 静谧之森-恢复 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#120\|2#0\|7#10000` | `1#140\|2#0\|7#10000` | `1#170\|2#0\|7#10000` | `1#210\|2#0\|7#10000` | `1#230\|2#0\|7#10000` |
| `500048019` | Shield | 静谧之森-护盾 (5%最大生命值) | n/a | combineType Cover, combineNumber -1, elementType ShieldElement | `1#1300\|2#10000\|7#10000` | `1#1560\|2#10000\|7#10000` | `1#1950\|2#10000\|7#10000` | `1#2350\|2#10000\|7#10000` | `1#2610\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Triple Blossom Shot — Skill

id `505122` · JP 開花の三連弾 · internal 绽放打击 · element Wood Attribute

Summons 3 Flower Cannons nearby. They fire missiles at enemies in several volleys, dealing Wood DMG.

> Summons 3 Flower Cannons nearby. They fire missiles at enemies in several volleys, dealing {0} of ATK as Wood DMG per 1 volley.

| Lv | {0} |
|---|---|
| 1 | 4.4% |
| 2 | 5.2% |
| 3 | 6.6% |
| 4 | 7.9% |
| 5 | 8.7% |

**Cooldown in battle:** 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50512201` | Damage | 【正式】绽放飞弹-伤害 | n/a | maxCount 9999, combineType Coexist, combineNumber 1, elementType DamageElement | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` |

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

### Tsurnefi's Charge — Co-op Attack

id `50004804` · JP ツルネフィの突撃 · internal 蔓音冲击 · element Wood Attribute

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
| `500048002` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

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

### 宠物大招瞬移 — helper (blink)

id `50004803` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Photosynthetic Leaves — Trait

id `5101401` · JP 光合成の葉 · internal 光合叶片

Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

> Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510140101` | ChangeProperty | 光合作用 (每秒提升0.25%的攻击，最高提高100%) | -0.001 s | maxCount -1, combineType Overlying, combineNumber 40, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#60\|2#0` |
| `510140103` | ChangeProperty | 光合作用 (每秒提升0.25%的防御，最高100%) | -0.001 s | maxCount -1, combineType Overlying, combineNumber 40, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#60\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Photosynthetic_Leaves.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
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
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
