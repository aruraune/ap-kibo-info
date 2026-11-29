# Drablaze

JP ドラグブレイズ · pet id `500766` · unit `220451` · element Fire Attribute · tier (petrare) 6 · race Unique, Scale · role Attack

> Drablaze rules over volcanoes and magma. Its sturdy shell can withstand any heat, and its fiery breath melts solid rock. Noble and never cruel, Drablaze guards its fiery domain and preserves the balance there. Unless provoked, it won't leave its territory of its own accord. Legend has it that anyone who earns Drablaze's approval may ride on its back, crossing blazing magma and seas of fire as if riding a moving volcano.

[← index](../README.md)

## Special Skill

### Dragonfire Descent — Special Skill

id `50076601` · JP 竜炎降臨 · internal (CN) 龙炎降世 · element Fire Attribute

*Special Skill*  
Increases CRIT Rate and CRIT DMG for this Kibo and Fire partner. Then repeatedly attacks enemies, dealing Fire DMG.

> Grants self and Fire partner "Wildfire", increasing CRIT Rate by {0} and CRIT DMG by {1} for 16s. A fire dragon descends from the sky and slams into the target area, dealing up to {2} of ATK as Fire DMG to enemies. It then breathes scorching fire, dealing up to {3} of ATK as Fire DMG to enemies. Its breath leaves embers that explode after the 2nd sweep, dealing up to {4} of ATK as additional Fire DMG to enemies in the area.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 8%\|15%\|407.3%\|542.3%\|407.3% | 265 | 0 | 0 |
| 2 | 9.6%\|18%\|488.5%\|651.7%\|488.6% | 265 | 0 | 0 |
| 3 | 12%\|22.5%\|610.8%\|814.2%\|610.7% | 265 | 0 | 0 |
| 4 | 14.4%\|27%\|733.1%\|977.7%\|733.1% | 265 | 0 | 0 |
| 5 | 16%\|30%\|814.3%\|1086.1%\|814.4% | 265 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 8 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500766014` | `1#13570\|2#0` | `1#16290\|2#0` | `1#20360\|2#0` | `1#24430\|2#0` | `1#27150\|2#0` |
| `500766021` | `1#6790\|2#0` | `1#8140\|2#0` | `1#10180\|2#0` | `1#12220\|2#0` | `1#13570\|2#0` |
| `500766023` | `1#3390\|2#0` | `1#4070\|2#0` | `1#5090\|2#0` | `1#6110\|2#0` | `1#6790\|2#0` |
| `500766024` | `1#6790\|2#0` | `1#8140\|2#0` | `1#10180\|2#0` | `1#12220\|2#0` | `1#13570\|2#0` |
| `500766032` | `1#13570\|2#0` | `1#16290\|2#0` | `1#20360\|2#0` | `1#24430\|2#0` | `1#27150\|2#0` |
| `500766040` | `1#6790\|2#0` | `1#8140\|2#0` | `1#10180\|2#0` | `1#12220\|2#0` | `1#13570\|2#0` |
| `500766041` | `1#9050\|2#0` | `1#10860\|2#0` | `1#13570\|2#0` | `1#16290\|2#0` | `1#18100\|2#0` |
| `500766042` | `1#2710\|2#0` | `1#3260\|2#0` | `1#4070\|2#0` | `1#4890\|2#0` | `1#5430\|2#0` |
| `500766059` | `1#3886\|2#3200\|7#10000\|8#480\|9#480` | `1#4800\|2#3840\|7#10000\|8#480\|9#480` | `1#6171\|2#4800\|7#10000\|8#480\|9#480` | `1#7543\|2#5760\|7#10000\|8#480\|9#480` | `1#8457\|2#6400\|7#10000\|8#480\|9#480` |
| `500766065` | `1#800` | `1#960` | `1#1200` | `1#1440` | `1#1600` |
| `500766066` | `1#1500` | `1#1800` | `1#2250` | `1#2700` | `1#3000` |

## Skills

### Meteor Shower — Skill

id `501015` · JP メテオシャワー · internal (CN) 陨石雨 · element Fire Attribute

*Skill*  
Rains multiple meteors near the target location, dealing Fire DMG.

> Rains 6 meteors near the target location, dealing {0} of ATK as Fire DMG per 1 meteor.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.3%\|0%\|0% | 80 | 0 | 0 |
| 2 | 25.6%\|0%\|0% | 80 | 0 | 0 |
| 3 | 32%\|0%\|0% | 80 | 0 | 0 |
| 4 | 38.3%\|0%\|0% | 80 | 0 | 0 |
| 5 | 42.6%\|0%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 13 s · public CD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50101501` | `1#6560\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9830\|2#0\|3#0\|7#10000` | `1#11800\|2#0\|3#0\|7#10000` | `1#13110\|2#0\|3#0\|7#10000` |
| `50101502` | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3200\|2#0\|3#0\|7#10000` | `1#3830\|2#0\|3#0\|7#10000` | `1#4260\|2#0\|3#0\|7#10000` |

### Spreading Flame Pillars — Skill

id `501026` · JP 火柱拡散 · internal (CN) 扩散火柱 · element Fire Attribute

