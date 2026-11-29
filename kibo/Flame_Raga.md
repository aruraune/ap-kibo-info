# Flame Raga

JP フレイムラーガ · pet id `500814` · unit `220526` · element Fire Attribute, Earth · tier (petrare) 5 · race Unique, Beast · role One Hit

> It's as intense as a raging fire, as violent as a raging fire, and as dazzling as a raging fire! His entire body was covered in a black-red mane flowing like lava, his fangs sharp like a blazing blade, and in his eyes, the eternal fighting spirit burned eternally—this is Flame Raga. He is the supreme king who governs all Fialaga.

[← index](../README.md)

## Special Skill

### Roiling Blaze — Special Skill

id `50081401` · JP 烈焔滾々 · internal (CN) 烈焰滚滚 · element Fire Attribute, Earth

*Special Skill*  
Rolls into the enemy, dealing Fire DMG and increasing Break Efficiency against the enemy.

> Rolls into enemies and doubles back, dealing {0} of ATK as Fire DMG to enemies hit every 0.2s. Finishes by leaping up and slamming enemies for up to {1} of ATK as Fire DMG. Inflicts "Break Efficiency Taken Up (L)", increasing Break Efficiency Taken by {2} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 274.6%\|823.6%\|25% | 315 | 0 | 0 |
| 2 | 329.5%\|988.4%\|25% | 315 | 0 | 0 |
| 3 | 411.8%\|1235.6%\|25% | 315 | 0 | 0 |
| 4 | 494.2%\|1482.4%\|25% | 315 | 0 | 0 |
| 5 | 549.1%\|1647.2%\|25% | 315 | 0 | 0 |

**Cooldown: Kibo 9 s / base 18 s / Kibo Arena 18 s / mounted 18 s · SP 100/100 · Duration (text): 0.2 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 9 s · CD: 18 s · Kibo vs. CD: 18 s · mount CD: 18 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500814000` | `1#27460\|2#0` | `1#32950\|2#0` | `1#41180\|2#0` | `1#49420\|2#0` | `1#54910\|2#0` |
| `500814001` | `1#20590\|2#0` | `1#24710\|2#0` | `1#30890\|2#0` | `1#37060\|2#0` | `1#41180\|2#0` |

## Skills

### Meteor Burst — Skill

id `501016` · JP メテオバースト · internal (CN) 陨石爆破 · element Fire Attribute

*Skill*  
Rains meteors near enemies in succession. On landing, they roll forward, then explode, dealing Fire DMG and inflicting "Burn". "Burn": Deals Fire DMG to the target.

> Rains 5 meteors near the enemy in succession, dealing {0} of ATK as Fire DMG on landing. They roll forward, dealing {1} of ATK as Fire DMG per 1 hit. They explode after a delay, dealing {2} of ATK as Fire DMG. Enemies hit by a rolling meteor or explosion are afflicted with "Burn". "Burn": Deals {3} of ATK as Fire DMG every 1s for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 24.5%\|30.6%\|36.7%\|4% | 135 | 0 | 0 |
| 2 | 29.4%\|36.7%\|44.1%\|4% | 135 | 0 | 0 |
| 3 | 36.7%\|45.9%\|55.1%\|4% | 135 | 0 | 0 |
| 4 | 44.1%\|55.1%\|66.1%\|4% | 135 | 0 | 0 |
| 5 | 48.9%\|61.2%\|73.4%\|4% | 135 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 26 s / Kibo Arena 39 s / mounted 26 s · Duration (text): 1 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 26 s · Kibo vs. CD: 39 s · mount CD: 26 s · self CD: 20 s · public CD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50101601` | `1#510\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` | `1#910\|2#0\|3#0\|7#10000` | `1#1120\|2#0\|3#0\|7#10000` | `1#1320\|2#0\|3#0\|7#10000` |
| `50101602` | `1#510\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` | `1#910\|2#0\|3#0\|7#10000` | `1#1120\|2#0\|3#0\|7#10000` | `1#1320\|2#0\|3#0\|7#10000` |
| `50101605` | `1#3670\|2#0\|3#0\|7#10000` | `1#4410\|2#0\|3#0\|7#10000` | `1#5510\|2#0\|3#0\|7#10000` | `1#6610\|2#0\|3#0\|7#10000` | `1#7340\|2#0\|3#0\|7#10000` |
| `50101606` | `1#3060\|2#0\|3#0\|7#10000` | `1#3670\|2#0\|3#0\|7#10000` | `1#4590\|2#0\|3#0\|7#10000` | `1#5510\|2#0\|3#0\|7#10000` | `1#6120\|2#0\|3#0\|7#10000` |
| `50101607` | `1#2450\|2#0\|3#0\|7#10000` | `1#2940\|2#0\|3#0\|7#10000` | `1#3670\|2#0\|3#0\|7#10000` | `1#4410\|2#0\|3#0\|7#10000` | `1#4890\|2#0\|3#0\|7#10000` |

