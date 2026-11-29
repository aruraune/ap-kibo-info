# Nebulion

JP ネビュリオン · pet id `500220` · unit `220290` · element Dark, Lightning · tier (petrare) 9 · race Unique, Beast · role Support

Variant name: Variant Nebulion

> A rare Kibo whose movements are as mysterious as a ghost's. Its body bears intricate, beautiful patterns that never change. It is said to have a peculiar eye for beauty, preferring curves as smooth and edges as regular as possible.

[← index](../README.md)

## Special Skill

### Nebula Burst — Special Skill

id `50022001` · JP ネビュラバースト · internal (CN) 星云连射 · element Dark

*Special Skill*  
Attacks enemies repeatedly, dealing Dark DMG. Also increases Dark allies' ATK and inflicts "Dark Nebula" on enemies. "Dark Nebula": Increases the Dark DMG the target takes.

> Fires 10 missiles from the nebula, dealing {0} of ATK as Dark DMG per 1 missile. Then turns the nebula into a dark vortex and sends it forward, dealing up to {1} of ATK as Dark DMG and inflicting "Dark Nebula". The vortex then explodes for {2} of ATK as Dark DMG. Also increases Dark allies' ATK by {3} for 16s. The bonus rises by {4} per 100 of this Kibo's base ATK, up to {5}. "Dark Nebula": Increases the target's Dark DMG Taken by {6} per 1 stack (max 10 stacks, lasts 12s).

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 77.3%\|773.1%\|386.4%\|1.5%\|0.2%\|7.5%\|0.8% | 370 | 0 | 0 |
| 2 | 92.7%\|927%\|463.7%\|1.5%\|0.3%\|9%\|1% | 370 | 0 | 0 |
| 3 | 115.9%\|1159.2%\|579.6%\|1.5%\|0.4%\|11.3%\|1.2% | 370 | 0 | 0 |
| 4 | 139.1%\|1391.4%\|695.6%\|1.5%\|0.5%\|13.5%\|1.4% | 370 | 0 | 0 |
| 5 | 154.6%\|1545.3%\|772.9%\|1.5%\|0.5%\|15%\|1.6% | 370 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 12 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500220002` | `1#7730\|2#0\|7#10000` | `1#9270\|2#0\|7#10000` | `1#11590\|2#0\|7#10000` | `1#13910\|2#0\|7#10000` | `1#15460\|2#0\|7#10000` |
| `500220004` | `1#38640\|2#0\|7#10000` | `1#46370\|2#0\|7#10000` | `1#57960\|2#0\|7#10000` | `1#69560\|2#0\|7#10000` | `1#77290\|2#0\|7#10000` |
| `500220006` | `1#8590\|2#0\|7#10000` | `1#10300\|2#0\|7#10000` | `1#12880\|2#0\|7#10000` | `1#15460\|2#0\|7#10000` | `1#17170\|2#0\|7#10000` |
| `500220029` | `1#2308\|2#750\|7#10000\|8#150` | `1#2885\|2#900\|7#10000\|8#150` | `1#3769\|2#1130\|7#10000\|8#150` | `1#4615\|2#1350\|7#10000\|8#150` | `1#5192\|2#1500\|7#10000\|8#150` |

## Skills

### Darkness Laser — Skill

id `509026` · JP 暗黒レーザー · internal (CN) 黑暗射线 · element Dark

*Skill*  
Fires a Dark Laser ahead, dealing continuous Dark DMG.

> Fires a dark laser forward, dealing up to {0} of ATK as Dark DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 85.2%\|0% | 80 | 0 | 0 |
| 2 | 102.4%\|0% | 80 | 0 | 0 |
| 3 | 128%\|0% | 80 | 0 | 0 |
| 4 | 153.2%\|0% | 80 | 0 | 0 |
| 5 | 170.4%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 30 s / Kibo Arena 45 s / mounted 1 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 30 s · Kibo vs. CD: 45 s · mount CD: 1 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50902601` | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3200\|2#0\|3#0\|7#10000` | `1#3830\|2#0\|3#0\|7#10000` | `1#4260\|2#0\|3#0\|7#10000` |

### Dark Star Collapse — Skill

id `509023` · JP 暗星の崩壊 · internal (CN) 坍缩暗星 · element Dark

