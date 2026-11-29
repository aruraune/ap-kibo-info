# Harcha

JP ハーチャ · pet id `500120` · unit `200084` · element Wind · tier (petrare) 2 · race Common · role Attack

Variant name: Variant Harcha

> Harcha is obedient, sturdy, and clever. It understands simple words and enjoys eavesdropping on conversations among the sapient peoples. Quick on its feet and with plenty of stamina, it has very little fighting ability and may panic when danger closes in.

[← index](../README.md)

## Special Skill

### Harcha's Charge — Special Skill

id `50012002` · JP ハーチャの突撃 · internal (CN) 哈加冲锋 · element Wind

*Special Skill*  
Rams forward, dealing Wind DMG to enemies. Consumes 1 Wind Mark to deal EX DMG 1 time.

> Dashes forward and rams enemies, dealing up to {0} of ATK as Wind DMG. Consumes 1 Wind Mark to deal EX DMG 1 time.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1628.9% | 280 | 0 | 0 |
| 2 | 1954.4% | 280 | 0 | 0 |
| 3 | 2443% | 280 | 0 | 0 |
| 4 | 2931.6% | 280 | 0 | 0 |
| 5 | 3257.8% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500120002` | `1#23270\|2#0\|7#10000` | `1#27920\|2#0\|7#10000` | `1#34900\|2#0\|7#10000` | `1#41880\|2#0\|7#10000` | `1#46540\|2#0\|7#10000` |

## Skills

### Gale Slash — Skill

id `504002` · JP 烈風斬り · internal (CN) 凛风斩 · element Wind

*Skill*  
Slashes forward, dealing Wind DMG to enemies in the area.

> Slashes forward, dealing {0} of ATK as Wind DMG to enemies in a cone 3 times.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 13.1%\|0%\|0% | 25 | 0 | 0 |
| 2 | 15.7%\|0%\|0% | 25 | 0 | 0 |
| 3 | 19.7%\|0%\|0% | 25 | 0 | 0 |
| 4 | 23.6%\|0%\|0% | 25 | 0 | 0 |
| 5 | 26.2%\|0%\|0% | 25 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 3 s / Kibo Arena 6 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 3 s · Kibo vs. CD: 6 s · mount CD: 3 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701303` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |

### Gale Charge — Skill

id `504004` · JP 烈風の突撃 · internal (CN) 狂风冲击 · element Wind

*Skill*  
Charges forward, dealing Wind DMG to enemies in its path.

> Charges forward, dealing total {0} of ATK as Wind DMG to enemies in its path.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 174.9%\|0%\|0% | 115 | 0 | 0 |
| 2 | 209.7%\|0%\|0% | 115 | 0 | 0 |
| 3 | 262.2%\|0%\|0% | 115 | 0 | 0 |
| 4 | 314.7%\|0%\|0% | 115 | 0 | 0 |
| 5 | 349.5%\|0%\|0% | 115 | 0 | 0 |

**Cooldown: Kibo 4 s / base 8 s / Kibo Arena 6 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 8 s · Kibo vs. CD: 6 s · mount CD: 8 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701305` | `1#5830\|2#0\|3#0\|7#10000` | `1#6990\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` | `1#11650\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Harcha's Tail Attack — Co-op Attack

id `50012004` · JP ハーチャの尻尾攻撃 · internal (CN) 哈加甩尾 · element Wind

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Sweeps through enemies, dealing {0} of ATK as Wind DMG and heavy damage to their Posture Gauges.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500120004` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Vigor Dash — Mounted Skill

id `50012005` · JP 活力ダッシュ · internal (CN) 宠物坐骑技能 · element Wind

*Mounted Skill*  
Draws on its vitality to increase this Kibo's Movement Speed by 10% for 10s.

> Draws on its vitality to increase this Kibo's Movement Speed by 10% for 10s.

**Cooldown: Kibo 4 s / base 24 s / Kibo Arena 36 s / mounted 24 s · GCD 2 s · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 9 · Kibo CD (default): 4 s · CD: 24 s · Kibo vs. CD: 36 s · mount CD: 24 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 505 · cast priority: 4

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50012003` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2165097308882176 — World skill: Attack

id `504101` · JP 2165097308882176 · internal (CN) 风-解密技能 · element Wind

*Skill*  
Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006919488832768 — World skill: Mining

id `700103` · JP 3006919488832768 · internal (CN) 关卡-沟通-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007348985562368 — World skill: Swift Step

id `700203` · JP 3007348985562368 · internal (CN) 关卡-开心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007778482291968 — slot 506

id `700303` · JP 3007778482291968 · internal (CN) 关卡-伤心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Wind Shot — Skill

id `5040012` · JP 風弾 · internal (CN) 风弹 · element Wind

*Skill*  
Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown: Kibo 1 s / base 5 s / Kibo Arena 3 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 5 s · Kibo vs. CD: 3 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Wind Blade — Skill

id `5040013` · JP 風刃 · internal (CN) 风刃 · element Wind

*Skill*  
Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Harcha's Charge — Arena Special

id `50012006` · JP ハーチャの突撃 · internal (CN) 哈加冲锋 · element Wind

*Special Skill*  
Charges forward and rams enemies, dealing Wind DMG on hit.

> Dashes forward and rams enemies, dealing up to 696% of ATK as Wind DMG to enemies in its path.

**Cooldown: base 24 s / mounted 12 s · SP 100/470**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 470 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500120007` | `1#17400\|2#0\|7#10000` |

## Traits

### Wild Bite — Trait (fixed)

id `5101210` · JP 野性の咬撃 · internal (CN) 野性撕咬

Grants this Kibo 7% Lifesteal.

> Grants this Kibo 7% Lifesteal.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510121001` | `1#700\|2#0` |

[trait page / other Kibo with it](../traits/Wild_Bite.md)

### Trait — Arena Trait (fixed)

id `51020360` · JP 特性 · internal (CN) 吸收

*Trait*  
Reduces this Kibo's Max HP and increases its ATK. Restores its HP when it deals DMG.

> Reduces own Max HP by 10% and increases ATK by 10%. After dealing DMG to enemies, recovers HP equal to 3% of the DMG dealt.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `51020178` | `1#300\|2#0\|7#10000` |
| `510203601` | `1#-1000\|2#0\|7#10000` |
| `510203602` | `1#1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020360.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Jovial I](../factors/Jovial_I.md) (`532044`)
- Innate factor pool: [Jovial II](../factors/Jovial_II.md) (`532045`)
- Innate factor pool: [Jovial III](../factors/Jovial_III.md) (`532046`)
- Innate factor pool: [Focused I](../factors/Focused_I.md) (`532053`)
- Innate factor pool: [Focused II](../factors/Focused_II.md) (`532054`)
- Innate factor pool: [Focused III](../factors/Focused_III.md) (`532055`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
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
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
