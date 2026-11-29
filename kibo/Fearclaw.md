# Fearclaw

JP フィアーク · pet id `500815` · unit `220512` · element Dark, Earth · tier (petrare) 4 · race Fantasy, Automaton · role Attack

> Fearing light, Fearclaw typically appears in farmland, near mountains of dead grass, or on desolate paths. Fearing light, he only quietly appears after dusk. He hugs a small wooden sword tightly, cherishing it as if it's his only support. Though timid, he follows his innate instincts to protect the quiet night. If someone enters his territory, Fearclaw, he somehow lifts and wields the wooden sword—with little power as an attack, yet desperately trying to distance himself from danger.

[← index](../README.md)

## Special Skill

### Shadow Blade — Special Skill

id `50081501` · JP 暗影の刃 · internal (CN) 暗影刀刃 · element Dark, Earth

*Special Skill*  
Attacks repeatedly, dealing Dark DMG to enemies. The final hit deals additional DMG based on the enemy's missing HP. Can spend 1 Dark Mark to deal EX DMG 1 time.

> Hits enemies repeatedly for up to {0} of ATK as Dark DMG. Follows up with the scythe, dealing {1} of ATK as Dark DMG 1 time and {2} of the enemy's missing HP as Dark DMG 1 time. Total DMG cannot exceed {3} of own ATK. Can consume 1 Dark Mark to deal EX DMG 1 time.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 916.4%\|122.2%\|16%\|183.2% | 210 | 0 | 0 |
| 2 | 1099.6%\|146.6%\|20%\|219.9% | 210 | 0 | 0 |
| 3 | 1374.1%\|183.2%\|24%\|274.9% | 210 | 0 | 0 |
| 4 | 1649.1%\|219.9%\|28%\|329.8% | 210 | 0 | 0 |
| 5 | 1832.3%\|244.3%\|32%\|366.5% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500815001` | `1#1600\|2#18320` | `1#2000\|2#21990` | `1#2400\|2#27490` | `1#2800\|2#32980` | `1#3200\|2#36650` |
| `500815002` | `1#12220\|2#0` | `1#14660\|2#0` | `1#18320\|2#0` | `1#21990\|2#0` | `1#24430\|2#0` |
| `500815004` | `1#12220\|2#0` | `1#14660\|2#0` | `1#18320\|2#0` | `1#21990\|2#0` | `1#24430\|2#0` |
| `500815005` | `1#12220\|2#0` | `1#14660\|2#0` | `1#18320\|2#0` | `1#21990\|2#0` | `1#24430\|2#0` |
| `500815007` | `1#12220\|2#0` | `1#14660\|2#0` | `1#18320\|2#0` | `1#21990\|2#0` | `1#24430\|2#0` |
| `500815008` | `1#12220\|2#0` | `1#14660\|2#0` | `1#18320\|2#0` | `1#21990\|2#0` | `1#24430\|2#0` |
| `500815009` | `1#10180\|2#0` | `1#12220\|2#0` | `1#15270\|2#0` | `1#18320\|2#0` | `1#20360\|2#0` |

## Skills

### Shadow Might — Skill

id `509002` · JP 暗影の巨力 · internal (CN) 暗影巨力 · element Dark

*Skill*  
Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0%\|0% | 35 | 0 | 0 |
| 2 | 62.9%\|0%\|0% | 35 | 0 | 0 |
| 3 | 78.7%\|0%\|0% | 35 | 0 | 0 |
| 4 | 94.4%\|0%\|0% | 35 | 0 | 0 |
| 5 | 104.9%\|0%\|0% | 35 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 8 s / Kibo Arena 12 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701354` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

### Shadow Slash — Skill

id `509003` · JP シャドウスラッシュ · internal (CN) 暗影斩 · element Dark

*Skill*  
Slashes forward, dealing Dark DMG to enemies ahead.

> Slashes forward, dealing {0} of ATK as Dark DMG to enemies ahead.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 39.3%\|0%\|0% | 25 | 0 | 0 |
| 2 | 47.2%\|0%\|0% | 25 | 0 | 0 |
| 3 | 2026/10/27 0:00:00 | 25 | 0 | 0 |
| 4 | 70.8%\|0%\|0% | 25 | 0 | 0 |
| 5 | 78.7%\|0%\|0% | 25 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 3 s / Kibo Arena 4.5 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 3 s · Kibo vs. CD: 4.5 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701355` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Fearclaw's Slashing — Co-op Attack

