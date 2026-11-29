# Cobaltag

JP コボルターグ · pet id `500715` · unit `220454` · element Ice, Earth · tier (petrare) 4 · race Unique, Beast · role Support

> The Cobaltag has a calm personality and no longer bumps into various places like in his youth, staying in specific veins for long. Like an experienced 'field supervisor,' he commands the group of sapits and sapirus to divide tasks. Signals are conveyed through low rumbling sounds and the high, clear sound of thorns rubbing together. Furthermore, his spinning rock skills are mastered, capable of forging small tunnels almost entirely with his own power.

[← index](../README.md)

## Special Skill

### Cobaltag rotation — Special Skill

id `50071501` · JP コボルターグの回旋 · internal (CN) 蓝晶旋转 · element Ice

*Special Skill*  
Attacks enemies for Ice DMG and inflicts "Blue Crystal". "Blue Crystal": Reduces the target's ATK.

> Spins forward, attacking and releasing icicles. Deals up to {0} of ATK as Ice DMG to enemies hit. At the farthest point, unleashes a burst that deals {1} of ATK as Ice DMG. The icicles stay on the ground for 5s and deal {2} of ATK as Ice DMG per 1 icicle on hit, inflicting "Blue Crystal". "Blue Crystal": Reduces the target's ATK by {3}, plus {4} for every 100 base ATK of the inflicting Kibo, up to {5}, for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 424.8%\|121.3%\|133.5%\|1.5%\|0.2%\|7.5% | 350 | 0 | 0 |
| 2 | 509.6%\|145.6%\|160.2%\|1.5%\|0.3%\|9% | 350 | 0 | 0 |
| 3 | 637.2%\|182%\|200.2%\|1.5%\|0.4%\|11.3% | 350 | 0 | 0 |
| 4 | 764.4%\|218.4%\|240.2%\|1.5%\|0.5%\|13.5% | 350 | 0 | 0 |
| 5 | 849.2%\|242.7%\|266.9%\|1.5%\|0.5%\|15% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 5 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500715000` | `1#10620\|2#0` | `1#12740\|2#0` | `1#15930\|2#0` | `1#19110\|2#0` | `1#21230\|2#0` |
| `500715001` | `1#13350\|2#0` | `1#16020\|2#0` | `1#20020\|2#0` | `1#24020\|2#0` | `1#26690\|2#0` |
| `500715020` | `1#12130\|2#0` | `1#14560\|2#0` | `1#18200\|2#0` | `1#21840\|2#0` | `1#24270\|2#0` |
| `500715021` | `1#-2308\|2#-750\|7#10000\|8#-150` | `1#-2885\|2#-900\|7#10000\|8#-150` | `1#-3769\|2#-1130\|7#10000\|8#-150` | `1#-4615\|2#-1350\|7#10000\|8#-150` | `1#-5192\|2#-1500\|7#10000\|8#-150` |

## Skills

### Ice Pillar Trap — Skill

id `503081` · JP 氷柱トラップ · internal (CN) 冰刺陷阱 · element Ice

*Skill*  
Suspends several small icicles around the enemy. They linger briefly and deal Ice DMG on hit.

