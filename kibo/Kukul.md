# Kukul

JP クックル · pet id `500305` · unit `220314` · element Wind, Water Attribute · tier (petrare) 6 · race Unique, Feather · role Attack

Variant name: Variant Kukul

> Bright, active, and free-spirited, Kukul ran around like the wind. She had excessive energy beyond her capacity and was driven by curiosity, acting strangely in various ways.

[← index](../README.md)

## Special Skill

### Great Whirlwind — Special Skill

id `50030501` · JP 大旋風 · internal (CN) 大风旋 · element Wind

*Special Skill*  
Continuously pulls in enemies, dealing Wind DMG. On hit, gains "Wind Dance". "Wind Dance": Increases ATK.

> Creates a storm that continually draws enemies in, dealing up to {0} of ATK as Wind DMG to enemies in the area. Gains "Wind Dance" on hit. When the storm ends, deals an additional hit of up to {1} of ATK as Wind DMG to enemies in the area. "Wind Dance": Increases ATK by {2} per 1 stack. Lasts 16s, max 10 stacks.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1300%\|324.8%\|1.2% | 440 | 0 | 0 |
| 2 | 1560%\|390%\|1.2% | 440 | 0 | 0 |
| 3 | 1950%\|487.2%\|1.2% | 440 | 0 | 0 |
| 4 | 2340%\|584.8%\|1.2% | 440 | 0 | 0 |
| 5 | 2600%\|650%\|1.2% | 440 | 0 | 0 |

**Cooldown: Kibo 999999999 (never: passive placeholder) / base 30 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 999999999 (never: passive placeholder) · CD: 30 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500305001` | `1#6500\|2#0\|7#10000` | `1#7800\|2#0\|7#10000` | `1#9750\|2#0\|7#10000` | `1#11700\|2#0\|7#10000` | `1#13000\|2#0\|7#10000` |
| `500305003` | `1#8120\|2#0\|7#10000` | `1#9750\|2#0\|7#10000` | `1#12180\|2#0\|7#10000` | `1#14620\|2#0\|7#10000` | `1#16250\|2#0\|7#10000` |
| `500305010` | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#120\|2#0\|7#10000` |

## Skills

### Wind Shot Salvo — Skill

id `504065` · JP 風弾乱射 · internal (CN) 风弹乱射 · element Wind

*Skill*  
Fires a barrage of Wind Shots, dealing Wind DMG to enemies.

> Fires a barrage of wind shots ahead, dealing up to {0} of ATK as Wind DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 170.4%\|0%\|0% | 80 | 0 | 0 |
| 2 | 204.6%\|0%\|0% | 80 | 0 | 0 |
| 3 | 255.6%\|0%\|0% | 80 | 0 | 0 |
| 4 | 306.9%\|0%\|0% | 80 | 0 | 0 |
| 5 | 340.8%\|0%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 6 s / Kibo Arena 25.5 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 6 s · Kibo vs. CD: 25.5 s · mount CD: 5 s · self CD: 17 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50406501` | `1#5680\|2#0\|3#0\|7#10000` | `1#6820\|2#0\|3#0\|7#10000` | `1#8520\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` | `1#11360\|2#0\|3#0\|7#10000` |

### Double Spiral Wind Shot — Skill

id `504062` · JP ダブル螺旋風弾 · internal (CN) 双旋风弹 · element Wind

*Skill*  
Fires 2 spiraling wind shots, dealing Wind DMG to enemies. After every 4 uses, the 5th use fires 1 whirlwind shot to deal Wind DMG.

> Fires 2 Spiral Wind Shots at enemies, dealing up to {0} of ATK as Wind DMG over 3.5s. After every 4 uses of this skill, the 5th use fires 1 Whirlwind Shot that deals up to {1} of ATK as Wind DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 41.6%\|94.4%\|0% | 45 | 0 | 0 |
| 2 | 50.4%\|113.2%\|0% | 45 | 0 | 0 |
| 3 | 63.2%\|141.6%\|0% | 45 | 0 | 0 |
| 4 | 75.2%\|170%\|0% | 45 | 0 | 0 |
| 5 | 84%\|188.8%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 1 s / Kibo Arena 1.5 s / mounted 5 s · Duration (text): 3.5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 5 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50406204` | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` |
| `50406205` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3540\|2#0\|3#0\|7#10000` | `1#4250\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Feathered Tail Strike — Co-op Attack

id `50030504` · JP 羽尾撃 · internal (CN) 羽尾击 · element Wind

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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
| `500305000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50030503` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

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

### Water - Puzzle Skill — slot 507

id `502101` · JP 水 - 謎解きスキル · internal (CN) 水-解密技能 · element Water Attribute

*Skill*  
Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown: Kibo 2.25 s / base 4.5 s / Kibo Arena 4.5 s / mounted 4.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.25 s · CD: 4.5 s · Kibo vs. CD: 4.5 s · mount CD: 4.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 3006915193865472 — slot 508

id `700102` · JP 3006915193865472 · internal (CN) 关卡-沟通-水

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

### Great Whirlwind — Arena Special

id `50030505` · JP 大旋風 · internal (CN) 大风旋 · element Wind

*Special Skill*  
Creates a storm field, dealing Wind DMG to enemies inside and inflicting "Armor Break". Can stack. When the field expires, removes "Armor Break" from enemies and deals Wind DMG based on the number of stacks removed. "Armor Break": Increases the target's DMG Taken.

> Creates a storm field, dealing up to 380% of ATK as Wind DMG and applying 1 stack of "Armor Break" to enemies inside (max 150 stacks, lasts 15s). When the field expires, removes all stacks of "Armor Break" from enemies inside and deals Wind DMG equal to 25% of ATK per 1 stack. "Armor Break": Increases the target's DMG Taken by 1%.

**Cooldown: base 30 s / mounted 12 s · SP 100/460 · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 0 · CD: 30 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500305005` | `1#4000\|2#0\|7#10000` |
| `500305007` | `1#22000\|2#0\|7#10000` |
| `500305011` | `1#-1000\|2#0\|7#10000` |
| `500305012` | `7#10000\|8#500518022\|9#2500` |

## Traits

### Charge Sigil — Trait (fixed)

id `5101502` · JP チャージの紋様 · internal (CN) 聚能花纹

Gaining a Mark restores 1 Energy to this Kibo.

> Gaining a Mark restores 1 Energy to this Kibo.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510150202` | `1#1\|2#0` |

[trait page / other Kibo with it](../traits/Charge_Sigil.md)

### Trait — Arena Trait (fixed)

id `51020306` · JP 特性 · internal (CN) 柔软躯体

*Trait*  
Reduces Max HP and increases Kibo Special Skill DMG. Continuously restores this Kibo's Energy while waiting to be deployed.

> Reduces own Max HP by 10% and increases Kibo Special Skill DMG by 10%. While off-field, restores 25 Energy to self every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510203061` | `1#-1000\|2#0\|7#10000` |
| `510203062` | `1#1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020306.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Majesty](../factors/Majesty.md) (`536029`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
