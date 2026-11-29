# Kronek

JP クローネック · pet id `500260` · unit `220283` · element Wood Attribute · tier (petrare) 5 · race Unique, Beast · role Support

> Kronek are graceful and regal. Their glossy horns are a sign of full maturity. They take great pride in them and walk tall, the envy of other Kibo. Kronek form a spiritual connection with plants and can sense when one is about to wither. They use their own power to heal it, just like a kindly forest spirit.

[← index](../README.md)

## Special Skill

### Breath of the Deep Green — Special Skill

id `50026001` · JP 万緑の息吹 · internal (CN) 萝冠之息 · element Wood Attribute

*Special Skill*  
Deals Wood DMG to nearby enemies and increases all allies' CRIT Rate. Also grants all allies 1 Wood Mark.

> Sweeps its surroundings with a beam of Wood energy, dealing {0} of ATK as Wood DMG to enemies 3 times. Increases all allies' CRIT Rate by {1}, plus {2} for every 10% base CRIT Rate this Kibo has, up to {3}, for 16s. Grants all allies 1 Wood Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 24.3%\|0.9%\|0.5%\|4.5% | 420 | 0 | 0 |
| 2 | 29.1%\|0.9%\|0.6%\|5.4% | 420 | 0 | 0 |
| 3 | 36.4%\|0.9%\|0.8%\|6.8% | 420 | 0 | 0 |
| 4 | 43.7%\|0.9%\|1%\|8.1% | 420 | 0 | 0 |
| 5 | 48.6%\|0.9%\|1.2%\|9% | 420 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500260004` | `1#2430\|2#0\|7#10000` | `1#2910\|2#0\|7#10000` | `1#3640\|2#0\|7#10000` | `1#4370\|2#0\|7#10000` | `1#4860\|2#0\|7#10000` |
| `500260029` | `1#514\|2#450\|7#10000\|8#90` | `1#643\|2#540\|7#10000\|8#90` | `1#843\|2#680\|7#10000\|8#90` | `1#1029\|2#810\|7#10000\|8#90` | `1#1157\|2#900\|7#10000\|8#90` |

## Skills

### Blazing Sun Laser — Skill

id `505133` · JP 烈日レーザー · internal (CN) 烈阳射线 · element Wood Attribute

*Skill*  
Builds up power and fires a strong beam forward, dealing continuous Wood DMG to enemies.

> Charges up, then fires a continuous powerful beam ahead, dealing {0} of ATK as Wood DMG per 1 hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17% | 80 | 0 | 0 |
| 2 | 20.5% | 80 | 0 | 0 |
| 3 | 25.6% | 80 | 0 | 0 |
| 4 | 30.7% | 80 | 0 | 0 |
| 5 | 34.1% | 80 | 0 | 0 |

**Cooldown: Kibo 6 s / base 17 s / Kibo Arena 12 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 17 s · Kibo vs. CD: 12 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50513301` | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |

### Seed Burst — Skill

id `505031` · JP 種バースト · internal (CN) 种子连射 · element Wood Attribute

*Skill*  
Fires a barrage of seeds into the area ahead, dealing Wood DMG to enemies.

> Rapidly fires seeds into the area ahead, dealing up to {0} of ATK as Wood DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.8% | 45 | 0 | 0 |
| 2 | 62.4% | 45 | 0 | 0 |
| 3 | 79.2% | 45 | 0 | 0 |
| 4 | 94.8% | 45 | 0 | 0 |
| 5 | 104.4% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50503101` | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Kronek's Tail Sweep — Co-op Attack

id `50026004` · JP クローネックの尻尾なぎ払い · internal (CN) 萝冠扫尾 · element Wood Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500260003` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Verdant Tail Spin — Mounted Skill

id `50026005` · JP 翠尾の回旋 · internal (CN) 萝冠灵狐-坐骑技能 · element Wood Attribute

*Mounted Skill*  
Swings its tail in place, dealing {0} of ATK as Wood DMG to enemies. Deals 3600 DMG to trees.

> Swings its tail in place, dealing **325.8%** of ATK as Wood DMG to enemies. Deals 3600 DMG to trees.

**Cooldown: Kibo 2.5 s / base 4 s / Kibo Arena 5 s / mounted 4 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 4 s · Kibo vs. CD: 5 s · mount CD: 4 s · GCD: 6 s · target type: 1 · lock range: 20.0 · pet logic tag: 503 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500260031` | `1#10860\|2#0\|8#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50026003` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2169392276178176 — World skill: Attack

id `505101` · JP 2169392276178176 · internal (CN) 木-解密技能 · element Wood Attribute

*Skill*  
Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 2 · lock range: 20.0 · skill tag: 104 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006936668701952 — World skill: Mining

id `700107` · JP 3006936668701952 · internal (CN) 关卡-沟通-木

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 104 · cast priority: 2

### 3007366165431552 — World skill: Swift Step

id `700207` · JP 3007366165431552 · internal (CN) 关卡-开心-木

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 104 · cast priority: 2

### 3007795662161152 — slot 506

id `700307` · JP 3007795662161152 · internal (CN) 关卡-伤心-木

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 104 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Flying Blade — Skill

id `5050013` · JP 飛刃 · internal (CN) 飞叶 · element Wood Attribute

*Skill*  
Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal (CN) 能量弹 · element Wood Attribute

*Skill*  
Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Breath of the Deep Green — Arena Special

id `50026056` · JP 万緑の息吹 · internal (CN) 萝冠之息 · element Wood Attribute

*Special Skill*  
Creates a beam of Wood energy at the target location, dealing Wood DMG to nearby enemies. Each of the first 4 times a Kibo Special Skill is used, increases this skill's DMG, area, and number of hits.

> Creates a beam of Wood energy at the target location, dealing Wood DMG equal to 290% of ATK to nearby enemies. After each of the first 4 uses of a Kibo Special Skill, this skill deals 25% more DMG, covers a wider area, and hits more times.

**Cooldown: base 24 s / mounted 12 s · SP 100/510**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500260015` | `1#29000\|2#0\|7#10000` |
| `500260022` | `1#2500\|2#0\|7#10000` |

## Traits

### Luxurious Fur — Trait (fixed)

id `5101111` · JP 豪奢な毛皮 · internal (CN) 华贵皮毛

Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

> Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

**Cooldown: — (passive) · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510111102` | `1#650\|2#0` |
| `510111103` | `1#650\|2#0` |

[trait page / other Kibo with it](../traits/Luxurious_Fur.md)

### Trait — Arena Trait (fixed)

id `51020260` · JP 特性 · internal (CN) 萝冠

*Trait*  
Increases nearby allied Kibo's ATK. Allied Wood Kibo also gain Healing Received.

> Increases nearby allied Kibo's ATK by 10%. Allied Wood Kibo also gain 15% Healing Received.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510202603` | `1#1000\|2#0\|7#10000` |
| `510202605` | `1#1500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020260.md)

## Factors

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
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
