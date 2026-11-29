# Seadro

JP シードロ · pet id `500097` · unit `200210` · element Water Attribute · tier (petrare) 5 · race Fantasy, Elemental · role Support

> It isn't particularly aggressive, but it's contrary by nature and prefers cool, dim places. It won't go out of its way to attack other creatures, but if you make the first move, you might get soaked.

[← index](../README.md)

## Special Skill

### Wave Attack — Special Skill

id `50009701` · JP ウェーブアタック · internal (CN) 水波冲击 · element Water Attribute

*Special Skill*  
Attacks enemies, dealing Water DMG and Taunting them. Also grants all allies 1 Water Mark.

> Rams forward, dealing up to {0} of ATK as Water DMG and Taunting enemies hit for 10s. Also increases Water allies' DEF by {1} for 16s. The bonus rises by {2} per 100 of this Kibo's base DEF, up to {3}. Grants all allies 1 Water Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 141.2%\|3.6%\|1.8%\|18% | 155 | 0 | 0 |
| 2 | 169.6%\|3.6%\|2.3%\|21.6% | 155 | 0 | 0 |
| 3 | 212%\|3.6%\|2.9%\|27% | 155 | 0 | 0 |
| 4 | 254.4%\|3.6%\|3.6%\|32.4% | 155 | 0 | 0 |
| 5 | 282.8%\|3.6%\|4.1%\|36% | 155 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 10 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500097000` | `1#3530\|2#0\|7#10000` | `1#4240\|2#0\|7#10000` | `1#5300\|2#0\|7#10000` | `1#6360\|2#0\|7#10000` | `1#7070\|2#0\|7#10000` |
| `500097007` | `1#18000\|2#1800\|7#10000\|8#360` | `1#22500\|2#2160\|7#10000\|8#360` | `1#29250\|2#2700\|7#10000\|8#360` | `1#36000\|2#3240\|7#10000\|8#360` | `1#40500\|2#3600\|7#10000\|8#360` |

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

### Water Bomb — Skill

id `502012` · JP 水爆弾 · internal (CN) 水爆弹 · element Water Attribute

*Skill*  
Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large water ball at enemies, dealing {0} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0%\|0% | 45 | 0 | 0 |
| 2 | 62.9%\|0%\|0% | 45 | 0 | 0 |
| 3 | 78.7%\|0%\|0% | 45 | 0 | 0 |
| 4 | 94.4%\|0%\|0% | 45 | 0 | 0 |
| 5 | 104.9%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50201201` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Seadro's Iron Fist — Co-op Attack

id `50009704` · JP シードロの鉄拳 · internal (CN) 岩灵冲拳 · element Water Attribute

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
| `500097001` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50009703` · internal (CN) 宠物大招瞬移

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

### Wave Attack — Arena Special

id `50009705` · JP ウェーブアタック · internal (CN) 水波冲击 · element Water Attribute

*Special Skill*  
Attacks enemies for Water DMG and inflicts Taunt.

> Charges ahead, dealing up to 251% of ATK as Water DMG to enemies hit. Taunts enemies in range for 6s.

**Cooldown: base 18 s / mounted 12 s · SP 100/600 · Duration (text): 6 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 600 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500097008` | `1#25100\|2#0\|7#10000` |
| `500098010` | `1#6000\|2#0\|7#10000` |

## Traits

### Rock Armor — Trait (fixed)

id `5101107` · JP 岩甲 · internal (CN) 岩甲

Increases own DEF by 28%.

> Increases own DEF by 28%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510110701` | `1#2800\|2#0` |

[trait page / other Kibo with it](../traits/Rock_Armor.md)

### Trait — Arena Trait (fixed)

id `51020098` · JP 特性 · internal (CN) 水岩

*Trait*  
When dealing DMG while "Soaked", consumes "Soaked" to shield allied Kibo on the field. When taking DMG, applies "Soaked" to nearby allied Kibo. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

> When dealing DMG while "Soaked" is active, consumes "Soaked" to grant on-field allied Kibo a shield equal to 10% of this Kibo's Max HP for 10s. Can trigger up to 1 time every 5s. When taking DMG, grants "Soaked" to nearby allied Kibo. Can trigger up to 1 time every 8s. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

**Cooldown: — (passive) · Duration (text): 5 s, 8 s, 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200985` | `1#1000\|2#10000\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020098.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
