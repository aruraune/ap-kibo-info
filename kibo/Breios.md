# Breios

JP ブレイオス · pet id `500039` · unit `200201` · element Fire Attribute · tier (petrare) 4 · race Unique, Beast · role Attack

Variant name: Variant Breios

> This Kibo is distinguished by its large, imposing curved horns and thick coat. The fierce flames that sweep over its body are Fire energy from the Star Vessel made manifest. With training, it can regulate their intensity and keep them from starting large fires.

[← index](../README.md)

## Special Skill

### Explosive Stomp — Special Skill

id `50003901` · JP 爆炎の踏破 · internal (CN) 爆炎踏击 · element Fire Attribute

*Special Skill*  
Attacks enemies and triggers an explosion, dealing Fire DMG. Consumes 1 Fire Mark to deal EX DMG and increase this Kibo's EX Power.

> Stomps the enemy, triggering an explosion that deals up to {0} of ATK as Fire DMG. Spending 1 Fire Mark deals EX DMG 1 time. Also gains "EX Power Up (S)", increasing own EX Power by {1} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1080.5%\|4.5% | 210 | 0 | 0 |
| 2 | 1296.5%\|4.5% | 210 | 0 | 0 |
| 3 | 1621%\|4.5% | 210 | 0 | 0 |
| 4 | 1945%\|4.5% | 210 | 0 | 0 |
| 5 | 2161%\|4.5% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 8 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500039003` | `1#21610\|2#0\|7#10000` | `1#25930\|2#0\|7#10000` | `1#32420\|2#0\|7#10000` | `1#38900\|2#0\|7#10000` | `1#43220\|2#0\|7#10000` |
| `500039004` | `1#21610\|2#0\|7#10000` | `1#25930\|2#0\|7#10000` | `1#32420\|2#0\|7#10000` | `1#38900\|2#0\|7#10000` | `1#43220\|2#0\|7#10000` |
| `500039113` | `1#6480\|2#0\|7#10000` | `1#9070\|2#0\|7#10000` | `1#11660\|2#0\|7#10000` | `1#14260\|2#0\|7#10000` | `1#16850\|2#0\|7#10000` |

## Skills

### Scattering Fireball — Skill

id `501005` · JP 飛散する火球 · internal (CN) 飞溅火球 · element Fire Attribute

*Skill*  
Fires 1 large Fireball from above at the target location. On impact, it scatters 3 small Fireballs backward, dealing Fire DMG.

> Fires 1 large Fireball from the air at the target location, dealing {0} of ATK as Fire DMG. On impact it explodes, dealing {1} of ATK as Fire DMG and scattering 3 small Fireballs behind it. Per 1 Fireball, deals {2} of ATK as Fire DMG, then explodes on impact for {3} of ATK as Fire DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 10.5%\|13.1%\|13.1%\|15.7% | 45 | 0 | 0 |
| 2 | 12.6%\|15.7%\|15.7%\|18.9% | 45 | 0 | 0 |
| 3 | 15.7%\|19.7%\|19.7%\|23.6% | 45 | 0 | 0 |
| 4 | 18.9%\|23.6%\|23.6%\|28.3% | 45 | 0 | 0 |
| 5 | 21%\|26.2%\|26.2%\|31.5% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 12 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 12 s · mount CD: 10 s · self CD: 8 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50100501` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |
| `50100502` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |
| `50100503` | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `50100504` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |
| `50701316` | `1#3500\|2#0\|3#0\|7#10000` | `1#4200\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#6990\|2#0\|3#0\|7#10000` |

### Flame Charge — Skill

id `501010` · JP 火炎の突撃 · internal (CN) 火焰冲撞 · element Fire Attribute

*Skill*  
Rams forward, dealing Fire DMG to enemies in the area.

> Rams forward, dealing {0} of ATK as Fire DMG to enemies ahead.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 39.3%\|0%\|0% | 25 | 0 | 0 |
| 2 | 47.2%\|0%\|0% | 25 | 0 | 0 |
| 3 | 59%\|0%\|0% | 25 | 0 | 0 |
| 4 | 70.8%\|0%\|0% | 25 | 0 | 0 |
| 5 | 78.7%\|0%\|0% | 25 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 3 s / Kibo Arena 4.5 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 3 s · Kibo vs. CD: 4.5 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701319` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Breios's Charge — Co-op Attack

id `50003904` · JP ブレイオスの突進 · internal (CN) 炎羊冲撞 · element Fire Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500039008` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Great Leap — Mounted Skill

id `50003907` · JP 大跳躍 · internal (CN) 坐骑技能 · element Fire Attribute

*Mounted Skill*  
Pushes off lightly and leaps far forward.

> Pushes off lightly and leaps far forward.

**Cooldown: Kibo 4 s / base 18 s / Kibo Arena 27 s / mounted 18 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 18 s · Kibo vs. CD: 27 s · mount CD: 18 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 505 · cast priority: 4

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50003903` · internal (CN) 宠物大招瞬移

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

### Explosive Stomp — Arena Special

id `50003910` · JP 爆炎の踏破 · internal (CN) 爆炎踏击 · element Fire Attribute

*Special Skill*  
Attacks enemies and triggers an explosion, dealing Fire DMG.

> Stomps the enemy, triggering an explosion that deals up to 667% of ATK as Fire DMG.

**Cooldown: base 5 s / mounted 8 s · SP 100/470**

**Logic** — logic type (6 = passive): 0 · CD: 5 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 470 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500039019` | `1#32000\|2#0\|7#10000` |
| `500039020` | `1#34700\|2#0\|7#10000` |
| `500039021` | `1#1000\|2#0\|7#10000` |

## Traits

### Elemental Horns — Trait (fixed)

id `5101221` · JP 元素の角 · internal (CN) 元素之角

Increases this Kibo's All Elemental DMG dealt by 14%.

> Increases this Kibo's All Elemental DMG dealt by 14%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510122101` | `1#1400\|2#0` |
| `510122102` | `1#1400\|2#0` |
| `510122103` | `1#1400\|2#0` |
| `510122104` | `1#1400\|2#0` |
| `510122105` | `1#1400\|2#0` |
| `510122106` | `1#1400\|2#0` |
| `510122107` | `1#1400\|2#0` |
| `510122108` | `1#1400\|2#0` |
| `510122109` | `1#1400\|2#0` |
| `510122110` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Elemental_Horns.md)

### Trait — Arena Trait (fixed)

id `51020039` · JP 特性 · internal (CN) 燃角

*Trait*  
Increases this Kibo's ATK and CRIT Rate and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Increases own ATK by 10% and CRIT Rate by 5%, and reduces own Max HP by 10%. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3|4 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200391` | `1#-1000\|2#0\|7#10000` |
| `510200392` | `1#1000\|2#0\|7#10000` |
| `510200393` | `1#500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020039.md)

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