id `50081503` · JP フィアークの斬撃 · internal (CN) 幽幽斩击 · element Dark, Earth

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
| `500815006` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 幽幽稻草人-宠物大招瞬移 — Blink (helper)

id `50081502` · internal (CN) 幽幽稻草人-宠物大招瞬移 · element Dark, Earth

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2186572145362176 — World skill: Attack

id `509101` · JP 2186572145362176 · internal (CN) 暗-解密技能 · element Dark

*Skill*  
**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.01 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.01 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006945258636544 — World skill: Mining

id `700109` · JP 3006945258636544 · internal (CN) 关卡-沟通-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007374755366144 — World skill: Swift Step

id `700209` · JP 3007374755366144 · internal (CN) 关卡-开心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007804252095744 — slot 506

id `700309` · JP 3007804252095744 · internal (CN) 关卡-伤心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 2174073790530816 — slot 507

id `506191` · JP 2174073790530816 · internal (CN) 地-解密技能 · element Earth

*Skill*  
Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3006923783800064 — slot 508

id `700104` · JP 3006923783800064 · internal (CN) 关卡-沟通-地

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

### Dark Star — Skill

id `5090012` · JP 暗星 · internal (CN) 暗星 · element Dark

*Skill*  
Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Stone Throw — Skill

id `5060012` · JP 投石 · internal (CN) 投石 · element Earth

*Skill*  
Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Shadow Blade — Arena Special

id `50081505` · JP 暗影の刃 · internal (CN) 暗影刀刃 · element Dark, Earth

*Special Skill*  
Hits enemies repeatedly for Dark DMG. The final hit deals additional DMG based on the enemy's missing HP.

> Hits an enemy repeatedly for up to 135% of ATK as Dark DMG. Follows up with the scythe, dealing Dark DMG equal to 135% of ATK 1 time and Dark DMG equal to 25% of the enemy's missing HP 1 time.

**Cooldown: base 24 s / mounted 12 s · SP 100/510**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500815010` | `1#2700\|2#0\|7#10000` |
| `500815014` | `1#6750\|2#0\|7#10000` |
| `500815016` | `1#2500\|2#0\|7#10000` |

## Traits

### Overflowing Edge — Trait (fixed)

id `5101208` · JP 溢れる鋒芒 · internal (CN) 锋芒毕露

Increases this Kibo's DEF Penetration by 12%.

> Increases this Kibo's DEF Penetration by 12%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 2|4 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510120801` | `1#1200\|2#0` |

[trait page / other Kibo with it](../traits/Overflowing_Edge.md)

### Trait — Arena Trait (fixed)

id `51020816` · JP 特性 · internal (CN) 锐利镰刀

*Trait*  
Increases this Kibo's ATK and CRIT Rate and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field.

> Increases own ATK by 10% and CRIT Rate by 10%, and reduces own Max HP by 10%. While off-field, restores 25 Energy to self every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510208161` | `1#1000\|2#0\|7#10000` |
| `510208162` | `1#1000\|2#0\|7#10000` |
| `510208163` | `1#-1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020816.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Focused I](../factors/Focused_I.md) (`532053`)
- Innate factor pool: [Focused II](../factors/Focused_II.md) (`532054`)
- Innate factor pool: [Focused III](../factors/Focused_III.md) (`532055`)
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