*Skill*  
Raises 1 Flame Pillar at the target location, then spreads a few Flame Pillars around it, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG. Then spreads 2 more Flame Pillars outward, dealing {1} of ATK as Fire DMG per 1 pillar.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 15.7%\|28.9% | 45 | 0 | 0 |
| 2 | 18.9%\|34.6% | 45 | 0 | 0 |
| 3 | 23.6%\|43.3% | 45 | 0 | 0 |
| 4 | 28.3%\|52% | 45 | 0 | 0 |
| 5 | 31.5%\|57.7% | 45 | 0 | 0 |

**Cooldown: Kibo 7 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 8 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50102604` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |
| `50102605` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1180\|2#0\|3#0\|7#10000` | `1#1420\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` |
| `50102606` | `1#2100\|2#0\|3#0\|7#10000` | `1#2520\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3780\|2#0\|3#0\|7#10000` | `1#4200\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Drablaze's Strong Wings — Co-op Attack

id `50076604` · JP ドラグブレイズの堅翼 · internal (CN) 燎焰坚翼 · element Fire Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Slashes forward, dealing {0} of ATK as Fire DMG to enemies in the area and heavy damage to their Posture Gauges.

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
| `500766013` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Mounted Skill

### Blazing Storm — Mounted Skill

id `50076607` · JP 熾炎ストーム · internal (CN) 炽炎风暴 · element Fire Attribute

*Mounted Skill*  
Breathes fire forward, dealing up to {0} of ATK as Fire DMG to enemies.

> Breathes fire forward, dealing up to **1224%** of ATK as Fire DMG to enemies.

**Cooldown: Kibo 2.5 s / base 30 s / Kibo Arena 5 s / mounted 30 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 30 s · Kibo vs. CD: 5 s · mount CD: 30 s · GCD: 6 s · target type: 1 · lock range: 30.0 · pet logic tag: 501 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500766057` | `1#2400\|2#0\|7#10000` |

## Helper skills

### 燎焰炽龙-大招瞬移 — Blink (helper)

id `50076603` · internal (CN) 燎焰炽龙-大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2152212406994176 — World skill: Attack

id `501101` · JP 2152212406994176 · internal (CN) 火-解密技能 · element Fire Attribute

*Skill*  
Fire Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006910898898176 — World skill: Mining

id `700101` · JP 3006910898898176 · internal (CN) 关卡-沟通-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3007340395627776 — World skill: Swift Step

id `700201` · JP 3007340395627776 · internal (CN) 关卡-开心-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3007769892357376 — slot 506

id `700301` · JP 3007769892357376 · internal (CN) 关卡-伤心-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Fireball — Skill

id `5010012` · JP ファイアボール · internal (CN) 火球 · element Fire Attribute

*Skill*  
Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal (CN) 爆裂火球 · element Fire Attribute

*Skill*  
Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Dragonfire Descent — Arena Special

id `50076610` · JP 竜炎降臨 · internal (CN) 龙炎降世 · element Fire Attribute

*Special Skill*  
Hits enemies repeatedly, dealing Fire DMG. Enhances this skill once "Ragefire" reaches the required amount. "Ragefire": Increases the target's Max HP.

> The fire dragon dives into the target area, dealing Fire Damage equal to 8% of this Kibo's Max HP. It then breathes fire, dealing up to 16% of this Kibo's Max HP as Fire Damage. At the following "Fury" thresholds, the skill gains additional effects: 60 stacks: The breath leaves embers in its path. After the second sweep, they explode, dealing additional Fire Damage equal to 18% of this Kibo's Max HP to enemies in range. 120 stacks: The additional effect deals Fire Damage that ignores DEF. 180 stacks: All damage from this skill is Fire Damage that ignores DEF. "Fury": Each stack increases the holder's Max HP by 1.5%.

**Cooldown: base 18 s / Kibo Arena 6 s / mounted 8 s · SP 100/510**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · Kibo vs. CD: 6 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 510 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500766045` | `1#800\|2#0` |
| `500766046` | `1#800\|2#0` |
| `500766047` | `1#1800\|2#0` |
| `500766053` | `1#1800\|2#0` |
| `500766054` | `1#800\|2#0` |
| `500766055` | `1#800\|2#0` |

## Traits

### Dragonfire — Trait (fixed)

id `520169` · JP 竜炎 · internal (CN) 龙炎

At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

> At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `520169002` | `1#5400\|2#0` |
| `520169004` | `1#-1800\|2#0` |

[trait page / other Kibo with it](../traits/Dragonfire.md)

### Dragon Bloodline — 102 (fixed)

id `5101201` · JP 竜族の血脈 · internal (CN) 龙族血脉

Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

> Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510120101` | `1#470\|2#0` |
| `510120102` | `1#470\|2#0` |
| `510120103` | `1#470\|2#0` |

[trait page / other Kibo with it](../traits/Dragon_Bloodline.md)

### Trait — Arena Trait (fixed)

id `51020766` · JP 特性 · internal (CN) 龙怒

*Trait*  
Accumulates "Smoldering Ragefire" whenever it takes DMG. Using a Kibo Special Skill consumes all accumulated "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP.

> Gains 1 stack of "Smoldering Ragefire" each time it takes DMG. Using a Kibo Special Skill consumes all "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP by 1.5% per 1 stack.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_51020766.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Overheat](../factors/Overheat.md) (`536024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
