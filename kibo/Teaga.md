# Teaga

JP ティーガ · pet id `500255` · unit `220369` · element Ice · tier (petrare) 5 · race Unique, Beast · role Attack

> Teaga grow sharp fangs, and faint magic concentrates at the tail to form a pointed icicle. Gray-blue markings fleck their white fur, and their bodies grow slimmer and more supple. Their claws and other parts are still developing, but they already show great agility and hunting skill.

[← index](../README.md)

## Special Skill

### Ice Fang Assault — Special Skill

id `50025501` · JP 氷牙の爆襲 · internal (CN) 冰牙爆袭 · element Ice

*Special Skill*  
Increases this Kibo's CRIT Rate and repeatedly attacks enemies, dealing Ice DMG.

> Gains "CRIT Rate Up (S)", increasing own CRIT Rate by {0} for 16s. Also deals up to {1} of ATK as Ice DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 2.5%\|850%\|3.3% | 155 | 0 | 0 |
| 2 | 2.5%\|1020%\|3.3% | 155 | 0 | 0 |
| 3 | 2.5%\|1275%\|3.3% | 155 | 0 | 0 |
| 4 | 2.5%\|1530%\|3.3% | 155 | 0 | 0 |
| 5 | 2.5%\|1700%\|3.3% | 155 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500255000` | `1#10200\|2#0` | `1#12240\|2#0` | `1#15300\|2#0` | `1#18360\|2#0` | `1#20400\|2#0` |
| `500255002` | `1#10200\|2#0` | `1#12240\|2#0` | `1#15300\|2#0` | `1#18360\|2#0` | `1#20400\|2#0` |
| `500255004` | `1#6800\|2#0` | `1#8160\|2#0` | `1#10200\|2#0` | `1#12240\|2#0` | `1#13600\|2#0` |

## Skills

### Ice Blade Slash — Skill

id `503008` · JP 氷刃斬り · internal (CN) 冰刃斩 · element Ice

*Skill*  
Slashes ahead, dealing Ice DMG to enemies in range.

> Slashes forward, dealing {0} of ATK as Ice DMG to enemies in the area 3 times.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 13.1%\|0%\|0% | 25 | 0 | 0 |
| 2 | 15.7%\|0%\|0% | 25 | 0 | 0 |
| 3 | 19.7%\|0%\|0% | 25 | 0 | 0 |
| 4 | 23.6%\|0%\|0% | 25 | 0 | 0 |
| 5 | 26.2%\|0%\|0% | 25 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 3 s / Kibo Arena 4.5 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 3 s · Kibo vs. CD: 4.5 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701378` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |

### Snow Breath — Skill

id `503072` · JP スノーブレス · internal (CN) 冰雪喷吐 · element Ice

*Skill*  
Breathes icy mist at enemies, dealing Ice DMG on hit.

> Breathes a narrow stream of icy mist at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 91.7%\|0%\|0% | 35 | 0 | 0 |
| 2 | 109.9%\|0%\|0% | 35 | 0 | 0 |
| 3 | 137.9%\|0%\|0% | 35 | 0 | 0 |
| 4 | 165.2%\|0%\|0% | 35 | 0 | 0 |
| 5 | 183.4%\|0%\|0% | 35 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 8 s / Kibo Arena 12 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50307201` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Teaga's Bite — Co-op Attack

id `50025503` · JP ティーガの噛みつき · internal (CN) 尖牙击 · element Ice

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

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
| `500255003` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50025502` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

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

### Ice Fang Assault — Arena Special

id `50025504` · JP 氷牙の爆襲 · internal (CN) 冰牙爆袭 · element Ice

*Special Skill*  
Increases this Kibo's CRIT DMG and repeatedly attacks enemies, dealing Ice DMG.

> Increases own CRIT DMG by 40% for 16s. Also attacks enemies repeatedly, dealing up to 475% of ATK as Ice DMG.

**Cooldown: base 18 s / mounted 12 s · SP 100/510 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500255005` | `1#4000\|2#0\|7#10000` |
| `500255006` | `1#12000\|2#0\|7#10000` |
| `500255007` | `1#15000\|2#0\|7#10000` |
| `500255008` | `1#20500\|2#0\|7#10000` |

## Traits

### Wild Fangs — Trait (fixed)

id `5101211` · JP 野生の牙 · internal (CN) 獠牙

Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

> Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510121101` | `1#3200\|2#0` |

[trait page / other Kibo with it](../traits/Wild_Fangs.md)

### Trait — Arena Trait (fixed)

id `5102256` · JP 特性 · internal (CN) 冰牙

*Trait*  
Inflicts "Chill" when dealing DMG to an enemy. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Dealing DMG to an enemy inflicts 3 stacks of "Chill" (cooldown: 0.2s). "Chill": At 10 stacks, becomes "Freeze". "Freeze": The target cannot act.

**Cooldown: — (passive) · Duration (text): 0.2 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_5102256.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce I](../factors/Fierce_I.md) (`532050`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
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