*Skill*  
Fires 4 dark stars at enemies, dealing Dark DMG. Every 3 uses of this skill, summons a shadow gate overhead. It releases a barrage of dark stars followed by 1 giant dark star, dealing Dark DMG. Every 6 uses of this skill, also fires 1 charged dark star. It explodes and scatters several dark stars, dealing Dark DMG to enemies.

> Fires 4 dark stars at enemies, dealing {0} of ATK as Dark DMG per 1 star. Every 3 uses of this skill, summons a shadow gate overhead. It releases a barrage of dark stars followed by 1 giant dark star, dealing up to {1} of ATK as Dark DMG to enemies. Every 6 uses of this skill, also fires 1 charged dark star. It explodes within a short time after impact, dealing up to {2} of ATK as Dark DMG. The blast scatters several dark stars that deal up to {3} of ATK as Dark DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17%\|102.1%\|93.8%\|42.5% | 80 | 0 | 0 |
| 2 | 20.4%\|122.5%\|112.4%\|51% | 80 | 0 | 0 |
| 3 | 25.6%\|153.5%\|140.8%\|64% | 80 | 0 | 0 |
| 4 | 30.7%\|183.8%\|168.6%\|76.5% | 80 | 0 | 0 |
| 5 | 34.1%\|204.2%\|187.4%\|85% | 80 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 1 s / Kibo Arena 1.5 s / mounted 1 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 1 s · self CD: 0.1 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50902503` | `1#1700\|2#0\|3#0\|7#10000` | `1#2040\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50902506` | `1#3410\|2#0\|3#0\|7#10000` | `1#4090\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#6820\|2#0\|3#0\|7#10000` |
| `509002311` | `1#850\|2#0\|3#0\|7#10000` | `1#1020\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` |
| `509002312` | `1#850\|2#0\|3#0\|7#10000` | `1#1020\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` |
| `509002313` | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1920\|2#0\|3#0\|7#10000` | `1#2300\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` |
| `509002314` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3840\|2#0\|3#0\|7#10000` | `1#4600\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` |
| `509002315` | `1#850\|2#0\|3#0\|7#10000` | `1#1020\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` |
| `509002316` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3840\|2#0\|3#0\|7#10000` | `1#4600\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Nebulion's Crushing Claws — Co-op Attack

id `50022004` · JP ネビュリオンの砕爪 · internal (CN) 星云碎爪 · element Dark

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
| `500220000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50022003` · internal (CN) 宠物大招瞬移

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

### 2177982210770176 — slot 507

id `507101` · JP 2177982210770176 · internal (CN) 雷-解密技能 · element Lightning

*Skill*  
Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3006928078767360 — slot 508

id `700105` · JP 3006928078767360 · internal (CN) 关卡-沟通-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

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

### Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal (CN) 暗影巨力 · element Dark

*Skill*  
Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 5 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 5 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Nebula Burst — Arena Special

id `50022006` · JP ネビュラバースト · internal (CN) 星云冲锋 · element Dark

*Special Skill*  
Fires nebula missiles and summons a dark vortex, repeatedly dealing Dark DMG to enemies and increasing their DMG Taken.

> Fires 10 missiles from a nebula, dealing Dark DMG equal to 57% of ATK per 1 missile and increasing enemy DMG Taken by 20% for 12s. Then turns the nebula into a dark vortex and sends it forward, dealing up to 223% of ATK as Dark DMG.

**Cooldown: base 18 s / mounted 12 s · Duration (text): 12 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 12 s · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500220025` | `1#9600\|2#0\|7#10000` |
| `500220027` | `1#5700\|2#0\|7#10000` |
| `500220030` | `1#12700\|2#0\|7#10000` |
| `500220031` | `1#-2000\|2#0\|7#10000` |

## Traits

### Chaos Nebula — Trait (fixed)

id `5101604` · JP カオスネビュラ · internal (CN) 混沌星云

After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

> After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510160401` | `1#0\|2#0` |

[trait page / other Kibo with it](../traits/Chaos_Nebula.md)

### Gloom Aura — 102 (fixed)

id `5101312` · JP 幽闇のオーラ · internal (CN) 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Cooldown: — (passive) · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131202` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Gloom_Aura.md)

### Trait — Arena Trait (fixed)

id `5102220` · JP 特性 · internal (CN) 星云身躯

*Trait*  
While on-field, increases DMG taken by all enemies. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases DMG Taken by all enemies by 20%. While off-field, restores 25 Energy to self every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510222002` | `1#-2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_5102220.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Pull of Starlight](../factors/Pull_of_Starlight.md) (`536001`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
