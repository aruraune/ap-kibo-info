# Wingriff

JP ウィングリフ · pet id `500056` · unit `220367` · element Wind, Light · tier (petrare) 6 · race Unique, Beast · role Attack

> Wingriffs have rich, beautiful wings, and can fly high for long periods and long distances with their powerful wings. Their personality is gentle, faithful, and elegant. As a fellow Kibo companion, Wingriff is highly popular among knights.

[← index](../README.md)

## Special Skill

### Gale's Sacred Feather — Special Skill

id `50005601` · JP 疾風の聖羽 · internal (CN) 疾风圣羽 · element Wind

*Special Skill*  
Attacks enemies for Wind DMG and increases this Kibo's and partner CRIT Rate. After a short time, the feathers explode, dealing additional Wind DMG.

> Fires 9 feathers forward. Each 1 feather deals {0} of ATK as Wind DMG and remains on the field. After a brief delay, releases energy and grants "CRIT Rate Up (L)" to self and partner, increasing CRIT Rate by {1} for 16s. At the same time, the feathers explode, dealing up to {2} of ATK as Wind DMG per 1 feather.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 377.8%\|5%\|252% | 350 | 0 | 0 |
| 2 | 453.4%\|5%\|302.4% | 350 | 0 | 0 |
| 3 | 566.7%\|5%\|377.7% | 350 | 0 | 0 |
| 4 | 680.1%\|5%\|453.3% | 350 | 0 | 0 |
| 5 | 755.6%\|5%\|503.7% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500056000` | `1#37780\|2#0\|7#10000` | `1#45340\|2#0\|7#10000` | `1#56670\|2#0\|7#10000` | `1#68010\|2#0\|7#10000` | `1#75560\|2#0\|7#10000` |
| `500056001` | `1#8400\|2#0\|7#10000` | `1#10080\|2#0\|7#10000` | `1#12590\|2#0\|7#10000` | `1#15110\|2#0\|7#10000` | `1#16790\|2#0\|7#10000` |
| `500056014` | `1#400\|2#0\|7#10000` | `1#480\|2#0\|7#10000` | `1#600\|2#0\|7#10000` | `1#720\|2#0\|7#10000` | `1#800\|2#0\|7#10000` |

## Skills

### Whirlwind Array — Skill

id `504033` · JP 旋風陣列 · internal (CN) 旋风阵列 · element Wind

*Skill*  
Summons 4 orbiting tornadoes that merge into a large tornado at the end, dealing Wind DMG to enemies.

> Summons 4 tornadoes that circle the enemy. Each tornado deals up to {0} of ATK as Wind DMG every 1s, lasting 1s. They then merge into a large tornado that deals up to {1} of ATK as Wind DMG every 1s, lasting 3.2s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 12.2%\|73.6%\|0% | 135 | 0 | 0 |
| 2 | 14.7%\|88%\|0% | 135 | 0 | 0 |
| 3 | 18.4%\|110.4%\|0% | 135 | 0 | 0 |
| 4 | 22%\|132%\|0% | 135 | 0 | 0 |
| 5 | 24.5%\|147.2%\|0% | 135 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 26 s / Kibo Arena 39 s / mounted 3 s · GCD 2 s · Duration (text): 1 s, 3.2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 26 s · Kibo vs. CD: 39 s · mount CD: 3 s · self CD: 26 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50403301` | `1#1220\|2#0\|3#0\|7#10000` | `1#1470\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` | `1#2200\|2#0\|3#0\|7#10000` | `1#2450\|2#0\|3#0\|7#10000` |
| `50403302` | `1#920\|2#0\|3#0\|7#10000` | `1#1100\|2#0\|3#0\|7#10000` | `1#1380\|2#0\|3#0\|7#10000` | `1#1650\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` |

### Moving Wind Blade — Skill

id `504071` · JP 移動風刃 · internal (CN) 风刃 · element Wind

