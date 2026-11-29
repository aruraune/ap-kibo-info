# Boaraga

JP ボアラーガ · pet id `500025` · unit `200169` · element Lightning, Earth · tier (petrare) 5 · race Unique, Beast · role Support

Variant name: Variant Boaraga

> An omnivorous Kibo found all over the world. Its round body, odd horn at the front of its head, and distinctive mane down its back give Boaraga a rowdy look.

[← index](../README.md)

## Special Skill

### Raga's Charge — Special Skill

id `50002504` · JP ラーガの猛進 · internal (CN) 拉加冲锋 · element Lightning

*Special Skill*  
Charges forward continuously, dealing Lightning DMG to enemies and increasing all allies' Lightning DMG.

> Cloaks itself in lightning and rushes forward, dealing up to {0} of ATK as Lightning DMG to enemies. Increases all allies' Lightning DMG by {1}, plus {2} for every 100 base EX Power this Kibo has, up to {3}, for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1159.8%\|2.1%\|0.6%\|10.5% | 265 | 0 | 0 |
| 2 | 1391.4%\|2.1%\|0.7%\|12.6% | 265 | 0 | 0 |
| 3 | 1739.4%\|2.1%\|0.9%\|15.8% | 265 | 0 | 0 |
| 4 | 2087.4%\|2.1%\|1.1%\|18.9% | 265 | 0 | 0 |
| 5 | 2319.6%\|2.1%\|1.3%\|21% | 265 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 8 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `400061024` | `1#19330\|2#0\|7#10000` | `1#23190\|2#0\|7#10000` | `1#28990\|2#0\|7#10000` | `1#34790\|2#0\|7#10000` | `1#38660\|2#0\|7#10000` |
| `500025006` | `1#19330\|2#0\|7#10000` | `1#23190\|2#0\|7#10000` | `1#28990\|2#0\|7#10000` | `1#34790\|2#0\|7#10000` | `1#38660\|2#0\|7#10000` |
| `500025022` | `1#5600\|2#1050\|7#10000\|8#210` | `1#7000\|2#1260\|7#10000\|8#210` | `1#9133\|2#1580\|7#10000\|8#210` | `1#11200\|2#1890\|7#10000\|8#210` | `1#12600\|2#2100\|7#10000\|8#210` |

## Skills

### Triple Lightning Beam — Skill

id `507032` · JP 三重雷光 · internal (CN) 三重雷束 · element Lightning

*Skill*  
Fires 3 parallel lightning beams, dealing Lightning DMG to enemies hit.

> Fires 3 parallel lightning beams, dealing {0} of ATK as Lightning DMG per 1 beam that hits an enemy.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4% | 45 | 0 | 0 |
| 2 | 63% | 45 | 0 | 0 |
| 3 | 78.6% | 45 | 0 | 0 |
| 4 | 94.4% | 45 | 0 | 0 |
| 5 | 104.8% | 45 | 0 | 0 |

**Cooldown: Kibo 10 s / base 10 s / Kibo Arena 10 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 10 s · CD: 10 s · Kibo vs. CD: 10 s · mount CD: 10 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50703201` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

### 3x Lightning Bolt — Skill

id `507042` · JP 3連落雷 · internal (CN) 滚滚落雷 · element Lightning

*Skill*  
Calls down 3 lightning bolts in succession ahead, dealing Lightning DMG to enemies in range per 1 bolt.

> Calls down 3 lightning bolts in succession ahead, dealing up to {0} of ATK as Lightning DMG to enemies in range per 1 bolt.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4% | 45 | 0 | 0 |
| 2 | 63% | 45 | 0 | 0 |
| 3 | 78.6% | 45 | 0 | 0 |
| 4 | 94.4% | 45 | 0 | 0 |
| 5 | 104.8% | 45 | 0 | 0 |

**Cooldown: Kibo 10 s / base 10 s / Kibo Arena 10 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 10 s · CD: 10 s · Kibo vs. CD: 10 s · mount CD: 10 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50704201` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Boaraga's Fierce Strike — Co-op Attack

id `50002515` · JP ボアラーガ猛撃 · internal (CN) 加拉猛击 · element Lightning

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Lightning DMG and heavy damage to its Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · self CD: 5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500025013` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Earthshaker — Mounted Skill

id `50002507` · JP 地鳴らし · internal (CN) 宠物坐骑技能 · element Earth

*Mounted Skill*  
Sends a shockwave forward, dealing up to {0} of ATK as Earth DMG to enemies in the area. Deals 3600 DMG to minerals.

> Sends a shockwave forward, dealing up to **407.1%** of ATK as Earth DMG to enemies in the area. Deals 3600 DMG to minerals.

**Cooldown: Kibo 4 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 504 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500025019` | `1#13570\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50002503` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 转身 — slot 401

