# Bluda

JP ブルーダ · pet id `500186` · unit `220294` · element Water Attribute · tier (petrare) 5 · race Unique, Feather · role One Hit

Variant name: Variant Bluda

> Bluda have a poor sense of balance. Their limbs get tangled up, and one moment they're paddling on the surface, the next they're plunging in headfirst. They're optimistic and love to nap in the sun on the grass. They sometimes let out a merry "quack, quack" in their dreams.

[← index](../README.md)

## Special Skill

### Raging Wave Spin — Special Skill

id `50018602` · JP 激浪の旋撃 · internal (CN) 激浪旋冲 · element Water Attribute

*Special Skill*  
Increases this Kibo's Break Efficiency and attacks the enemy, dealing Water DMG.

> Leaps into the air and gains "Break Efficiency Up (S)", increasing own Break Efficiency by {0} for 16s. Then rams enemies in a spiraling charge, dealing up to {1} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 12.5%\|1546.8%\|1.6% | 280 | 0 | 0 |
| 2 | 12.5%\|1855.8%\|1.6% | 280 | 0 | 0 |
| 3 | 12.5%\|2319.9%\|1.6% | 280 | 0 | 0 |
| 4 | 12.5%\|2784%\|1.6% | 280 | 0 | 0 |
| 5 | 12.5%\|3093%\|1.6% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500186001` | `1#15470\|2#0\|7#10000` | `1#18560\|2#0\|7#10000` | `1#23200\|2#0\|7#10000` | `1#27840\|2#0\|7#10000` | `1#30930\|2#0\|7#10000` |
| `500186002` | `1#20620\|2#0\|7#10000` | `1#24740\|2#0\|7#10000` | `1#30930\|2#0\|7#10000` | `1#37120\|2#0\|7#10000` | `1#41240\|2#0\|7#10000` |
| `500186007` | `1#3500\|2#0\|7#10000` | `1#4200\|2#0\|7#10000` | `1#5250\|2#0\|7#10000` | `1#6300\|2#0\|7#10000` | `1#7000\|2#0\|7#10000` |

## Skills

### Bubble Depth Charge — Skill

id `502102` · JP バブル爆雷 · internal (CN) 泡泡雷 · element Water Attribute

*Skill*  
Creates a bubble near the enemy. It explodes on hit, dealing Water DMG and reducing the enemy's ATK.

> Conjures several floating bubbles near enemies. They explode on hit, dealing {0} of ATK as Water DMG per 1 explosion. Inflicts "ATK Down (L)", reducing enemy ATK by {1} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 7.2%\|5%\|0% | 45 | 0 | 0 |
| 2 | 8.6%\|5%\|0% | 45 | 0 | 0 |
| 3 | 10.8%\|5%\|0% | 45 | 0 | 0 |
| 4 | 13%\|5%\|0% | 45 | 0 | 0 |
| 5 | 14.4%\|5%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50210201` | `1#720\|2#0\|3#0\|7#10000` | `1#860\|2#0\|3#0\|7#10000` | `1#1080\|2#0\|3#0\|7#10000` | `1#1300\|2#0\|3#0\|7#10000` | `1#1440\|2#0\|3#0\|7#10000` |

### Water Jet Blast — Skill

id `502051` · JP 水流激射 · internal (CN) 激射水流 · element Water Attribute

*Skill*  
Fires a powerful jet of water ahead, dealing Water DMG.

> Fires a powerful jet of water ahead, dealing {0} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9%\|0%\|0% | 15 | 0 | 0 |
| 2 | 26.2%\|0%\|0% | 15 | 0 | 0 |
| 3 | 32.8%\|0%\|0% | 15 | 0 | 0 |
| 4 | 39.3%\|0%\|0% | 15 | 0 | 0 |
| 5 | 43.7%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 4 s / base 4 s / Kibo Arena 6 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 4 s · Kibo vs. CD: 6 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50205101` | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Bluda's Crush — Co-op Attack

id `50018604` · JP ブルーダの粉砕 · internal (CN) 布鲁达击碎 · element Water Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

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
| `500186000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50018603` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### Water - Puzzle Skill — World skill: Attack

id `502101` · JP 水 - 謎解きスキル · internal (CN) 水-解密技能 · element Water Attribute

*Skill*  
Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown: Kibo 2.25 s / base 4.5 s / Kibo Arena 4.5 s / mounted 4.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.25 s · CD: 4.5 s · Kibo vs. CD: 4.5 s · mount CD: 4.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006915193865472 — World skill: Mining

id `700102` · JP 3006915193865472 · internal (CN) 关卡-沟通-水

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 3007344690595072 — World skill: Swift Step

id `700202` · JP 3007344690595072 · internal (CN) 关卡-开心-水

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 3007774187324672 — slot 506

id `700302` · JP 3007774187324672 · internal (CN) 关卡-伤心-水

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Water Shot — Skill

id `5020012` · JP 水弾 · internal (CN) 水弹 · element Water Attribute

*Skill*  
Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal (CN) 水爆弹 · element Water Attribute

*Skill*  
Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 5 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 5 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Raging Wave Spin — Arena Special

id `50018605` · JP 激浪の旋撃 · internal (CN) 激浪旋冲 · element Water Attribute

*Special Skill*  
Rams enemies, dealing Water DMG.

> Builds up power and performs a spiraling charge, dealing up to 562% of ATK as Water DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/510**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500186005` | `1#23000\|2#0\|7#10000` |
| `500186006` | `1#33200\|2#0\|7#10000` |

## Traits

### Water Spray — Trait (fixed)

id `5101308` · JP 飛び散る水しぶき · internal (CN) 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510130802` | `1#290\|2#0` |

[trait page / other Kibo with it](../traits/Water_Spray.md)

### Trait — Arena Trait (fixed)

id `51020187` · JP 特性 · internal (CN) 水羽

*Trait*  
Increases this Kibo's Water DMG and reduces Fire DMG taken.

> Increases own Water DMG by 20% and reduces Fire DMG taken by 10%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510201871` | `1#2000\|2#0\|7#10000` |
| `510201872` | `1#1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020187.md)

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
- Innate factor pool: [Selfless III](../factors/Selfless_III.md) (`532067`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