*Skill*  
Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Fires 1 Wind Blade forward, dealing {0} of ATK as Wind DMG to enemies in its path.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9%\|0%\|0% | 15 | 0 | 0 |
| 2 | 26.2%\|0%\|0% | 15 | 0 | 0 |
| 3 | 32.8%\|0%\|0% | 15 | 0 | 0 |
| 4 | 39.3%\|0%\|0% | 15 | 0 | 0 |
| 5 | 43.7%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 4 s / Kibo Arena 6 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 4 s · Kibo vs. CD: 6 s · mount CD: 5 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50407101` | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Windwing Assault — Co-op Attack

id `50005603` · JP 風翼の猛撃 · internal (CN) 风翼猛击 · element Wind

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
| `500056003` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Thousand-Feather Gale — Mounted Skill

id `50005605` · JP 千羽の風襲 · internal (CN) 千羽风袭 · element Wind

*Mounted Skill*  
Fires a barrage of feathers forward, dealing {0} of ATK as Wind DMG per 1 feather.

> Fires a barrage of feathers forward, dealing **81.5%** of ATK as Wind DMG per 1 feather.

**Cooldown: Kibo 24 s / base 18 s / Kibo Arena 24 s / mounted 18 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 24 s · CD: 18 s · Kibo vs. CD: 24 s · mount CD: 18 s · GCD: 6 s · target type: 1 · lock range: 20.0 · pet logic tag: 501 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500056010` | `1#4890\|2#0\|7#10000` |
| `500056011` | `1#3260\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50005602` · internal (CN) 宠物大招瞬移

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

### Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal (CN) 光体连射 · element Light

*Skill*  
Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Wind Blade — Skill

id `5040013` · JP 風刃 · internal (CN) 风刃 · element Wind

*Skill*  
Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Gale's Sacred Feather — Arena Special

id `50005604` · JP 疾風の聖羽 · internal (CN) 疾风圣羽 · element Wind

*Special Skill*  
Fires a barrage of feathers ahead and detonates them, dealing Wind DMG repeatedly and restoring this Kibo's Energy.

> Fires 9 feathers forward, dealing Wind DMG equal to 78% of ATK per 1 feather. Also detonates the remaining feathers, dealing Wind DMG equal to 62.4% of ATK. Restores 100 Energy to self.

**Cooldown: base 24 s / mounted 12 s · SP 100/520**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 520 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500056005` | `1#7800\|2#0\|7#10000` |
| `500056007` | `1#6240\|2#0\|7#10000` |
| `500056012` | `1#100\|2#0\|7#10000` |

## Traits

### Lord of the Skies — Trait (fixed)

id `5101617` · JP 天空の領主 · internal (CN) 天空领主

When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

> When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

**Cooldown: — (passive) · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510161704` | `1#1800\|2#0` |

[trait page / other Kibo with it](../traits/Lord_of_the_Skies.md)

### Wind Pressure — 102 (fixed)

id `5101322` · JP 風圧 · internal (CN) 风压

After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

> After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

**Cooldown: — (passive) · Duration (text): 8 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510132202` | `1#900\|2#0` |

[trait page / other Kibo with it](../traits/Wind_Pressure.md)

### Trait — Arena Trait (fixed)

id `51020056` · JP 特性 · internal (CN) 狂风不息

*Trait*  
Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used. Can stack. At certain stack counts, "Stored Wind" enhances that Kibo Special Skill. "Stored Wind": Each 1 stack increases the holder's Kibo Special Skill DMG and Energy recovery.

> Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used (max 20 stacks). At certain stack counts, "Stored Wind" enhances that Kibo Special Skill: 5 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 10 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 15 stacks: All DMG dealt gains 20% DEF Penetration. "Stored Wind": Each 1 stack increases Kibo Special Skill DMG by 1.5% and Energy recovery by 10%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200561` | `1#150\|2#0\|7#10000` |
| `510200562` | `1#300\|2#0\|7#10000` |
| `510200564` | `1#4000\|2#0\|7#10000` |
| `510200567` | `1#2000\|2#0\|7#10000` |
| `510200570` | `1#10\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020056.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Free Spirit](../factors/Free_Spirit.md) (`536017`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