id `50002505` · internal (CN) 转身

**Cooldown: Kibo 0.05 s / base 0.1 s / Kibo Arena 0.1 s / mounted 0.05 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.05 s · CD: 0.1 s · Kibo vs. CD: 0.1 s · mount CD: 0.05 s · GCD: 6 s · target type: 3 · lock range: 20.0 · cast priority: 1

### 2177982210770176 — World skill: Attack

id `507101` · JP 2177982210770176 · internal (CN) 雷-解密技能 · element Lightning

*Skill*  
Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 拉加野猪-家园摸摸 — slot 50206

id `50002516` · internal (CN) 拉加野猪-家园摸摸

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 1 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 1 s · self CD: 5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006928078767360 — World skill: Mining

id `700105` · JP 3006928078767360 · internal (CN) 关卡-沟通-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007357575496960 — World skill: Swift Step

id `700205` · JP 3007357575496960 · internal (CN) 关卡-开心-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007787072226560 — slot 506

id `700305` · JP 3007787072226560 · internal (CN) 关卡-伤心-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 2174073790530816 — slot 507

id `506191` · JP 2174073790530816 · internal (CN) 地-解密技能 · element Earth

*Skill*  
Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3006923783800064 — slot 508

id `700104` · JP 3006923783800064 · internal (CN) 关卡-沟通-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Rock Spike — Skill

id `5060011` · JP 岩錐 · internal (CN) 岩锥 · element Earth

*Skill*  
Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `506001101` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` |

### Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal (CN) 爆裂雷弹 · element Lightning

*Skill*  
Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Raga's Charge — Arena Special

id `50002509` · JP ラーガの猛進 · internal (CN) 拉加冲锋 · element Lightning

*Special Skill*  
Grants this Kibo a shield, then cloaks itself in lightning and charges forward, dealing Lightning DMG to enemies. It explodes at the end of the charge, dealing Lightning DMG to nearby enemies. Also summons several slow-moving Lightning Orbs that deal Lightning DMG on hit.

> Gains a shield equal to 5% of Max HP for 10s. Then charges forward wreathed in lightning, dealing Lightning DMG equal to 157% of ATK. Explodes at the end, dealing Lightning DMG equal to 157% of ATK to nearby enemies. Also summons several slow-moving Thunder Balls for 5s. Each deals Lightning DMG equal to 18% of ATK on hit.

**Cooldown: base 18 s / mounted 8 s · SP 100/510 · Duration (text): 5 s, 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500025025` | `1#15700\|2#0\|7#10000` |
| `500025026` | `1#500\|2#10000\|7#10000` |
| `500025027` | `1#1800\|2#0\|7#10000` |

## Traits

### Elemental Horns — Trait (fixed)

id `5101221` · JP 元素の角 · internal (CN) 元素之角

Increases this Kibo's All Elemental DMG dealt by 14%.

> Increases this Kibo's All Elemental DMG dealt by 14%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510122101` | `1#1400\|2#0` |
| `510122102` | `1#1400\|2#0` |
| `510122103` | `1#1400\|2#0` |
| `510122104` | `1#1400\|2#0` |
| `510122105` | `1#1400\|2#0` |
| `510122106` | `1#1400\|2#0` |
| `510122107` | `1#1400\|2#0` |
| `510122108` | `1#1400\|2#0` |
| `510122109` | `1#1400\|2#0` |
| `510122110` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Elemental_Horns.md)

### Trait — Arena Trait (fixed)

id `51020231` · JP 特性 · internal (CN) 静电表皮

*Trait*  
Increases this Kibo's CRIT Rate. The first time HP drops below 50%, gains a shield, increases this Kibo's CRIT Rate further, and reduces DMG taken. Continuously restores this Kibo's Energy while off-field.

> Increases own CRIT Rate by 5%. The first time own HP drops below 50%, gains a shield equal to 10% of Max HP for 10s. Also gains another 5% CRIT Rate and takes 5% less DMG. While off-field, restores 25 own Energy per second.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510202311` | `1#500\|2#0\|7#10000` |
| `510202313` | `1#1000\|2#10000\|7#10000` |
| `510202314` | `1#500\|2#0\|7#10000` |
| `510202315` | `1#500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020231.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Steady I](../factors/Steady_I.md) (`532062`)
- Innate factor pool: [Steady II](../factors/Steady_II.md) (`532063`)
- Innate factor pool: [Steady III](../factors/Steady_III.md) (`532064`)
- Innate factor pool: [Proactive I](../factors/Proactive_I.md) (`532059`)
- Innate factor pool: [Proactive II](../factors/Proactive_II.md) (`532060`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
