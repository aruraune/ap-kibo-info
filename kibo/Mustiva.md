# Mustiva

JP マスティーバ · pet id `500263` · unit `220280` · element Water Attribute · tier (petrare) 5 · race Unique, Beast · role One Hit

> Mustiva don't claim their title themselves. It's an honor "bestowed" by the local Kibo after winning them over with their creations. They have grown more stately and composed, but remain gentle and humble. When a Mustiva finds a Kibo without a suitable burrow, it builds a beautiful, intricately crafted home to suit it.

[← index](../README.md)

## Special Skill

### Surging Wave Strike — Special Skill

id `50026302` · JP 怒濤の一撃 · internal (CN) 大师狸击 · element Water Attribute

*Special Skill*  
Increases this Kibo's Break Efficiency and deals Water DMG to enemies multiple times.

> Gains "Break Efficiency Up (L)", increasing own Break Efficiency by {0} for 16s. Then hits enemies ahead repeatedly for up to {1} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 25%\|1757.2% | 420 | 0 | 0 |
| 2 | 25%\|2108.6% | 420 | 0 | 0 |
| 3 | 25%\|2635.8% | 420 | 0 | 0 |
| 4 | 25%\|3162.8% | 420 | 0 | 0 |
| 5 | 25%\|3514.2% | 420 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500263004` | `1#17570\|2#0\|7#10000` | `1#21090\|2#0\|7#10000` | `1#26360\|2#0\|7#10000` | `1#31630\|2#0\|7#10000` | `1#35140\|2#0\|7#10000` |
| `500263012` | `1#23430\|2#0\|7#10000` | `1#28110\|2#0\|7#10000` | `1#35140\|2#0\|7#10000` | `1#42170\|2#0\|7#10000` | `1#46860\|2#0\|7#10000` |
| `500263013` | `1#26360\|2#0\|7#10000` | `1#31630\|2#0\|7#10000` | `1#39540\|2#0\|7#10000` | `1#47440\|2#0\|7#10000` | `1#52710\|2#0\|7#10000` |

## Skills

### Torrent of Water Shots — Skill

id `502033` · JP 水弾の奔流 · internal (CN) 水弹倾泻 · element Water Attribute

*Skill*  
Fires a rapid barrage of small water balls at enemies, followed by a large water ball, dealing Water DMG.

> Quickly fires 16 small water balls at enemies, dealing {0} of ATK as Water DMG per 1 ball. Finishes with 1 large water ball that deals {1} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 4.3%\|17%\|0% | 80 | 0 | 0 |
| 2 | 5.1%\|20.4%\|0% | 80 | 0 | 0 |
| 3 | 6.4%\|25.6%\|0% | 80 | 0 | 0 |
| 4 | 7.7%\|30.7%\|0% | 80 | 0 | 0 |
| 5 | 8.5%\|34.1%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 4 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50203301` | `1#430\|2#0\|3#0\|7#10000` | `1#510\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#770\|2#0\|3#0\|7#10000` | `1#850\|2#0\|3#0\|7#10000` |
| `50203302` | `1#1700\|2#0\|3#0\|7#10000` | `1#2040\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |

### Thunder Bubble Array — Skill

id `502103` · JP バブル雷陣 · internal (CN) 泡泡雷阵 · element Water Attribute

*Skill*  
Spawns several bubbles near enemies for a short time. They explode on hit, dealing Water DMG and reducing ATK.

> For a short time, continuously spawns floating bubbles at random points near enemies. They explode on hit, dealing {0} of ATK as Water DMG per 1 explosion. Inflicts "ATK Down (L)", reducing enemy ATK by {1} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 5.9%\|5%\|0% | 80 | 0 | 0 |
| 2 | 7%\|5%\|0% | 80 | 0 | 0 |
| 3 | 8.8%\|5%\|0% | 80 | 0 | 0 |
| 4 | 10.5%\|5%\|0% | 80 | 0 | 0 |
| 5 | 11.7%\|5%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 4 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50210301` | `1#590\|2#0\|3#0\|7#10000` | `1#700\|2#0\|3#0\|7#10000` | `1#880\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1170\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Mustiva's Water Jet — Co-op Attack

id `50026304` · JP マスティーバの水流 · internal (CN) 大师水流 · element Water Attribute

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

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 10

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500263011` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Azure Tide's Balm — Mounted Skill

id `50026306` · JP 碧波の潤い · internal (CN) 碧波润泽 · element Water Attribute

*Mounted Skill*  
Harnesses the flow of water, increasing this Kibo's Movement Speed by 10% and underwater Movement Speed by an additional 10% for 15s.

> Harnesses the flow of water, increasing this Kibo's Movement Speed by 10% and underwater Movement Speed by an additional 10% for 15s.

**Cooldown: Kibo 24 s / base 24 s / Kibo Arena 24 s / mounted 24 s · GCD 6 s · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 9 · Kibo CD (default): 24 s · CD: 24 s · Kibo vs. CD: 24 s · mount CD: 24 s · GCD: 6 s · target type: 1 · lock range: 20.0 · pet logic tag: 505 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500263034` | `1#1000\|2#0\|7#10000` |
| `500263038` | `1#1000\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50026303` · internal (CN) 宠物大招瞬移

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

### Surging Wave Strike — Arena Special

id `50026305` · JP 怒濤の一撃 · internal (CN) 大师狸击 · element Water Attribute

*Special Skill*  
Deals Water DMG to enemies multiple times.

> Attacks enemies ahead repeatedly, dealing up to 620% of ATK as Water DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/510**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500263026` | `1#8800\|2#0\|7#10000` |
| `500263027` | `1#20500\|2#0\|7#10000` |
| `500263028` | `1#23900\|2#0\|7#10000` |

## Traits

### Gift for Water — Trait (fixed)

id `5101512` · JP 水を操る才能 · internal (CN) 驭水天赋

Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

> Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

**Cooldown: — (passive) · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Gift_for_Water.md)

### Trait — Arena Trait (fixed)

id `51020263` · JP 特性 · internal (CN) 涟漪

*Trait*  
When dealing DMG while "Soaked" is active, consumes "Soaked" and creates 1 ring of water at its location, dealing Water DMG to enemies and healing allied Kibo. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

> When dealing DMG while "Soaked", consumes "Soaked" to create 1 expanding ring of water at its location. It deals Water DMG equal to 120% of ATK to enemies hit and restores HP to allied Kibo equal to 60% of this Kibo's ATK. Healing is 2 times as effective on itself. This effect can trigger up to 1 time every 4s. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Cooldown: — (passive) · Duration (text): 4 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510202632` | `1#12000\|2#0\|7#10000` |
| `510202633` | `1#6000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020263.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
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
