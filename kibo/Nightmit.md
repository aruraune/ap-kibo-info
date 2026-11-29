# Nightmit

JP ニートミット · pet id `500816` · unit `220513` · element Dark, Earth · tier (petrare) 4 · race Fantasy, Automaton · role Attack

> Nightmit searches for a territory it deems worthy and stakes its claim by driving a giant, sharp scythe into the ground. As a youngster it could only "guard in fear." Now it "stands watch, unshaken." Nightmit lets small Dark creatures make their homes on its body. It is always gentle and quiet with them. Perhaps it has never truly left its lonely youth behind.

[← index](../README.md)

## Special Skill

### Shadow Scythe — Special Skill

id `50081601` · JP 暗影の鎌 · internal (CN) 暗影收割 · element Dark, Earth

*Special Skill*  
Attacks repeatedly, dealing Dark DMG to enemies. The final hit deals additional DMG based on the enemy's missing HP. Can spend 1 Dark Mark to deal EX DMG 1 time.

> Spins and repeatedly charges at enemies, dealing up to {0} of ATK as Dark DMG. Then leaps and slashes 3 times. The first 2 slashes each deal up to {1} of ATK as Dark DMG. The last 1 deals up to {2} of ATK as Dark DMG. The final hit also deals {3} of the enemy's missing HP as Dark DMG, capped at {4} of ATK. Can consume 1 Dark Mark to deal EX DMG 1 time.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 513.8%\|266.3%\|307%\|16%\|244.3% | 280 | 0 | 0 |
| 2 | 616.5%\|319.5%\|368.4%\|20%\|293.2% | 280 | 0 | 0 |
| 3 | 770.7%\|399.4%\|460.5%\|24%\|366.5% | 280 | 0 | 0 |
| 4 | 924.8%\|479.3%\|552.6%\|28%\|439.8% | 280 | 0 | 0 |
| 5 | 1027.5%\|532.5%\|614%\|32%\|488.6% | 280 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500816000` | `1#6270\|2#0` | `1#7520\|2#0` | `1#9400\|2#0` | `1#11280\|2#0` | `1#12530\|2#0` |
| `500816001` | `1#16290\|2#0` | `1#19550\|2#0` | `1#24430\|2#0` | `1#29320\|2#0` | `1#32580\|2#0` |
| `500816002` | `1#16290\|2#0` | `1#19550\|2#0` | `1#24430\|2#0` | `1#29320\|2#0` | `1#32580\|2#0` |
| `500816003` | `1#1600\|2#24430` | `1#2000\|2#29320` | `1#2400\|2#36650` | `1#2800\|2#43980` | `1#3200\|2#48860` |
| `500816005` | `1#8140\|2#0` | `1#9770\|2#0` | `1#12220\|2#0` | `1#14660\|2#0` | `1#16290\|2#0` |
| `500816006` | `1#12220\|2#0` | `1#14660\|2#0` | `1#18320\|2#0` | `1#21990\|2#0` | `1#24430\|2#0` |

## Skills

### Shadow Barrage — Skill

id `509001` · JP 暗影連射 · internal (CN) 暗影连射 · element Dark

*Skill*  
Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 7.3%\|0%\|0% | 10 | 0 | 0 |
| 2 | 8.7%\|0%\|0% | 10 | 0 | 0 |
| 3 | 10.9%\|0%\|0% | 10 | 0 | 0 |
| 4 | 13.1%\|0%\|0% | 10 | 0 | 0 |
| 5 | 14.6%\|0%\|0% | 10 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 3 s / Kibo Arena 4.5 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 3 s · Kibo vs. CD: 4.5 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701353` | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

### Shadow Blast — Skill

id `509005` · JP 暗影爆破 · internal (CN) 暗影爆破 · element Dark

*Skill*  
Fires 1 large shadow ball at enemies, dealing Dark DMG. Then creates a shadow vortex that draws in nearby enemies and deals Dark DMG.

> Fires 1 large shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit. Also creates a shadow vortex that pulls nearby enemies in, then explodes and deals {1} of ATK as Dark DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 34.1%\|51.1%\|0% | 75 | 0 | 0 |
| 2 | 40.9%\|61.4%\|0% | 75 | 0 | 0 |
| 3 | 51.1%\|76.7%\|0% | 75 | 0 | 0 |
| 4 | 61.4%\|92%\|0% | 75 | 0 | 0 |
| 5 | 68.2%\|102.3%\|0% | 75 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 16 s / Kibo Arena 24 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 16 s · Kibo vs. CD: 24 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50900803` | `1#3410\|2#0\|3#0\|7#10000` | `1#4090\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#6820\|2#0\|3#0\|7#10000` |
| `50900804` | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#7670\|2#0\|3#0\|7#10000` | `1#9200\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Nightmit's Slash — Co-op Attack

id `50081603` · JP ニートミットの斬撃 · internal (CN) 暗夜斩击 · element Dark, Earth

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

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500816004` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 暗夜守望者-宠物大招瞬移 — Blink (helper)

id `50081602` · internal (CN) 暗夜守望者-宠物大招瞬移 · element Dark, Earth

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

### Shadow Scythe — Arena Special

id `50081605` · JP 暗影の鎌 · internal (CN) 暗影收割 · element Dark, Earth

*Special Skill*  
Hits enemies repeatedly for Dark DMG. The final hit deals additional DMG based on the enemy's missing HP.

> Hits an enemy repeatedly for up to 165% of ATK as Dark DMG. Follows up with the scythe, dealing Dark DMG equal to 174% of ATK 1 time and Dark DMG equal to 33% of the enemy's missing HP 1 time.

**Cooldown: base 24 s / mounted 12 s · SP 100/510**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500816007` | `1#5500\|2#0\|7#10000` |
| `500816010` | `1#8700\|2#0\|7#10000` |
| `500816011` | `1#3300\|2#0\|7#10000` |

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
