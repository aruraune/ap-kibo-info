# Inkchalk Haunt

JP 黒白無安 · pet id `500558` · unit `220382` · element Dark · tier (petrare) 4 · race Fantasy, Spirit · role Support

> Just as when they were young, the two halves of an Inkchalk Haunt can't stray far from each other. They favor the Dark element, so they often linger in dim places, hunting for "malice" to feed on. Perhaps that's why their faces have grown gloomy over time. They still can't figure out why intelligent folk are growing more afraid of them. Sometimes they try to put on a friendly face, only to make the other person cry even harder...

[← index](../README.md)

## Special Skill

### Soul-Draining Barrier — Special Skill

id `50055801` · JP 吸魂結界 · internal (CN) 摄灵领域 · element Dark

*Special Skill*  
Deals Dark DMG to nearby enemies multiple times and increases all allies' CRIT DMG. Also grants all allies 1 Dark Mark.

> Creates a field that deals up to {0} of ATK as Dark DMG to enemies in range. Also increases all allies' CRIT DMG by {1} for 16s. The bonus increases by {2} per 10% of this Kibo's base CRIT Rate, up to {3}. Grants all allies 1 Dark Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 88.5%\|1.5%\|0.9%\|7.5% | 350 | 0 | 0 |
| 2 | 106.2%\|1.5%\|1.1%\|9% | 350 | 0 | 0 |
| 3 | 133%\|1.5%\|1.4%\|11.3% | 350 | 0 | 0 |
| 4 | 159.3%\|1.5%\|1.7%\|13.5% | 350 | 0 | 0 |
| 5 | 177%\|1.5%\|1.9%\|15% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500558000` | `1#1450\|2#0\|7#10000` | `1#1740\|2#0\|7#10000` | `1#2180\|2#0\|7#10000` | `1#2610\|2#0\|7#10000` | `1#2900\|2#0\|7#10000` |
| `500558001` | `1#1600\|2#0\|7#10000` | `1#1920\|2#0\|7#10000` | `1#2400\|2#0\|7#10000` | `1#2880\|2#0\|7#10000` | `1#3200\|2#0\|7#10000` |
| `500558019` | `1#857\|2#750\|7#10000\|8#150` | `1#1071\|2#900\|7#10000\|8#150` | `1#1400\|2#1130\|7#10000\|8#150` | `1#1714\|2#1350\|7#10000\|8#150` | `1#1929\|2#1500\|7#10000\|8#150` |

## Skills

### Shadow Blast — Skill

id `509005` · JP 暗影爆破 · internal (CN) 暗影爆破 · element Dark

*Skill*  
Fires 1 large shadow ball at enemies, dealing Dark DMG. Then creates a shadow vortex that draws in nearby enemies and deals Dark DMG.

> Fires 1 large shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit. Also creates a shadow vortex that pulls nearby enemies in, then explodes and deals {1} of ATK as Dark DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 34.1%\|51.1%\|0% | 75 | 0 | 0 |
| 2 | 40.9%\|61.4%\|0% | 75 | 0 | 0 |
| 3 | 51.1%\|76.7%\|0% | 75 | 0 | 0 |
| 4 | 61.4%\|92%\|0% | 75 | 0 | 0 |
| 5 | 68.2%\|102.3%\|0% | 75 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 16 s / Kibo Arena 24 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 16 s · Kibo vs. CD: 24 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50900803` | `1#3410\|2#0\|3#0\|7#10000` | `1#4090\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#6820\|2#0\|3#0\|7#10000` |
| `50900804` | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#7670\|2#0\|3#0\|7#10000` | `1#9200\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` |

### Shadow Might — Skill

id `509002` · JP 暗影の巨力 · internal (CN) 暗影巨力 · element Dark

*Skill*  
Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0%\|0% | 35 | 0 | 0 |
| 2 | 62.9%\|0%\|0% | 35 | 0 | 0 |
| 3 | 78.7%\|0%\|0% | 35 | 0 | 0 |
| 4 | 94.4%\|0%\|0% | 35 | 0 | 0 |
| 5 | 104.9%\|0%\|0% | 35 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 8 s / Kibo Arena 12 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701354` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Power of Inkchalk Haunt — Co-op Attack

id `50055803` · JP 黒白無安の力 · internal (CN) 无安之力 · element Dark

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
| `500558003` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50055802` · internal (CN) 宠物大招瞬移 · element Dark

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2186572145362176 — World skill: Attack

id `509101` · JP 2186572145362176 · internal (CN) 暗-解密技能 · element Dark

*Skill*  
**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.01 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.01 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006945258636544 — World skill: Mining

id `700109` · JP 3006945258636544 · internal (CN) 关卡-沟通-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007374755366144 — World skill: Swift Step

id `700209` · JP 3007374755366144 · internal (CN) 关卡-开心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007804252095744 — slot 506

id `700309` · JP 3007804252095744 · internal (CN) 关卡-伤心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Dark Star — Skill

id `5090012` · JP 暗星 · internal (CN) 暗星 · element Dark

*Skill*  
Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal (CN) 暗影巨力 · element Dark

*Skill*  
Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 5 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 5 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Soul-Draining Barrier — Arena Special

id `50055804` · JP 吸魂結界 · internal (CN) 摄灵领域 · element Dark

*Special Skill*  
Deals Dark DMG to nearby enemies multiple times and restores HP to allied Kibo.

> Creates a field, dealing Dark DMG equal to 55% of ATK to enemies inside up to 5 times. Also heals allied Kibo 5 times, restoring HP equal to 30% of this Kibo's ATK per 1 heal.

**Cooldown: base 24 s / mounted 12 s · SP 100/560**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500558009` | `1#5500\|2#0\|7#10000` |
| `500558012` | `1#2800\|2#0\|7#10000` |
| `500558018` | `1#3000\|2#0\|7#10000` |

## Traits

### Ghostfire — Trait (fixed)

id `5101317` · JP 幽火 · internal (CN) 幽火

Increases all allies' CRIT Rate by 9.5%.

> Increases all allies' CRIT Rate by 9.5%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131701` | `1#950\|2#0` |

[trait page / other Kibo with it](../traits/Ghostfire.md)

### Trait — Arena Trait (fixed)

id `510200750` · JP 特性 · internal (CN) 恶灵转换

*Trait*  
While on-field, grants a shield when an allied Kibo at full HP receives healing. While off-field, continuously restores this Kibo's Energy.

> While on-field, when an allied Kibo at full HP receives healing, grants a shield equal to 7% of that Kibo's Max HP. The shield lasts 10s. Can trigger up to 1 time every 5s. While off-field, restores 25 own Energy per second.

**Cooldown: — (passive) · Duration (text): 5 s, 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510468027` | `1#700\|2#10000\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_510200750.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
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
