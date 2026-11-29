# Ur

JP ウル · pet id `500072` · unit `220232` · element Ice · tier (petrare) 4 · race Unique, Beast · role Attack · special

> A brave, powerful Luporime. Ur grew up in Charlulu Village alongside the hunter Terara, and the two share a deep bond. Bold and fearless, Ur never shrinks from danger and is a loyal companion you can count on.

[← index](../README.md)

## Special Skill

### Frost Dash — Special Skill

id `50007201` · JP フロストダッシュ · internal (CN) 极寒冲刺 · element Ice

*Special Skill*  
Increases this Kibo's DEF Penetration, then roars and charges forward, dealing Ice DMG and inflicting "Freeze". "Freeze": The target cannot act.

> Gains "DEF Penetration (S)", increasing own DEF Penetration by {0} for 16s. Then roars, dealing up to {1} of ATK as Ice DMG to nearby enemies. Charges at enemies, dealing up to {2} of ATK as Ice DMG and inflicting "Freeze" for 4s. "Freeze": The target cannot act.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 4%\|208.8%\|208.8% | 210 | 0 | 0 |
| 2 | 4%\|250.8%\|250.8% | 210 | 0 | 0 |
| 3 | 4%\|313.2%\|313.2% | 210 | 0 | 0 |
| 4 | 4%\|376%\|375.9% | 210 | 0 | 0 |
| 5 | 4%\|417.6%\|417.9% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 4 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500072001` | `1#6960\|2#0\|7#10000` | `1#8360\|2#0\|7#10000` | `1#10440\|2#0\|7#10000` | `1#12530\|2#0\|7#10000` | `1#13930\|2#0\|7#10000` |
| `500072002` | `1#5220\|2#0\|7#10000` | `1#6270\|2#0\|7#10000` | `1#7830\|2#0\|7#10000` | `1#9400\|2#0\|7#10000` | `1#10440\|2#0\|7#10000` |

## Skills

### Ice Pillar Barrage — Skill

id `503004` · JP 氷柱連射 · internal (CN) 冰矛连射 · element Ice

*Skill*  
Fires several ice pillars at the target, dealing Ice DMG.

> Fires 14 ice pillars in succession at the target. Each 1 pillar deals {0} of ATK as Ice DMG to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17.5%\|0%\|0% | 115 | 0 | 0 |
| 2 | 21%\|0%\|0% | 115 | 0 | 0 |
| 3 | 26.2%\|0%\|0% | 115 | 0 | 0 |
| 4 | 31.5%\|0%\|0% | 115 | 0 | 0 |
| 5 | 35%\|0%\|0% | 115 | 0 | 0 |

**Cooldown: Kibo 4 s / base 8 s / Kibo Arena 12 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701371` | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

### Freeze Laser — Skill

id `503073` · JP 凍結レーザー · internal (CN) 冰冻光线 · element Ice

*Skill*  
Fires a continuous, long beam at enemies, dealing Ice DMG on hit.

> Fires a continuous long beam at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 127.8%\|0%\|0% | 75 | 0 | 0 |
| 2 | 153.6%\|0%\|0% | 75 | 0 | 0 |
| 3 | 192%\|0%\|0% | 75 | 0 | 0 |
| 4 | 229.8%\|0%\|0% | 75 | 0 | 0 |
| 5 | 255.6%\|0%\|0% | 75 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 16 s / Kibo Arena 24 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 16 s · Kibo vs. CD: 24 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50307301` | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3200\|2#0\|3#0\|7#10000` | `1#3830\|2#0\|3#0\|7#10000` | `1#4260\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Ur Slash — Co-op Attack

id `50007204` · JP ウルの斬撃 · internal (CN) 乌尔斩击 · element Ice

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Slashes the enemy, dealing {0} of ATK as Ice DMG and heavy damage to its Posture Gauge.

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
| `500072007` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Luporime Charge — Mounted Skill

id `50007205` · JP フィンヴォルフの突撃 · internal (CN) 乌尔-宠物坐骑技能 · element Ice

*Mounted Skill*  
Charges forward quickly, dealing up to {0} of ATK as Ice DMG to enemies and inflicting "Freeze" for 3s. "Freeze": The target cannot act.

> Charges forward quickly, dealing up to **366.7%** of ATK as Ice DMG to enemies and inflicting "Freeze" for 3s. "Freeze": The target cannot act.

**Cooldown: Kibo 10 s / base 12 s / Kibo Arena 10 s / mounted 12 s · GCD 6 s · Duration (text): 3 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 10 s · CD: 12 s · Kibo vs. CD: 10 s · mount CD: 12 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 501 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500072011` | `1#3000\|2#0\|7#10000` |
| `500072015` | `1#3670\|2#0\|7#10000` |
| `500072016` | `1#7330\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50007203` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 50002207 — slot 401

id `50002207`

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 10.0 · cast priority: 1

### 2160802341586176 — World skill: Attack

id `503101` · JP 2160802341586176 · internal (CN) 冰-解密技能 · element Ice

*Skill*  
Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006932373734656 — World skill: Mining

id `700106` · JP 3006932373734656 · internal (CN) 关卡-沟通-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 3007361870464256 — World skill: Swift Step

id `700206` · JP 3007361870464256 · internal (CN) 关卡-开心-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 3007791367193856 — slot 506

id `700306` · JP 3007791367193856 · internal (CN) 关卡-伤心-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal (CN) 冰锥 · element Ice

*Skill*  
Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal (CN) 冰矛 · element Ice

*Skill*  
Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Frost Dash — Arena Special

id `50007210` · JP フロストダッシュ · internal (CN) 极寒冲刺 · element Ice

*Special Skill*  
Roars and charges forward, dealing Ice DMG to enemies and inflicting "Freeze". "Freeze": The target cannot act.

> Roars and charges forward, dealing Ice DMG equal to 514% of ATK to enemies and inflicting "Freeze" for 3s. "Freeze": The bearer cannot act.

**Cooldown: base 5 s / mounted 12 s · SP 100/510 · Duration (text): 3 s**

**Logic** — logic type (6 = passive): 0 · CD: 5 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500072012` | `1#19000\|2#0\|7#10000` |
| `500072013` | `1#32400\|2#0\|7#10000` |
| `500072014` | `1#3000\|2#0\|7#10000` |

## Traits

### Hunter's Nose — Trait (fixed)

id `5101209` · JP ハンターの嗅覚 · internal (CN) 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510120901` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Hunters_Nose.md)

### Trait — Arena Trait (fixed)

id `51020072` · JP 特性 · internal (CN) 霜爪

*Trait*  
Increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field.

> Increases own ATK by 10%. While off-field, restores 25 Energy to self every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200721` | `1#1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020072.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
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
