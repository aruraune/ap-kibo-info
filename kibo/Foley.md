# Foley

JP フォーリー · pet id `500518` · unit `220416` · element Wood Attribute · tier (petrare) 5 · race Fantasy, Spirit · role Attack

> By the time a Foley reaches maturity, the sapling it guards has grown into a towering tree. It builds a simple wooden hut at the top and spends most of its time there. From there it watches over the surrounding forest. Foley are gentle and like quiet places, but anyone who deliberately harms the environment earns their wrath. They hang the culprit from a branch with thorny vines and refuse to let them down until they admit what they did wrong.

[← index](../README.md)

## Special Skill

### Thorn Field — Special Skill

id `50051801` · JP 荊棘の領域 · internal (CN) 荆棘领域 · element Wood Attribute

*Special Skill*  
Consumes 1 Wood Mark to gain "CRIT DMG Up (L)", increasing CRIT DMG. Also releases a large number of seeds that deal Wood DMG to enemies in the area.

> Consumes 1 Wood Mark to gain "CRIT DMG Up (L)", increasing own CRIT DMG by {0} for 16s. Then leaps into the air and fires 15 seeds at enemy locations. Each time a seed pierces an enemy, it deals {1} of ATK as Wood DMG. On hitting the ground, the seed sprouts thorns that deal {2} of ATK as Wood DMG to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 9%\|21.9%\|49.3% | 210 | 0 | 0 |
| 2 | 9%\|26.3%\|59.1% | 210 | 0 | 0 |
| 3 | 9%\|32.9%\|73.9% | 210 | 0 | 0 |
| 4 | 9%\|39.4%\|88.7% | 210 | 0 | 0 |
| 5 | 9%\|43.8%\|98.6% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 8 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500518001` | `1#2190\|2#0\|7#10000` | `1#2630\|2#0\|7#10000` | `1#3290\|2#0\|7#10000` | `1#3940\|2#0\|7#10000` | `1#4380\|2#0\|7#10000` |
| `500518008` | `1#4930\|2#0\|7#10000` | `1#5910\|2#0\|7#10000` | `1#7390\|2#0\|7#10000` | `1#8870\|2#0\|7#10000` | `1#9860\|2#0\|7#10000` |
| `500518010` | `1#3200\|2#0\|7#10000` | `1#3840\|2#0\|7#10000` | `1#4800\|2#0\|7#10000` | `1#5760\|2#0\|7#10000` | `1#6400\|2#0\|7#10000` |

## Skills

### Seed Rain — Skill

id `505032` · JP 種の弾雨 · internal (CN) 种子倾泻 · element Wood Attribute

*Skill*  
Rapidly fires seeds in a cone ahead, dealing Wood DMG to enemies.

> Rapidly fires seeds across a cone ahead, dealing up to {0} of ATK as Wood DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 84.8% | 80 | 0 | 0 |
| 2 | 102.4% | 80 | 0 | 0 |
| 3 | 128% | 80 | 0 | 0 |
| 4 | 153.6% | 80 | 0 | 0 |
| 5 | 171.2% | 80 | 0 | 0 |

**Cooldown: Kibo 6 s / base 17 s / Kibo Arena 12 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 17 s · Kibo vs. CD: 12 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50503202` | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#800\|2#0\|3#0\|7#10000` | `1#960\|2#0\|3#0\|7#10000` | `1#1070\|2#0\|3#0\|7#10000` |

### Seed Blast — Skill

id `505033` · JP 種ブラスト · internal (CN) 爆破种子 · element Wood Attribute

*Skill*  
Fires 1 seed that splits and explodes on hitting an enemy, dealing Wood DMG.

> Fires 1 seed. On hitting an enemy, it splits into smaller seeds that explode. The initial hit deals {0} of ATK as Wood DMG, and the smaller seeds deal {1} of ATK as Wood DMG per 1 hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 15.7%\|6.1% | 45 | 0 | 0 |
| 2 | 18.9%\|7.3% | 45 | 0 | 0 |
| 3 | 23.6%\|9.2% | 45 | 0 | 0 |
| 4 | 28.3%\|11% | 45 | 0 | 0 |
| 5 | 31.5%\|12.2% | 45 | 0 | 0 |

**Cooldown: Kibo 6 s / base 10 s / Kibo Arena 12 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 10 s · Kibo vs. CD: 12 s · mount CD: 10 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50503301` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |
| `50503302` | `1#610\|2#0\|3#0\|7#10000` | `1#730\|2#0\|3#0\|7#10000` | `1#920\|2#0\|3#0\|7#10000` | `1#1100\|2#0\|3#0\|7#10000` | `1#1220\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Foley's Heavy Strike — Co-op Attack

id `50051804` · JP フォーリーの重撃 · internal (CN) 浮浮重击 · element Wood Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1%\|65% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500518009` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50051803` · internal (CN) 宠物大招瞬移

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

### Thorn Field — slot 3

id `50051808` · JP 荊棘の領域 · internal (CN) 荆棘领域 · element Wood Attribute

*Special Skill*  
For a short time, attacks continuously fire seeds at enemies, dealing Wood DMG on hit.

> For 12s, attacks fire 3 seeds at enemies in succession, dealing **131%** of ATK as Wood DMG per 1 seed to enemies hit.

**Cooldown: none · Duration (text): 12 s**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500518013` | `1#4300\|2#0\|7#10000` |

### Thorn Field — Arena Special

id `50051805` · JP 荊棘の領域 · internal (CN) 荆棘领域 · element Wood Attribute

*Special Skill*  
For a short time, attacks continuously fire seeds at enemies. On hit, deals Wood DMG and inflicts "Armor Break". Stacks. "Armor Break": The target takes more DMG.

> For 12s, changes its attack to firing 3 seeds at enemies in succession. Each 1 seed deals Wood DMG equal to 43% of ATK on hit. Also inflicts 2 stacks of "Armor Break" (max 150 stacks, lasts 15s). "Armor Break": The target takes 1% more DMG.

**Cooldown: base 24 s / mounted 8 s · SP 100/460 · Duration (text): 12 s, 15 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500518013` | `1#4300\|2#0\|7#10000` |
| `500518022` | `1#-100\|2#0\|7#10000\|8#500518022\|9#-100` |

## Traits

### Clever and Cute — Trait (fixed)

id `5101514` · JP 利発でかわいい · internal (CN) 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Cooldown: — (passive) · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510151401` | `1#1400\|2#0` |
| `510151402` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Clever_and_Cute.md)

### Trait — Arena Trait (fixed)

id `51020518` · JP 特性 · internal (CN) 森浮浮特性

*Trait*  
Increases this Kibo's ATK based on its distance to the nearest enemy.

> Increases own ATK based on distance to the nearest enemy. The farther away the enemy, the greater the increase, up to 30%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510205181` | `1#1000\|2#0\|7#10000` |
| `510205182` | `1#1000\|2#0\|7#10000` |
| `510205183` | `1#1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020518.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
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
- Recommended: [Compassionate I](../factors/Compassionate_I.md) (`533082`)
- Recommended: [Compassionate II](../factors/Compassionate_II.md) (`533083`)
- Recommended: [Compassionate III](../factors/Compassionate_III.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
