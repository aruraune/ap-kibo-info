# Electrily

JP エレキリー · pet id `500069` · unit `220428` · element Lightning, Light · tier (petrare) 6 · race Unique, Molt · role Attack

> An unusual Kibo resembling a praying mantis, though its body is built more like a machine. So little was known about it that it was once thought to be a relic of the Dragonkin civilization. Later research showed that it simply uses inorganic metal in place of the structures other Kibo use for mimicry. Why it evolved this way remains a mystery.

[← index](../README.md)

## Special Skill

### Playful Spin — Special Skill

id `50006901` · JP 無邪気な回旋 · internal (CN) 稚气回旋 · element Lightning

*Special Skill*  
Deals Lightning DMG to enemies and increases its Lightning partner's EX CRIT Rate.

> Spins, dealing up to {0} of ATK as Lightning DMG to nearby enemies. Also increases the Lightning partner's base EX CRIT Rate by {1} for 16s. The bonus rises by {2} per 100 of this Kibo's EX Power, up to {3}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1830.3%\|1.5%\|0.5%\|9% | 350 | 0 | 0 |
| 2 | 2196.5%\|1.5%\|0.6%\|10.8% | 350 | 0 | 0 |
| 3 | 2745.7%\|1.5%\|0.8%\|13.5% | 350 | 0 | 0 |
| 4 | 3294.8%\|1.5%\|1%\|16.2% | 350 | 0 | 0 |
| 5 | 3660.6%\|1.5%\|1.1%\|18% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500069001` | `1#32030\|2#0\|7#10000` | `1#38440\|2#0\|7#10000` | `1#48050\|2#0\|7#10000` | `1#57660\|2#0\|7#10000` | `1#64060\|2#0\|7#10000` |
| `500069005` | `1#54910\|2#0\|7#10000` | `1#65890\|2#0\|7#10000` | `1#82370\|2#0\|7#10000` | `1#98840\|2#0\|7#10000` | `1#109820\|2#0\|7#10000` |
| `500069006` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` |
| `500069012` | `1#5000\|2#900\|7#10000\|8#150` | `1#6200\|2#1080\|7#10000\|8#150` | `1#8000\|2#1350\|7#10000\|8#150` | `1#9800\|2#1620\|7#10000\|8#150` | `1#11000\|2#1800\|7#10000\|8#150` |

## Skills

### Lightning Spear — Skill

id `507051` · JP 雷槍 · internal (CN) 雷矛 · element Lightning

*Skill*  
Throws 1 lightning spear at the enemy, dealing Lightning DMG on hit and sticking in the ground. The spear explodes, dealing Lightning DMG to enemies in the area and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's actions.

> Throws 1 lightning spear at the enemy, dealing up to {0} of ATK as Lightning DMG on hit. The spear embeds in the ground, then explodes after a delay, dealing {1} of ATK as Lightning DMG to enemies in the area and inflicting 3 stacks of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 13.2%\|8.7% | 15 | 0 | 0 |
| 2 | 15.8%\|10.5% | 15 | 0 | 0 |
| 3 | 19.6%\|13.2% | 15 | 0 | 0 |
| 4 | 23.6%\|15.6% | 15 | 0 | 0 |
| 5 | 26.2%\|17.4% | 15 | 0 | 0 |

**Cooldown: Kibo 4 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s · Duration (text): 3 s, 9 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 1.6 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50705101` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#980\|2#0\|3#0\|7#10000` | `1#1180\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` |
| `50705102` | `1#290\|2#0\|3#0\|7#10000` | `1#350\|2#0\|3#0\|7#10000` | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#580\|2#0\|3#0\|7#10000` |

### Explosive Lightning Shot — Skill

id `507012` · JP 爆裂雷弾 · internal (CN) 爆裂雷弹 · element Lightning

*Skill*  
Fires 1 Thunder Ball. It explodes on hitting an enemy, dealing Lightning DMG to enemies within the blast.

> Fires 1 Lightning Orb. It explodes on hit, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0%\|0% | 45 | 0 | 0 |
| 2 | 63%\|0%\|0% | 45 | 0 | 0 |
| 3 | 78.6%\|0%\|0% | 45 | 0 | 0 |
| 4 | 94.4%\|0%\|0% | 45 | 0 | 0 |
| 5 | 104.8%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 10 s / base 10 s / Kibo Arena 10 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 10 s · CD: 10 s · Kibo vs. CD: 10 s · mount CD: 10 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701202` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Electrily's Charge — Co-op Attack

id `50006903` · JP エレキリーの突撃 · internal (CN) 导电冲击 · element Lightning

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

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
| `500069000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50006902` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2177982210770176 — World skill: Attack

id `507101` · JP 2177982210770176 · internal (CN) 雷-解密技能 · element Lightning

*Skill*  
Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006928078767360 — World skill: Mining

id `700105` · JP 3006928078767360 · internal (CN) 关卡-沟通-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007357575496960 — World skill: Swift Step

id `700205` · JP 3007357575496960 · internal (CN) 关卡-开心-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007787072226560 — slot 506

id `700305` · JP 3007787072226560 · internal (CN) 关卡-伤心-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 2182277178066176 — slot 507

id `508101` · JP 2182277178066176 · internal (CN) 光-解密技能 · element Light

*Skill*  
Light Puzzle Skill

> Light Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 3006940963669248 — slot 508

id `700108` · JP 3006940963669248 · internal (CN) 关卡-沟通-光

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal (CN) 雷弹 · element Lightning

*Skill*  
Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal (CN) 爆裂雷弹 · element Lightning

*Skill*  
Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Playful Spin — Arena Special

id `50006904` · JP 無邪気な回旋 · internal (CN) 稚气回旋 · element Lightning

*Special Skill*  
Increases this Kibo's CRIT Rate, then slashes ahead repeatedly, dealing Lightning DMG to enemies.

> Increases own CRIT Rate by 20% for 4s. Then slashes ahead repeatedly, dealing up to 438% of ATK as Lightning DMG. This DMG ignores 25% of enemy DEF.

**Cooldown: base 24 s / mounted 12 s · SP 100/510 · Duration (text): 4 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500069007` | `1#12600\|2#0\|7#10000` |
| `500069008` | `1#14600\|2#0\|7#10000` |
| `500069009` | `1#16600\|2#0\|7#10000` |
| `500069011` | `1#2000\|2#0\|7#10000` |

## Traits

### Conductive Body — Trait (fixed)

id `5101303` · JP 導電体 · internal (CN) 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510130301` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Conductive_Body.md)

### Trait — Arena Trait (fixed)

id `51020070` · JP 特性 · internal (CN) 电能护盾

*Trait*  
This Kibo gains a shield when it lands a critical hit.

> Scoring a critical hit grants self a shield equal to 8% of Max HP for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200702` | `1#800\|2#10000\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020070.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Herald of Thunder](../factors/Herald_of_Thunder.md) (`536016`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