### Flame Pillar Jet — Skill

id `501021` · JP 火柱噴射 · internal (CN) 火柱喷射 · element Fire Attribute

*Skill*  
Raises 1 Flame Pillar at the target location, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9% | 15 | 0 | 0 |
| 2 | 26.2% | 15 | 0 | 0 |
| 3 | 32.8% | 15 | 0 | 0 |
| 4 | 39.3% | 15 | 0 | 0 |
| 5 | 43.7% | 15 | 0 | 0 |

**Cooldown: Kibo 7 s / base 4 s / Kibo Arena 15 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7 s · CD: 4 s · Kibo vs. CD: 15 s · mount CD: 4 s · self CD: 3 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50102105` | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Flame Raga's charge — Co-op Attack

id `50081403` · JP フレイムラーガの突進 · internal (CN) 炎鬃冲撞 · element Fire Attribute, Earth

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies ahead, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauges.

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
| `500814005` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 炎鬃霸主-宠物大招瞬移 — Blink (helper)

id `50081402` · internal (CN) 炎鬃霸主-宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2152212406994176 — World skill: Attack

id `501101` · JP 2152212406994176 · internal (CN) 火-解密技能 · element Fire Attribute

*Skill*  
Fire Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006910898898176 — World skill: Mining

id `700101` · JP 3006910898898176 · internal (CN) 关卡-沟通-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3007340395627776 — World skill: Swift Step

id `700201` · JP 3007340395627776 · internal (CN) 关卡-开心-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3007769892357376 — slot 506

id `700301` · JP 3007769892357376 · internal (CN) 关卡-伤心-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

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

### Fireball — Skill

id `5010012` · JP ファイアボール · internal (CN) 火球 · element Fire Attribute

*Skill*  
Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Stone Throw — Skill

id `5060012` · JP 投石 · internal (CN) 投石 · element Earth

*Skill*  
Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Roiling Blaze — Arena Special

id `50081404` · JP 烈焔滾々 · internal (CN) 烈焰滚滚 · element Fire Attribute, Earth

*Special Skill*  
Rolls into enemies, dealing Fire DMG and inflicting "Burn". "Burn": Deals Fire DMG to the target every 1s.

> Rolls into enemies and doubles back, dealing up to 360% of ATK as Fire DMG. Finishes by leaping up and slamming down, dealing Fire DMG equal to 336% of ATK to enemies in range and inflicting "Burn" for 16s. "Burn": Deals Fire DMG equal to 4% of the source's ATK every second.

**Cooldown: base 18 s / Kibo Arena 7 s / mounted 18 s · SP 100/510 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · Kibo vs. CD: 7 s · mount CD: 18 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500814008` | `1#36000\|2#0\|7#10000` |
| `500814009` | `1#33600\|2#0\|7#10000` |

## Traits

### Flammable Body — Trait (fixed)

id `5101226` · JP 引火体質 · internal (CN) 引火体质

Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

> Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

**Cooldown: — (passive) · Duration (text): 1 s, 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510122601` | `1#0\|2#0` |

[trait page / other Kibo with it](../traits/Flammable_Body.md)

### Trait — Arena Trait (fixed)

id `5102814` · JP 特性 · internal (CN) 火焰表皮

*Trait*  
Deals more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG every 1s.

> Deals 50% more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG equal to 4% of the inflicter's ATK every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510281401` | `1#5000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_5102814.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Efficient I](../factors/Efficient_I.md) (`532056`)
- Innate factor pool: [Efficient II](../factors/Efficient_II.md) (`532057`)
- Innate factor pool: [Efficient III](../factors/Efficient_III.md) (`532058`)
- Innate factor pool: [Selfless I](../factors/Selfless_I.md) (`532065`)
- Innate factor pool: [Selfless II](../factors/Selfless_II.md) (`532066`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Spirited I](../factors/Spirited_I.md) (`533052`)
- Recommended: [Spirited II](../factors/Spirited_II.md) (`533053`)
- Recommended: [Spirited III](../factors/Spirited_III.md) (`533054`)
- Recommended: [Steadfast I](../factors/Steadfast_I.md) (`533055`)
- Recommended: [Steadfast II](../factors/Steadfast_II.md) (`533056`)
- Recommended: [Steadfast III](../factors/Steadfast_III.md) (`533057`)
- Recommended: [Stubborn I](../factors/Stubborn_I.md) (`533091`)
- Recommended: [Stubborn II](../factors/Stubborn_II.md) (`533092`)
- Recommended: [Stubborn III](../factors/Stubborn_III.md) (`533093`)
- Recommended: [Belligerent I](../factors/Belligerent_I.md) (`533094`)
- Recommended: [Belligerent II](../factors/Belligerent_II.md) (`533095`)
- Recommended: [Belligerent III](../factors/Belligerent_III.md) (`533096`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
