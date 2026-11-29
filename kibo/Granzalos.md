# Granzalos

JP グランザロス · pet id `500053` · unit `220284` · element Earth · tier (petrare) 4 · race Unique, Scale · role Support

> Granzalos is an exceptionally gifted treasure hunter, able to dig precious metals and valuable gems out of the ground. Tame one and earn its friendship, and you may come into unexpected wealth. Just remember that what it considers treasure can be nothing more than junk that caught its eye.

[← index](../README.md)

## Special Skill

### Mountain-Piercing Strike — Special Skill

id `50005302` · JP 山穿の猛撃 · internal (CN) 钻山猛击 · element Earth

*Special Skill*  
Attacks enemies for Earth DMG and Taunts them. Also increases all allies' DEF.

> Rams forward with its armored head, dealing {0} of ATK as Earth DMG to enemies ahead 4 times. Taunts enemies in the area for 8s. Increases all allies' DEF by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}, for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 261.3%\|3.6%\|0.4%\|18% | 210 | 0 | 0 |
| 2 | 313.6%\|3.6%\|0.5%\|21.6% | 210 | 0 | 0 |
| 3 | 392%\|3.6%\|0.7%\|27% | 210 | 0 | 0 |
| 4 | 470.4%\|3.6%\|0.8%\|32.4% | 210 | 0 | 0 |
| 5 | 522.7%\|3.6%\|0.9%\|36% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 8 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500053001` | `1#411\|2#1800\|7#10000\|8#360` | `1#514\|2#2160\|7#10000\|8#360` | `1#669\|2#2700\|7#10000\|8#360` | `1#823\|2#3240\|7#10000\|8#360` | `1#926\|2#3600\|7#10000\|8#360` |
| `500053026` | `1#26130\|2#0\|7#10000` | `1#31360\|2#0\|7#10000` | `1#39200\|2#0\|7#10000` | `1#47040\|2#0\|7#10000` | `1#52270\|2#0\|7#10000` |

## Skills

### Rock Slab Slam — Skill

id `506081` · JP 岩板叩きつけ · internal (CN) 岩板砸击 · element Earth

*Skill*  
Summons a rock slab to strike enemies, dealing Earth DMG on hit.

> Summons 1 slab of rock near the enemy, dealing {0} of ATK as Earth DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9%\|0%\|0% | 15 | 0 | 0 |
| 2 | 26.2%\|0%\|0% | 15 | 0 | 0 |
| 3 | 32.8%\|0%\|0% | 15 | 0 | 0 |
| 4 | 39.3%\|0%\|0% | 15 | 0 | 0 |
| 5 | 43.7%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 4 s / Kibo Arena 6 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 4 s · Kibo vs. CD: 6 s · mount CD: 5 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 60.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50608101` | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

### Rock Pillar Array — Skill

id `506033` · JP 岩柱陣列 · internal (CN) 地刺阵列 · element Earth

*Skill*  
Spreads successive Rock Pillar Thrusts in a cone ahead, dealing Earth DMG to enemies in range.

> Triggers Rock Pillar Thrust at its feet. The attack spreads ahead in a cone until it covers the entire area, dealing up to {0} of ATK as Earth DMG to enemies in range.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 84.7%\|0%\|0% | 80 | 0 | 0 |
| 2 | 102.3%\|0%\|0% | 80 | 0 | 0 |
| 3 | 127.6%\|0%\|0% | 80 | 0 | 0 |
| 4 | 152.9%\|0%\|0% | 80 | 0 | 0 |
| 5 | 170.5%\|0%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 8 s / base 17 s / Kibo Arena 12 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 17 s · Kibo vs. CD: 12 s · mount CD: 5 s · self CD: 17 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50603301` | `1#770\|2#0\|3#0\|7#10000` | `1#930\|2#0\|3#0\|7#10000` | `1#1160\|2#0\|3#0\|7#10000` | `1#1390\|2#0\|3#0\|7#10000` | `1#1550\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Granzalos's Heavy Strike — Co-op Attack

id `50005304` · JP グランザロスの重撃 · internal (CN) 钻山重击 · element Earth

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Earth DMG and heavy damage to its Posture Gauge.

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
| `500053032` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Leyline Tremor — Mounted Skill

id `50005305` · JP 地脈の震波 · internal (CN) 宠物坐骑技能 · element Earth

*Mounted Skill*  
Sends a shockwave forward, dealing up to {0} of ATK as Earth DMG to enemies. Deals 1800 DMG to minerals.

> Sends a shockwave forward, dealing up to **399.1%** of ATK as Earth DMG to enemies. Deals 1800 DMG to minerals.

**Cooldown: Kibo 4 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 504 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500053042` | `1#410\|2#0\|7#10000` |
| `500053045` | `1#39910\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50005303` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2174073790530816 — World skill: Attack

id `506191` · JP 2174073790530816 · internal (CN) 地-解密技能 · element Earth

*Skill*  
Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006923783800064 — World skill: Mining

id `700104` · JP 3006923783800064 · internal (CN) 关卡-沟通-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3007353280529664 — World skill: Swift Step

id `700204` · JP 3007353280529664 · internal (CN) 关卡-开心-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3007782777259264 — slot 506

id `700304` · JP 3007782777259264 · internal (CN) 关卡-伤心-地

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

### Rock Spike — Skill

id `5060011` · JP 岩錐 · internal (CN) 岩锥 · element Earth

*Skill*  
Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `506001101` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` |

### Stone Throw — Skill

id `5060012` · JP 投石 · internal (CN) 投石 · element Earth

*Skill*  
Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Mountain-Piercing Strike — Arena Special

id `50005353` · JP 山穿の猛撃 · internal (CN) 钻山猛击 · element Earth

*Special Skill*  
Rams forward, dealing Earth DMG to enemies and shielding allied Kibo on the field.

> Rams forward with its armored head, dealing up to 419% of own ATK as Earth DMG to enemies ahead. Also shields allied Kibo on the field for 8% of this Kibo's Max HP for 10s.

**Cooldown: base 18 s / mounted 12 s · SP 100/600 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 600 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500053038` | `1#41900\|2#0\|7#10000` |
| `500053043` | `1#800\|2#10000\|7#10000` |

## Traits

### Layered Shell — Trait (fixed)

id `5101109` · JP 積層の角質 · internal (CN) 积层角质

While above 80% HP, reduces DMG Taken by 60%.

> While above 80% HP, reduces DMG Taken by 60%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510110901` | `1#6000\|2#0` |

[trait page / other Kibo with it](../traits/Layered_Shell.md)

### Trait — Arena Trait (fixed)

id `51020053` · JP 特性 · internal (CN) 坚甲

*Trait*  
Increases this Kibo's DEF and shield effectiveness.

> Increases own DEF by 15% and shield effectiveness by 25%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `51020034` | `1#2500\|2#0\|7#10000` |
| `51020036` | `1#1500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020053.md)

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
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
