# Gayak

JP ガヤック · pet id `500134` · unit `200010` · element Earth · tier (petrare) 3 · race Unique, Beast · role Support

Variant name: Variant Gayak

> A large herbivorous Kibo found in many habitats. Gayak are docile but have enormous appetites. They're as strong as they look and fairly easy to tame, provided you can afford to feed one...

[← index](../README.md)

## Special Skill

### Protective Field — Special Skill

id `50013402` · JP 守護の領域 · internal (CN) 援护之域 · element Earth

*Special Skill*  
Creates a field that increases DEF for allies in range. Grants all allies 1 Earth Mark.

> Creates a support field around itself that increases nearby allies' DEF by {0}, plus {1} for every 100 base DEF this Kibo has, up to {2}, for 15s. Also grants all allies 1 Earth Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 3.6%\|1.8%\|18% | 280 | 0 | 0 |
| 2 | 3.6%\|2.3%\|21.6% | 280 | 0 | 0 |
| 3 | 3.6%\|2.9%\|27% | 280 | 0 | 0 |
| 4 | 3.6%\|3.6%\|32.4% | 280 | 0 | 0 |
| 5 | 3.6%\|4.1%\|36% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500134003` | `1#18000\|2#1800\|7#10000\|8#360` | `1#22500\|2#2160\|7#10000\|8#360` | `1#29250\|2#2700\|7#10000\|8#360` | `1#36000\|2#3240\|7#10000\|8#360` | `1#40500\|2#3600\|7#10000\|8#360` |
| `500134008` | `1#2400\|2#0\|7#10000` | `1#2880\|2#0\|7#10000` | `1#3600\|2#0\|7#10000` | `1#4320\|2#0\|7#10000` | `1#4800\|2#0\|7#10000` |
| `500134010` | `1#160\|2#10000\|7#10000` | `1#190\|2#10000\|7#10000` | `1#210\|2#10000\|7#10000` | `1#240\|2#10000\|7#10000` | `1#270\|2#10000\|7#10000` |

## Skills

### Repeated Stone Throw — Skill

id `506052` · JP 連続投石 · internal (CN) 连续投石 · element Earth

*Skill*  
Throws 3 floating rocks in succession, dealing Earth DMG to enemies hit.

> Throws 3 floating rocks at enemies in succession, dealing {0} of ATK as Earth DMG per 1 rock.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 10.5%\|0%\|0% | 45 | 0 | 0 |
| 2 | 12.6%\|0%\|0% | 45 | 0 | 0 |
| 3 | 15.7%\|0%\|0% | 45 | 0 | 0 |
| 4 | 18.9%\|0%\|0% | 45 | 0 | 0 |
| 5 | 21%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 9 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 9 s · mount CD: 3 s · self CD: 10 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50605201` | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |

### Multiple Ground Shakes — Skill

id `506062` · JP 多重地揺らし · internal (CN) 多重地震 · element Earth

*Skill*  
Generates waves to build up power, then releases a series of shockwaves that hit enemies in the area 6 times for Earth DMG.

> Creates a wave of stored energy at the target location. After a brief warning, releases shockwaves centered on self. Each shockwave is larger than the last and deals {0} of ATK as Earth DMG to enemies in range per 1 shockwave. Total Earth DMG is capped at {1} of ATK.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 8.7%\|52.2%\|0% | 45 | 0 | 0 |
| 2 | 10.5%\|63%\|0% | 45 | 0 | 0 |
| 3 | 13.1%\|78.6%\|0% | 45 | 0 | 0 |
| 4 | 15.7%\|94.2%\|0% | 45 | 0 | 0 |
| 5 | 17.5%\|105%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 9 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 9 s · mount CD: 5 s · self CD: 10 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50606201` | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |
| `50606202` | `1#680\|2#0\|3#0\|7#10000` | `1#820\|2#0\|3#0\|7#10000` | `1#1020\|2#0\|3#0\|7#10000` | `1#1230\|2#0\|3#0\|7#10000` | `1#1360\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Gayak's Charge — Co-op Attack

id `50013404` · JP ガヤックの突進 · internal (CN) 加杜冲撞 · element Earth

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Earth DMG and heavy damage to their Posture Gauge.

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
| `500134009` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Earth-Shaking Stomp — Mounted Skill

id `50013407` · JP 地揺れの踏みつけ · internal (CN) 加杜-坐骑技能 · element Earth

*Mounted Skill*  
Stomps the ground, dealing up to {0} of ATK as Earth DMG to nearby enemies. Deals 1800 DMG to trees.

> Stomps the ground, dealing up to **152.7%** of ATK as Earth DMG to nearby enemies. Deals 1800 DMG to trees.

**Cooldown: Kibo 24 s / base 5 s / Kibo Arena 24 s / mounted 5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 24 s · CD: 5 s · Kibo vs. CD: 24 s · mount CD: 5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · pet logic tag: 503 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500134011` | `1#1800\|2#0\|7#10000` |
| `500134016` | `1#15270\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50013403` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2174073790530816 — World skill: Attack

id `506191` · JP 2174073790530816 · internal (CN) 地-解密技能 · element Earth

*Skill*  
Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006923783800064 — World skill: Mining

id `700104` · JP 3006923783800064 · internal (CN) 关卡-沟通-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3007353280529664 — World skill: Swift Step

id `700204` · JP 3007353280529664 · internal (CN) 关卡-开心-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3007782777259264 — slot 506

id `700304` · JP 3007782777259264 · internal (CN) 关卡-伤心-地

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

### Stone Throw — Skill

id `5060012` · JP 投石 · internal (CN) 投石 · element Earth

*Skill*  
Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Protective Field — Arena Special

id `50013410` · JP 守護の領域 · internal (CN) 援护之域 · element Earth

*Special Skill*  
Grants a shield to allied Kibo in range. If no other allied Kibo are in range, grants an additional shield to this Kibo.

> Shields allied Kibo in the area for 10% of this Kibo's Max HP for 10s. If there are no other allied Kibo in the area, grants self an additional shield equal to 16% of Max HP for 10s.

**Cooldown: base 24 s / mounted 12 s · SP 100/600 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 600 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500134012` | `1#1000\|2#10000\|7#10000` |
| `500134015` | `1#1600\|2#10000\|7#10000` |

## Traits

### Thick Fur — Trait (fixed)

id `5101105` · JP 厚い毛皮 · internal (CN) 厚实毛发

This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

> This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510110501` | `1#-600\|2#0` |
| `510110502` | `1#-600\|2#0` |
| `510110503` | `1#2000\|2#0` |

[trait page / other Kibo with it](../traits/Thick_Fur.md)

### Trait — Arena Trait (fixed)

id `51020134` · JP 特性 · internal (CN) 再生护甲

*Trait*  
Increases the effectiveness of shields this Kibo receives.

> Increases the strength of shields granted to self by 40%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510201341` | `1#4000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020134.md)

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
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Enterprising I](../factors/Enterprising_I.md) (`533016`)
- Recommended: [Enterprising II](../factors/Enterprising_II.md) (`533017`)
- Recommended: [Enterprising III](../factors/Enterprising_III.md) (`533018`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