> Suspends 3 small icicles around enemies. They linger briefly and deal {0} of ATK as Ice DMG per 1 icicle that hits.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 26.2%\|0%\|0% | 35 | 0 | 0 |
| 2 | 31.5%\|0%\|0% | 35 | 0 | 0 |
| 3 | 39.3%\|0%\|0% | 35 | 0 | 0 |
| 4 | 47.2%\|0%\|0% | 35 | 0 | 0 |
| 5 | 52.4%\|0%\|0% | 35 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 8 s / Kibo Arena 12 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50308101` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

### Bouncing Snowball — Skill

id `503033` · JP 雪玉跳飛 · internal (CN) 雪球弹射 · element Ice

*Skill*  
Throws 1 Giant Snowball at the enemy. It bounces on the ground up to 3 times before disappearing, scattering small snowballs on each bounce. Both sizes of snowball deal Ice DMG on hit.

> Throws 1 Giant Snowball at the enemy. It bounces up to 3 times before disappearing, releasing 8 small snowballs on each bounce. The Giant Snowball deals up to {0} of ATK as Ice DMG on hit. Small snowballs deal {1} of ATK as Ice DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 42.6%\|6.1%\|0% | 75 | 0 | 0 |
| 2 | 51.1%\|7.3%\|0% | 75 | 0 | 0 |
| 3 | 63.9%\|9.1%\|0% | 75 | 0 | 0 |
| 4 | 76.7%\|11%\|0% | 75 | 0 | 0 |
| 5 | 85.2%\|12.2%\|0% | 75 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 16 s / Kibo Arena 18 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 16 s · Kibo vs. CD: 18 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50303301` | `1#4260\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` | `1#6390\|2#0\|3#0\|7#10000` | `1#7670\|2#0\|3#0\|7#10000` | `1#8520\|2#0\|3#0\|7#10000` |
| `50303302` | `1#610\|2#0\|3#0\|7#10000` | `1#730\|2#0\|3#0\|7#10000` | `1#910\|2#0\|3#0\|7#10000` | `1#1100\|2#0\|3#0\|7#10000` | `1#1220\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Cobaltag's Charge — Co-op Attack

id `50071503` · JP コボルターグの突撃 · internal (CN) 蓝晶突击 · element Ice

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
| `500715019` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 蓝晶刺—瞬移 — Blink (helper)

id `50071502` · internal (CN) 蓝晶刺—瞬移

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

### Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal (CN) 冰锥 · element Ice

*Skill*  
Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Stone Throw — Skill

id `5060012` · JP 投石 · internal (CN) 投石 · element Earth

*Skill*  
Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Cobaltag rotation — Arena Special

id `50071504` · JP コボルターグの回旋 · internal (CN) 蓝晶旋转 · element Ice

*Special Skill*  
Attacks enemies, dealing Ice DMG and inflicting "Freeze". "Freeze": The target cannot act.

> Spins forward, attacking and releasing icicles. Deals up to 407% of ATK as Ice DMG to enemies hit. Icicles linger on the ground for 5s. On hit, each icicle deals Ice DMG equal to 182% of ATK and inflicts "Freeze" for 3s. "Freeze": The bearer cannot act.

**Cooldown: base 24 s / mounted 12 s · SP 100/600 · Duration (text): 3 s, 5 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 600 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500715022` | `1#16500\|2#0\|7#10000` |
| `500715023` | `1#18200\|2#0\|7#10000` |
| `500715025` | `1#24200\|2#0\|7#10000` |
| `500715026` | `1#-500\|2#0\|7#10000` |

## Traits

### Charge Crystal — Trait (fixed)

id `5101304` · JP チャージ結晶 · internal (CN) 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Cooldown: — (passive) · Duration (text): 30 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510130402` | `1#130\|2#0` |

[trait page / other Kibo with it](../traits/Charge_Crystal.md)

### Trait — Arena Trait (fixed)

id `51020715` · JP 特性 · internal (CN) 冰刺护甲

*Trait*  
When taking DMG, deals Ice DMG to nearby enemies and inflicts "Frostbite". "Frostbite": Reduces the target's Healing Received. Stacks.

> When taking DMG, deals Ice DMG equal to 50% of ATK to nearby enemies and inflicts 5 stacks of "Frostbite". Can trigger up to 1 time every 5s. "Frostbite": Reduces the bearer's Healing Received by 1.6% per 1 stack. Lasts 12s, max 50 stacks.

**Cooldown: — (passive) · Duration (text): 5 s, 12 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510203563` | `1#-160\|2#0\|7#10000` |
| `510207152` | `1#600\|2#10000\|7#10000` |
| `510207154` | `1#5000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020715.md)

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
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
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

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
