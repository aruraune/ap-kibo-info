# Garlicbird

JP 蒜鳥 · id `500897` · element Wood Attribute · tier 3 · race Unique, Feather · role One Hit

> Garlicbird's body is springy, and its feathers are soft and fluffy. Even a light touch makes it shed plenty of pungent feather dust, so it's good at driving enemies away. Garlicbird is quite short-tempered and bounces around in anger at the smallest slight. It's forgetful, though, and soon has no idea what upset it. Then something else catches its interest.

[← index](../README.md) · [Kibo Arena version](../arena/Garlicbird.md)

## Special Skill

### Soaked in Flavor — Special Skill

id `50089701` · JP 味しみしみ · internal 蒜鸟-宠物大招 · element Wood Attribute

Leaps in anger 3 times. Each landing deals Wood DMG to enemies in the area and leaves acrid smoke. Enemies that touch the smoke take more DMG, and allies gain Break Efficiency.

> Leaps in anger 3 times. Each of the first 2 landings deals {0} of ATK as Wood DMG to enemies in the area. The 3rd deals {1} of ATK as Wood DMG and leaves acrid smoke for 5s. Increases DMG taken by enemies touching the smoke by {2} and increases allies' Break Efficiency by {3}. For every 100 base Break Value this Kibo has, its own Break Efficiency increases by an additional {4}, up to {5}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 83.1% | 110.8% | 2% | 7.5% | 2.5% | 37.5% |
| 2 | 99.7% | 132.9% | 2% | 7.5% | 3.1% | 45% |
| 3 | 124.6% | 166.1% | 2% | 7.5% | 4.1% | 56.3% |
| 4 | 149.5% | 199.4% | 2% | 7.5% | 5% | 67.5% |
| 5 | 166.1% | 221.5% | 2% | 7.5% | 5.6% | 75% |

**Cooldown in battle:** 18 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500897000` **Damage** — 【正式】蒜鸟-大招-一二段 (17%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(8310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#8310\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(9970*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#9970\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(12460*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#12460\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(14950*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#14950\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(16610*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#16610\|2#0` |

- `500897002` **Damage** — 【正式】蒜鸟-大招-三段 (17%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(11080*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#11080\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(13290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#13290\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(16610*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#16610\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(19940*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#19940\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(22150*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#22150\|2#0` |

- `500897005` **ChangeProperty** — 【正式】蒜鸟-刺激性气体-易伤 · combineType Overlying, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 1 s | `-200` | `1#-200\|2#0\|7#10000` |
  | 2 | 1 s | `-200` | `1#-200\|2#0\|7#10000` |
  | 3 | 1 s | `-200` | `1#-200\|2#0\|7#10000` |
  | 4 | 1 s | `-200` | `1#-200\|2#0\|7#10000` |
  | 5 | 1 s | `-200` | `1#-200\|2#0\|7#10000` |

- `500897006` **ChangeProperty** — 【正式】蒜鸟-刺激性气体-强化破韧 · combineType Overlying, combineNumber 1, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2060 `F_MIN(B,(source.BREAK_VALUE[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 1 s | `F_MIN(3750,(source.BREAK_VALUE[4]*25000)/10000+750)` | `1#25000\|2#3750\|7#10000\|8#750` |
  | 2 | 1 s | `F_MIN(4500,(source.BREAK_VALUE[4]*31250)/10000+750)` | `1#31250\|2#4500\|7#10000\|8#750` |
  | 3 | 1 s | `F_MIN(5630,(source.BREAK_VALUE[4]*40667)/10000+750)` | `1#40667\|2#5630\|7#10000\|8#750` |
  | 4 | 1 s | `F_MIN(6750,(source.BREAK_VALUE[4]*50000)/10000+750)` | `1#50000\|2#6750\|7#10000\|8#750` |
  | 5 | 1 s | `F_MIN(7500,(source.BREAK_VALUE[4]*56250)/10000+750)` | `1#56250\|2#7500\|7#10000\|8#750` |

## Skills

### 3x Leaf Blade — Skill

id `505061` · JP 3連葉刃 · internal 多重飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 flying blades at enemies, dealing {0} of ATK as Wood DMG per 1 blade.

| Lv | {0} |
|---|---|
| 1 | 7.3% |
| 2 | 8.7% |
| 3 | 10.9% |
| 4 | 13.1% |
| 5 | 14.6% |

**Cooldown in battle:** 4 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50506101` **Damage** — 【正式】飞叶穿梭-伤害 (-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(730*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#730\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(870*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#870\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1090*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1090\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1310\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1460*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1460\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Garlic, Garlic — Co-op Attack

id `50089702` · JP 大蒜、大蒜 · internal 蒜鸟-合击技能 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Delivers a powerful headbutt ahead, dealing {0} of ATK as Wood DMG and heavy damage to enemy Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500897001` **Damage** — 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0` |

## Mounted Skill

### Heli-Bird — Mounted Skill

id `50002408` · JP ヘリバード · internal 紧急爬升 · element Wood Attribute

Beats its wings hard to rise straight up.

> Beats its wings hard to rise straight up.

**Cooldown in battle:** 16 s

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

### 菜鸡-摸摸 — slot 50206

id `50002414`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.1 s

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

### 蒜鸟-瞬移 — helper (blink)

id `50089703`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Plant Toxin — Trait

id `5101515` · JP 植物の毒素 · internal 植物毒素

When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

> When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

[other Kibo with this trait](../traits/Plant_Toxin.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Efficient I](../factors/Efficient_I.md) (`532056`)
- Innate factor pool: [Efficient II](../factors/Efficient_II.md) (`532057`)
- Innate factor pool: [Efficient III](../factors/Efficient_III.md) (`532058`)
- Innate factor pool: [Selfless I](../factors/Selfless_I.md) (`532065`)
- Innate factor pool: [Selfless II](../factors/Selfless_II.md) (`532066`)
- Innate factor pool: [Selfless III](../factors/Selfless_III.md) (`532067`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
