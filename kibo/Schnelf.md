# Schnelf

JP シュネルフ · pet id `500001` · unit `200174` · element Wind · tier (petrare) 3 · race Unique, Beast · role Attack

> Schnelf are Kibo that move in packs. They have sturdy builds and are adept at concealing their presence. Only those who become the "head of the family" earn the right to lead other Schnelf.

[← index](../README.md)

## Special Skill

### Swiftwind Blade — Special Skill

id `50000102` · JP 瞬風の刃 · internal (CN) 迅风刃 · element Wind

*Special Skill*  
Fires 3 Wind Blades that continually attack enemies, dealing Wind DMG.

> Swings its tail to fire 3 Spiral Wind Blades at the same enemy. Deals {0} of ATK as Wind DMG per 1 blade every 0.5s for 3s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 58.2% | 210 | 0 | 0 |
| 2 | 69.8% | 210 | 0 | 0 |
| 3 | 87.3% | 210 | 0 | 0 |
| 4 | 104.7% | 210 | 0 | 0 |
| 5 | 116.3% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 8 s · SP 100/100 · Duration (text): 0.5 s, 3 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `300032005` | `1#1370\|2#0\|7#10000` | `1#1920\|2#0\|7#10000` | `1#2470\|2#0\|7#10000` | `1#3020\|2#0\|7#10000` | `1#3570\|2#0\|7#10000` |
| `500001032` | `1#5820\|2#0\|7#10000` | `1#6980\|2#0\|7#10000` | `1#8730\|2#0\|7#10000` | `1#10470\|2#0\|7#10000` | `1#11630\|2#0\|7#10000` |

## Skills

### Wind Blade — Skill

id `504001` · JP 風刃 · internal (CN) 风刃 · element Wind

*Skill*  
Fires a wind blade at the target, dealing Wind DMG.

> Fires a Wind Blade at enemies, dealing {0} of ATK as Wind DMG to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 43.7%\|0%\|0% | 25 | 0 | 0 |
| 2 | 52.4%\|0%\|0% | 25 | 0 | 0 |
| 3 | 65.6%\|0%\|0% | 25 | 0 | 0 |
| 4 | 78.7%\|0%\|0% | 25 | 0 | 0 |
| 5 | 87.4%\|0%\|0% | 25 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701302` | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6560\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` |

### Gale Charge — Skill

id `504004` · JP 烈風の突撃 · internal (CN) 狂风冲击 · element Wind

*Skill*  
Charges forward, dealing Wind DMG to enemies in its path.

> Charges forward, dealing total {0} of ATK as Wind DMG to enemies in its path.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 174.9%\|0%\|0% | 115 | 0 | 0 |
| 2 | 209.7%\|0%\|0% | 115 | 0 | 0 |
| 3 | 262.2%\|0%\|0% | 115 | 0 | 0 |
| 4 | 314.7%\|0%\|0% | 115 | 0 | 0 |
| 5 | 349.5%\|0%\|0% | 115 | 0 | 0 |

**Cooldown: Kibo 4 s / base 8 s / Kibo Arena 6 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 8 s · Kibo vs. CD: 6 s · mount CD: 8 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701305` | `1#5830\|2#0\|3#0\|7#10000` | `1#6990\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` | `1#11650\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Schnelf's Bite — Co-op Attack

id `50000112` · JP シュネルフの噛みつき · internal (CN) 迅狼咬 · element Wind

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Pounces at the enemy and bites, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500001017` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50000103` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 侧步-后撤 — slot 401

id `620001` · internal (CN) 侧步-后撤 · element Fire Attribute

**Cooldown: Kibo 7.5 s / base 15 s / Kibo Arena 15 s / mounted 0.05 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7.5 s · CD: 15 s · Kibo vs. CD: 15 s · mount CD: 0.05 s · GCD: 6 s · target type: 3 · lock range: 20.0 · cast priority: 1

### 侧步-左移 — slot 402

id `620002` · internal (CN) 侧步-左移 · element Fire Attribute

**Cooldown: Kibo 7.5 s / base 15 s / Kibo Arena 15 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7.5 s · CD: 15 s · Kibo vs. CD: 15 s · GCD: 6 s · target type: 3 · lock range: 20.0 · cast priority: 1

### 侧步-右移 — slot 403

id `620003` · internal (CN) 侧步-右移 · element Fire Attribute

**Cooldown: Kibo 7.5 s / base 15 s / Kibo Arena 15 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7.5 s · CD: 15 s · Kibo vs. CD: 15 s · GCD: 6 s · target type: 3 · lock range: 20.0 · cast priority: 1

### 2165097308882176 — World skill: Attack

id `504101` · JP 2165097308882176 · internal (CN) 风-解密技能 · element Wind

*Skill*  
Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006919488832768 — World skill: Mining

id `700103` · JP 3006919488832768 · internal (CN) 关卡-沟通-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007348985562368 — World skill: Swift Step

id `700203` · JP 3007348985562368 · internal (CN) 关卡-开心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007778482291968 — slot 506

id `700303` · JP 3007778482291968 · internal (CN) 关卡-伤心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Wind Shot — Skill

id `5040012` · JP 風弾 · internal (CN) 风弹 · element Wind

*Skill*  
Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown: Kibo 1 s / base 5 s / Kibo Arena 3 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 5 s · Kibo vs. CD: 3 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Wind Blade — Skill

id `5040013` · JP 風刃 · internal (CN) 风刃 · element Wind

*Skill*  
Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Swiftwind Blade — Arena Special

id `50000114` · JP 瞬風の刃 · internal (CN) 迅风刃 · element Wind

*Special Skill*  
Fires 3 Spiral Wind Blades that repeatedly attack the same enemy, dealing Wind DMG.

> Swings its tail to fire 3 Spiral Wind Blades that repeatedly hit the same enemy. Each 1 blade deals Wind DMG equal to 53% of ATK every 0.5s for 3s.

**Cooldown: base 18 s / mounted 8 s · SP 100/510 · Duration (text): 0.5 s, 3 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500001038` | `1#5300\|2#0\|7#10000` |

## Traits

### Hunter's Nose — Trait (fixed)

id `5101209` · JP ハンターの嗅覚 · internal (CN) 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510120901` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Hunters_Nose.md)

### Trait — Arena Trait (fixed)

id `51020001` · JP 特性 · internal (CN) 狼群

*Trait*  
After an allied Kibo uses a Kibo Special Skill, this Kibo's next Kibo Special Skill fires 1 additional Spiral Wind Blade, dealing Wind DMG to enemies.

> When an allied Kibo uses a Kibo Special Skill, this Kibo fires 1 additional Spiral Wind Blade the next time it uses a Kibo Special Skill. Stacks up to 3 times. The count resets when this Kibo uses its Special Skill. Each blade deals Wind DMG equal to 30% of ATK every 0.5s for 3s.

**Cooldown: — (passive) · Duration (text): 0.5 s, 3 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200014` | `1#3000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020001.md)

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
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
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
