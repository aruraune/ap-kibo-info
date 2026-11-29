# Staray

JP メテオール · pet id `500068` · unit `220230` · element Water Attribute · tier (petrare) 4 · race Unique, Scale · role Attack

Variant name: Variant Staray

> This Kibo can glide for hours on its broad, powerful wings and scatter poison at will to attack its enemies. When excited, it lets the poison out without meaning to, but it only causes paralysis or fainting and poses no threat to life.

[← index](../README.md)

## Special Skill

### Burst Flow — Special Skill

id `50006801` · JP バーストフロー · internal (CN) 水流激涌 · element Water Attribute

*Special Skill*  
Attacks in a cone, dealing Water DMG to enemies. Consumes 1 Water Mark to deal EX DMG 1 time.

> Fires 8 Water Pillars in a cone ahead, dealing {0} of ATK as Water DMG per 1 pillar. Also fires 3 large Water Pillars straight ahead, dealing up to {1} of ATK as Water DMG to enemies. Consumes 1 Water Mark to deal EX DMG 1 time.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 135.7%\|1357.3% | 350 | 0 | 0 |
| 2 | 162.9%\|1629% | 350 | 0 | 0 |
| 3 | 203.6%\|2035.9% | 350 | 0 | 0 |
| 4 | 244.3%\|2443.2% | 350 | 0 | 0 |
| 5 | 271.5%\|2714.9% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500068002` | `1#13570\|2#0\|7#10000` | `1#16290\|2#0\|7#10000` | `1#20360\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#27150\|2#0\|7#10000` |
| `500068003` | `1#32580\|2#0\|7#10000` | `1#39090\|2#0\|7#10000` | `1#48860\|2#0\|7#10000` | `1#58640\|2#0\|7#10000` | `1#65150\|2#0\|7#10000` |
| `500068005` | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |

## Skills

### Baptism of the Deep — Skill

id `502063` · JP 淵流の洗礼 · internal (CN) 渊流洗礼 · element Water Attribute

*Skill*  
Continuously fires a powerful jet of water forward, dealing Water DMG and increasing the Water DMG enemies take.

> Continuously fires a fierce jet of water forward, dealing up to {0} of ATK as Water DMG. Inflicts "Water DMG Taken Up (L)", increasing enemy Water DMG Taken by {1} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 61.2%\|9%\|0% | 80 | 0 | 0 |
| 2 | 73.6%\|9%\|0% | 80 | 0 | 0 |
| 3 | 92%\|9%\|0% | 80 | 0 | 0 |
| 4 | 110.4%\|9%\|0% | 80 | 0 | 0 |
| 5 | 122.8%\|9%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 4 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50206301` | `1#1530\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` | `1#2300\|2#0\|3#0\|7#10000` | `1#2760\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` |

### Bubble — Skill

id `502091` · JP バブル · internal (CN) 水泡 · element Water Attribute

*Skill*  
Fires small bubbles at enemies, dealing Water DMG and reducing enemy ATK.

> Fires 3 small bubbles that drift slowly toward the enemy. Deals {0} of ATK as Water DMG per 1 bubble. Inflicts "ATK Down (S)" on enemies, reducing their ATK by {1} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 4.4%\|2.5%\|0% | 15 | 0 | 0 |
| 2 | 5.3%\|2.5%\|0% | 15 | 0 | 0 |
| 3 | 6.6%\|2.5%\|0% | 15 | 0 | 0 |
| 4 | 8%\|2.5%\|0% | 15 | 0 | 0 |
| 5 | 8.9%\|2.5%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 4 s / base 4 s / Kibo Arena 6 s / mounted 4 s · GCD 2 s · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 4 s · Kibo vs. CD: 6 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50209101` | `1#440\|2#0\|3#0\|7#10000` | `1#530\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#800\|2#0\|3#0\|7#10000` | `1#890\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Star Tail — Co-op Attack

id `50006804` · JP スターテール · internal (CN) 星尾击 · element Water Attribute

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
| `500068000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Tidal Torrent — Mounted Skill

id `50006806` · JP 連潮の激流 · internal (CN) 坐骑技能 · element Water Attribute

*Mounted Skill*  
Fires Water Pillars ahead in succession, dealing {0} of ATK as Water DMG per 1 pillar.

> Fires Water Pillars ahead in succession, dealing **122.2%** of ATK as Water DMG per 1 pillar.

**Cooldown: Kibo 8 s / base 12 s / Kibo Arena 3 s / mounted 12 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 12 s · Kibo vs. CD: 3 s · mount CD: 12 s · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 501 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500068013` | `1#12220\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50006803` · internal (CN) 宠物大招瞬移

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

### Burst Flow — slot 3

id `50006807` · JP バーストフロー · internal (CN) 水流激涌 · element Water Attribute

*Special Skill*  
For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG to enemies hit.

> For 13s, changes its attack to firing successive Water Pillars ahead, dealing **74.9%** of ATK as Water DMG to enemies hit.

**Cooldown: none · Duration (text): 13 s**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500068006` | `1#5000\|2#0\|7#10000` |
| `500068007` | `1#3000\|2#0\|7#10000` |
| `500068008` | `1#0\|2#0\|7#10000` |

### Burst Flow — Arena Special

id `50006805` · JP バーストフロー · internal (CN) 水流激涌 · element Water Attribute

*Special Skill*  
For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG and inflicting "Armor Break" on enemies hit. Can stack. "Armor Break": Increases the target's DMG Taken.

> For 12s, changes its attack to firing successive Water Pillars ahead, dealing Water DMG equal to 140% of ATK to enemies hit. Also applies 1 stack of "Armor Break" (max 150 stacks, lasts 15s). "Armor Break": The target takes 1% more DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/460 · Duration (text): 12 s, 15 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500068006` | `1#5000\|2#0\|7#10000` |
| `500068007` | `1#3000\|2#0\|7#10000` |
| `500068008` | `1#0\|2#0\|7#10000` |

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
