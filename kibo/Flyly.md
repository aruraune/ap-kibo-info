# Flyly

JP フライリー · pet id `500067` · unit `220229` · element Water Attribute · tier (petrare) 4 · race Unique, Scale · role Attack

Variant name: Variant Flyly

> Flyly has long wings and a crystal at the tip of its tail that stores toxins. It may look as if it's smiling, but don't underestimate that poison.

[← index](../README.md)

## Special Skill

### Break Flow — Special Skill

id `50006701` · JP ブレイクフロー · internal (CN) 分裂水流 · element Water Attribute

*Special Skill*  
Attacks in a cone, dealing Water DMG to enemies. Consumes 1 Water Mark to deal EX DMG 1 time.

> Fires 6 Water Pillars in a cone ahead, dealing {0} of ATK as Water DMG per 1 pillar. Also fires 1 large Water Pillar straight ahead, dealing {1} of ATK as Water DMG to enemies. Consumes 1 Water Mark to deal EX DMG 1 time.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 162.9%\|651.5% | 280 | 0 | 0 |
| 2 | 195.5%\|781.8% | 280 | 0 | 0 |
| 3 | 244.3%\|977.3% | 280 | 0 | 0 |
| 4 | 293.2%\|1172.7% | 280 | 0 | 0 |
| 5 | 325.8%\|1303% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500067001` | `1#65150\|2#0\|7#10000` | `1#78180\|2#0\|7#10000` | `1#97730\|2#0\|7#10000` | `1#117270\|2#0\|7#10000` | `1#130300\|2#0\|7#10000` |
| `500067002` | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |

## Skills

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

### Stun Tail — Co-op Attack

id `50006704` · JP スタンテール · internal (CN) 痹尾击 · element Water Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Punches enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauge.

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
| `500067000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50006703` · internal (CN) 宠物大招瞬移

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

### Break Flow — slot 3

id `50006707` · JP ブレイクフロー · internal (CN) 分裂水流 · element Water Attribute

*Special Skill*  
For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG to enemies hit.

> For 12s, attacks become a continuous jet of water, dealing **74.9%** of ATK as Water DMG to enemies hit.

**Cooldown: none · Duration (text): 12 s**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500067005` | `1#6200\|2#0\|7#10000` |
| `500067006` | `1#3000\|2#0\|7#10000` |

### Break Flow — Arena Special

id `50006705` · JP ブレイクフロー · internal (CN) 分裂水流 · element Water Attribute

*Special Skill*  
For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG and inflicting "Armor Break" on enemies hit. Can stack. "Armor Break": Increases the target's DMG Taken.

> For 10s, changes its attack to firing successive Water Pillars ahead, dealing Water DMG equal to 122% of ATK to enemies hit. Also inflicts 1 stack of "Armor Break" (max 150 stacks, lasts 15s). "Armor Break": The target takes 1% more DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/460 · Duration (text): 10 s, 15 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500067005` | `1#6200\|2#0\|7#10000` |
| `500067006` | `1#3000\|2#0\|7#10000` |

## Traits

### Water-Storing Throat — Trait (fixed)

id `5101225` · JP 蓄水の喉 · internal (CN) 蓄水喉

Increases this Kibo's Water DMG by 14%.

> Increases this Kibo's Water DMG by 14%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510122501` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Water-Storing_Throat.md)

### Trait — Arena Trait (fixed)

id `51020068` · JP 特性 · internal (CN) 星鳍

*Trait*  
Increases this Kibo's ATK each time it deals DMG to an enemy. Can stack.

> Each time it deals DMG to an enemy, increases own ATK by 5%. Each stack lasts 3s. Max 8 stacks.

**Cooldown: — (passive) · Duration (text): 3 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200681` | `1#500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020068.md)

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
- Innate factor pool: [Jovial I](../factors/Jovial_I.md) (`532044`)
- Innate factor pool: [Jovial II](../factors/Jovial_II.md) (`532045`)
- Innate factor pool: [Jovial III](../factors/Jovial_III.md) (`532046`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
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
