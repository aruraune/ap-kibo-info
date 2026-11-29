# Waver

JP ウェイバー · pet id `500262` · unit `220279` · element Water Attribute · tier (petrare) 5 · race Unique, Beast · role One Hit

> Waver travels the world in search of materials worthy of its masterpiece. It has firm ideas about architecture and builds different burrows and dams to suit its surroundings. As its skill grows, so do its confidence and pride, and it no longer gives ground easily.

[← index](../README.md)

## Special Skill

### Wave Strike — Special Skill

id `50026202` · JP 波の一撃 · internal (CN) 波波狸击 · element Water Attribute

*Special Skill*  
Increases this Kibo's Break Efficiency and deals Water DMG to enemies multiple times.

> Gains "Break Efficiency Up (S)", increasing own Break Efficiency by {0} for 16s. Then repeatedly attacks enemies ahead, dealing up to {1} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 12.5%\|1882% | 350 | 0 | 0 |
| 2 | 12.5%\|2258% | 350 | 0 | 0 |
| 3 | 12.5%\|2822.7% | 350 | 0 | 0 |
| 4 | 12.5%\|3387.2% | 350 | 0 | 0 |
| 5 | 12.5%\|3763.5% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500262002` | `1#18820\|2#0\|7#10000` | `1#22580\|2#0\|7#10000` | `1#28230\|2#0\|7#10000` | `1#33870\|2#0\|7#10000` | `1#37640\|2#0\|7#10000` |
| `500262004` | `1#28230\|2#0\|7#10000` | `1#33870\|2#0\|7#10000` | `1#42340\|2#0\|7#10000` | `1#50810\|2#0\|7#10000` | `1#56450\|2#0\|7#10000` |
| `500262010` | `1#37640\|2#0\|7#10000` | `1#45160\|2#0\|7#10000` | `1#56450\|2#0\|7#10000` | `1#67740\|2#0\|7#10000` | `1#75270\|2#0\|7#10000` |
| `500262011` | `1#28230\|2#0\|7#10000` | `1#33870\|2#0\|7#10000` | `1#42340\|2#0\|7#10000` | `1#50810\|2#0\|7#10000` | `1#56450\|2#0\|7#10000` |

## Skills

### Rapid Water Shots — Skill

id `502032` · JP 水弾速射 · internal (CN) 水弹速射 · element Water Attribute

*Skill*  
Fires a rapid barrage of small water balls at enemies, dealing Water DMG.

> Rapidly fires 6 small Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 8.7%\|0%\|0% | 45 | 0 | 0 |
| 2 | 10.5%\|0%\|0% | 45 | 0 | 0 |
| 3 | 13.1%\|0%\|0% | 45 | 0 | 0 |
| 4 | 15.7%\|0%\|0% | 45 | 0 | 0 |
| 5 | 17.5%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50203201` | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |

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

## Co-op Attack

### Waver's Water Jet — Co-op Attack

id `50026204` · JP ウェイバーの水流 · internal (CN) 波狸水流 · element Water Attribute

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
| `500262000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50026203` · internal (CN) 宠物大招瞬移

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

### Wave Strike — Arena Special

id `50026205` · JP 波の一撃 · internal (CN) 波波狸击 · element Water Attribute

*Special Skill*  
Deals Water DMG to enemies multiple times.

> Attacks enemies ahead repeatedly, dealing up to 583% of ATK as Water DMG.

**Cooldown: base 24 s / mounted 12 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500262025` | `1#14400\|2#0\|7#10000` |
| `500262026` | `1#9000\|2#0\|7#10000` |
| `500262027` | `1#9800\|2#0\|7#10000` |
| `500262028` | `1#10700\|2#0\|7#10000` |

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
