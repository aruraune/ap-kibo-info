# Mimic

JP ミミック · pet id `500602` · unit `220413` · element Dark · tier (petrare) 3 · race Fantasy, Elemental · role Support

> Mimic is a cunning but timid Kibo that lives by possessing treasure chests. It prowls around places where chests appear, diligently scavenging whatever explorers drop along the way. What people dismiss as worthless "Junk" is all part of a treasured collection to Mimic. From time to time, it takes out a piece to admire or play with and lets out a satisfied, eerie laugh.

[← index](../README.md)

## Special Skill

### Gloomy Mist — Special Skill

id `50060201` · JP 仄暗い霧 · internal (CN) 幽幽雾气 · element Dark

*Special Skill*  
Breathes mist that deals continuous Dark DMG to enemies and increases their Dark DMG Taken. Also inflicts "Poison". "Poison": Deals Non-elemental DMG that ignores DEF every 1s.

> Breathes out a mist for 5s. Every 0.5s, it deals {0} of ATK as Dark DMG to enemies inside and increases the Dark DMG they take by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}. Also inflicts "Poison". Enemies that remain in the mist for more than 3s take 1 additional hit of {4} of ATK as Dark DMG. "Poison": Deals Non-elemental DMG equal to {5} of the inflicting Kibo's ATK every 1s, ignoring DEF. Lasts 30s, max 9 stacks.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 76.2%\|1.5%\|0.2%\|7.5%\|148%\|0.4% | 210 | 0 | 0 |
| 2 | 91.5%\|1.5%\|0.3%\|9%\|177.6%\|0.4% | 210 | 0 | 0 |
| 3 | 114.3%\|1.5%\|0.4%\|11.3%\|222%\|0.4% | 210 | 0 | 0 |
| 4 | 137.2%\|1.5%\|0.5%\|13.5%\|266.4%\|0.4% | 210 | 0 | 0 |
| 5 | 152.5%\|1.5%\|0.5%\|15%\|296%\|0.4% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 0.5 s, 1 s, 3 s, 5 s, 30 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500602006` | `1#7620\|2#0\|7#10000` | `1#9150\|2#0\|7#10000` | `1#11430\|2#0\|7#10000` | `1#13720\|2#0\|7#10000` | `1#15250\|2#0\|7#10000` |
| `500602018` | `1#-2308\|2#-750\|7#10000\|8#-150` | `1#-2885\|2#-900\|7#10000\|8#-150` | `1#-3769\|2#-1130\|7#10000\|8#-150` | `1#-4615\|2#-1350\|7#10000\|8#-150` | `1#-5192\|2#-1500\|7#10000\|8#-150` |
| `500602019` | `1#14800\|2#0\|7#10000` | `1#17760\|2#0\|7#10000` | `1#22200\|2#0\|7#10000` | `1#26640\|2#0\|7#10000` | `1#29600\|2#0\|7#10000` |
| `500602035` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` |

## Skills

### Ghostfire Barrage — Skill

id `509006` · JP 幽火連射 · internal (CN) 鬼火连射 · element Dark

*Skill*  
Fires 6 Ghostfire Orbs at enemies, dealing Dark DMG and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Fires 6 slow-moving Ghostfire Orbs at enemies in succession, dealing up to {0} of ATK as Dark DMG on hit and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {1} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {2} of the inflicter's ATK as Dark DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21%\|3.5%\|10.5% | 20 | 0 | 0 |
| 2 | 25.2%\|4.2%\|12.6% | 20 | 0 | 0 |
| 3 | 31.2%\|5.2%\|15.7% | 20 | 0 | 0 |
| 4 | 37.8%\|6.3%\|18.9% | 20 | 0 | 0 |
| 5 | 42%\|7%\|21% | 20 | 0 | 0 |

**Cooldown: Kibo 4 s / base 5 s / Kibo Arena 7.5 s / mounted 8 s · GCD 2 s · Duration (text): 1 s, 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `509002146` | `1#350\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#700\|2#0\|3#0\|7#10000` |
| `509002154` | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `509002155` | `1#350\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#700\|2#0\|3#0\|7#10000` |
| `510002002` | `1#17480\|2#0\|3#0\|7#10000` | `1#20980\|2#0\|3#0\|7#10000` | `1#26220\|2#0\|3#0\|7#10000` | `1#31470\|2#0\|3#0\|7#10000` | `1#34960\|2#0\|3#0\|7#10000` |

### Shadow Barrage — Skill

id `509001` · JP 暗影連射 · internal (CN) 暗影连射 · element Dark

*Skill*  
Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 7.3%\|0%\|0% | 10 | 0 | 0 |
| 2 | 8.7%\|0%\|0% | 10 | 0 | 0 |
| 3 | 10.9%\|0%\|0% | 10 | 0 | 0 |
| 4 | 13.1%\|0%\|0% | 10 | 0 | 0 |
| 5 | 14.6%\|0%\|0% | 10 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 3 s / Kibo Arena 4.5 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 3 s · Kibo vs. CD: 4.5 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701353` | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Mimic's Ambush — Co-op Attack

id `50060203` · JP ミミックの突襲 · internal (CN) 宝箱突袭 · element Dark

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
| `500602003` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50060202` · internal (CN) 宠物大招瞬移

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

### Gloomy Mist — Arena Special

id `50060204` · JP 仄暗い霧 · internal (CN) 幽幽雾气 · element Dark

*Special Skill*  
Breathes mist ahead. Enemies inside take continuous Dark DMG and increased Dark DMG Taken, and are inflicted with "Slow". "Slow": Reduces the target's Movement Speed.

> Continuously breathes mist forward, dealing up to 164% of ATK as Dark DMG to enemies inside and increasing the Dark DMG they take by 20%. Also inflicts "Slow" for 10s. When the mist clears, deals Dark DMG equal to 357% of ATK to enemies still inside. "Slow": Reduces the bearer's Movement Speed by 20%.

**Cooldown: base 24 s / mounted 12 s · SP 100/560 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500602021` | `1#8200\|2#0\|7#10000` |
| `500602023` | `1#35700\|2#0\|7#10000` |
| `500602034` | `1#-2000\|2#0\|7#10000` |

## Traits

### Reverse Conversion — Trait (fixed)

id `5101314` · JP 逆変換 · internal (CN) 逆向转化

Taking damage over time increases this Kibo's ATK by 10% for 15s.

> Taking damage over time increases this Kibo's ATK by 10% for 15s.

**Cooldown: — (passive) · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131401` | `1#1000\|2#0` |

[trait page / other Kibo with it](../traits/Reverse_Conversion.md)

### Trait — Arena Trait (fixed)

id `510200602` · JP 特性 · internal (CN) 宝藏

*Trait*  
While on-field, increases the DEF of allied Kibo on the field. When near death, restores Energy to allied Kibo.

> While on-field, increases DEF of on-field allied Kibo by 15%. When near defeat, restores 100 Energy to allied Kibo.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510468029` | `1#1500\|2#0\|7#10000` |
| `510602014` | `1#100\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_510200602.md)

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
