# Clodime

JP クロディーメ · pet id `500399` · unit `220377` · element Water Attribute · tier (petrare) 5 · race Unique, Beast · role Healing

> Clodime are docile, easy to read, and usually quite relaxed. If they're in danger or something is worrying them, their change in mood is plain to see.

[← index](../README.md)

## Special Skill

### Life-Giving Cotton — Special Skill

id `50039901` · JP 命育む綿花 · internal (CN) 绽源之云 · element Water Attribute

*Special Skill*  
Summons a healing field that continuously restores allies' HP and grants all allies 1 Water Mark.

> Summons a healing field for 10s. Heals nearby allies for {0} of this Kibo's Max HP every 2s. Also grants all allies 1 Water Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 0.4% | 280 | 0 | 0 |
| 2 | 0.5% | 280 | 0 | 0 |
| 3 | 0.6% | 280 | 0 | 0 |
| 4 | 0.8% | 280 | 0 | 0 |
| 5 | 0.9% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 30 s · SP 100/100 · Duration (text): 2 s, 10 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 30 s · SP cost: 100 · Kibo SP max: 100 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500399001` | `1#40\|2#0` | `1#50\|2#0` | `1#60\|2#0` | `1#80\|2#0` | `1#90\|2#0` |

## Skills

### Water Shot Launch — Skill

id `502013` · JP 水弾発射 · internal (CN) 弹射水弹 · element Water Attribute

*Skill*  
Fires a large bouncing Water Orb at enemies. It splashes and rebounds on hitting the ground, dealing Water DMG.

> Fires 1 large bouncing water ball at enemies, dealing {0} of ATK as Water DMG. Every time it hits the ground, it splashes and bounces, dealing {1} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17%\|68.2%\|0% | 80 | 0 | 0 |
| 2 | 20.4%\|81.8%\|0% | 80 | 0 | 0 |
| 3 | 25.6%\|102.3%\|0% | 80 | 0 | 0 |
| 4 | 30.7%\|122.7%\|0% | 80 | 0 | 0 |
| 5 | 34.1%\|136.3%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 4 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50201301` | `1#1700\|2#0\|3#0\|7#10000` | `1#2040\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50201302` | `1#6820\|2#0\|3#0\|7#10000` | `1#8180\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` | `1#12270\|2#0\|3#0\|7#10000` | `1#13630\|2#0\|3#0\|7#10000` |

### Healing Bubble — Skill

id `502112` · JP 治癒バブル · internal (CN) 治愈泡泡 · element Water Attribute

*Skill*  
Fires healing bubbles at allies, restoring their HP.

> Fires 1 Healing Bubble at an ally, restoring HP equal to {0} of this Kibo's Max HP.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 2.1%\|0%\|0% | 45 | 0 | 0 |
| 2 | 2.5%\|0%\|0% | 45 | 0 | 0 |
| 3 | 3.2%\|0%\|0% | 45 | 0 | 0 |
| 4 | 3.8%\|0%\|0% | 45 | 0 | 0 |
| 5 | 4.2%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 2 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50211201` | `1#210\|2#0\|3#0\|7#10000` | `1#250\|2#0\|3#0\|7#10000` | `1#320\|2#0\|3#0\|7#10000` | `1#380\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Clodime's Ram — Co-op Attack

id `50039903` · JP クロディーメの体当たり · internal (CN) 浮云撞击 · element Water Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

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
| `500399003` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Mounted Skill

### Nectar Cloud — Mounted Skill

id `50039905` · JP 甘露の雲 · internal (CN) 浮云-宠物坐骑技能 · element Water Attribute

*Mounted Skill*  
Dismounts on activation and flies up into the sky to rain down a blessing. Every 2s for 10s, restores HP to allies in the area equal to {0} of this Kibo's Max HP.

> Dismounts on activation and flies up into the sky to rain down a blessing. Every 2s for 10s, restores HP to allies in the area equal to **1.1%** of this Kibo's Max HP.

**Cooldown: Kibo 8 s / base 30 s / Kibo Arena 30 s / mounted 30 s · Duration (text): 2 s, 10 s**

**Logic** — logic type (6 = passive): 8 · Kibo CD (default): 8 s · CD: 30 s · Kibo vs. CD: 30 s · mount CD: 30 s · Kibo SP max: 100 · target type: 2 · lock range: 20.0 · skill tag: 14 · pet logic tag: 502 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500399008` | `1#110\|2#0` |

## Helper skills

### 浮云-宠物大招瞬移 — Blink (helper)

id `50039902` · internal (CN) 浮云-宠物大招瞬移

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

### Life-Giving Cotton — Arena Special

id `50039904` · JP 命育む綿花 · internal (CN) 绽源之云 · element Water Attribute

*Special Skill*  
Continuously heals allied Kibo in the area and increases their Healing Received.

> Continuously heals allied Kibo in the area for 10s. Restores HP equal to 40% of this Kibo's ATK 1 time per second. Also increases the target's Healing Received by 15% for 10s.

**Cooldown: base 24 s / Kibo Arena 12 s / mounted 12 s · SP 100/560 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 12 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500399005` | `1#4000\|2#0\|7#10000` |
| `500399006` | `1#1500\|2#0\|7#10000` |

## Traits

### Warm and Cozy — Trait (fixed)

id `5101402` · JP ぽかぽか · internal (CN) 暖绒绒

Increases all allies' Healing Received by 14%.

> Increases all allies' Healing Received by 14%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510140201` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Warm_and_Cozy.md)

### Trait — Arena Trait (fixed)

id `51020399` · JP 特性 · internal (CN) 治愈云朵

*Trait*  
Continuously restores HP to allied Kibo on the field.

> While on the field, continuously heals on-field allied Kibo. Restores HP equal to 10% of this Kibo's ATK 1 time every 2s.

**Cooldown: — (passive) · Duration (text): 2 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510203992` | `1#1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020399.md)

## Factors

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Rational I](../factors/Rational_I.md) (`532089`)
- Innate factor pool: [Rational II](../factors/Rational_II.md) (`532090`)
- Innate factor pool: [Rational III](../factors/Rational_III.md) (`532091`)
- Innate factor pool: [Patient I](../factors/Patient_I.md) (`532098`)
- Innate factor pool: [Patient II](../factors/Patient_II.md) (`532099`)
- Innate factor pool: [Patient III](../factors/Patient_III.md) (`532100`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
