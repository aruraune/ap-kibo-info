# Grainy

JP グレイニー · id `500419` · element Wood Attribute, Earth · tier 5 · race Unique, Scale · role Healing

> The first thing a newborn Grainy does is cover its tracks and look for Graintarg territory. Too weak to defend itself, it must hide wherever it can to avoid predators. Once it reaches Graintarg territory, it gains some protection. From then on, though, it loses its freedom and spends all day rushing about gathering grain and doing other work for Graintarg.

[← index](../README.md) · [Kibo Arena version](../arena/Grainy.md)

## Special Skill

### Tasty Wheat Seeds — Special Skill

id `50041901` · JP おいしい麦の種 · internal 美味麦种 · element Wood Attribute

Fires 1 wheat seed. The ally who picks it up recovers Energy and HP.

> Releases 1 wheat seed. When an ally picks it up, it restores {0} Energy and HP equal to {1} of this Kibo's Max HP.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1% | 2.2% |
| 2 | 1.2% | 2.7% |
| 3 | 1.5% | 3.4% |
| 4 | 1.8% | 4% |
| 5 | 2% | 4.5% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500419000` | Sp | 粒粒蜥-增加能量 | n/a | combineType Cover, combineNumber 1, elementType SpElement | `1#10000\|2#0` | `1#12000\|2#0` | `1#15000\|2#0` | `1#18000\|2#0` | `1#20000\|2#0` |
| `500419001` | Damage | 粒粒蜥-回复生命值 (百分比固定回血) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#220\|2#0` | `1#270\|2#0` | `1#340\|2#0` | `1#400\|2#0` | `1#450\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Seed Burst — Skill

id `505031` · JP 種バースト · internal 种子连射 · element Wood Attribute

Fires a barrage of seeds into the area ahead, dealing Wood DMG to enemies.

> Rapidly fires seeds into the area ahead, dealing up to {0} of ATK as Wood DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 52.8% |
| 2 | 62.4% |
| 3 | 79.2% |
| 4 | 94.8% |
| 5 | 104.4% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50503101` | Damage | 【正式】种子连射-伤害 (7%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Rockfall — Skill

id `506021` · JP 落石 · internal 落石 · element Earth

Summons falling rocks above the target location, dealing Earth DMG to enemies.

> Summons a boulder above the target location. It explodes on landing, dealing {0} of ATK as Earth DMG to enemies in range.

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
| `50602101` | Damage | 【正式】落石L1-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Grainy's Charge — Co-op Attack

id `50041903` · JP グレイニーの突撃 · internal 粒粒冲击 · element Wood Attribute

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
| `500419002` | Damage | 【正式】专属—粒粒蜥击破 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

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

### 粒粒蜥-宠物大招瞬移 — helper (blink)

id `50041902`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Inspiring Grain — Trait

id `5101405` · JP 鼓舞の穀粒 · internal 振奋谷粒

When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

> When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510140502` | ChangeProperty | 并获得暴击提升10%，持续5秒； | 5 s | maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#400\|2#0` |
| `510140503` | Damage | 搭档及自身恢复25%最大生命值 | n/a | maxCount -1, combineType Coexist, elementType DamageElement | `1#1500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Inspiring_Grain.md)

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
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
