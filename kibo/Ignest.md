# Ignest

JP イグネスト · pet id `500007` · unit `200043` · element Fire Attribute · tier (petrare) 1 · race Fantasy, Elemental · role Support

> Ignest could be called the embodiment of the will of fire. Its flames never go out. Its temperament has grown fiercer and more relentless. If you cross one, be ready to fight to the bitter end.

[← index](../README.md)

## Special Skill

### Scorching Flame Ring — Special Skill

id `50000702` · JP 灼熱の炎環 · internal (CN) 灼焰火环 · element Fire Attribute

*Special Skill*  
Creates a ring of fire around self, dealing Fire DMG to enemies. Also increases Fire DMG dealt by all allies.

> Creates a ring of fire around self, dealing {0} of ATK as Fire DMG to nearby enemies 3 times. Also increases Fire DMG dealt by all allies by {1} for 16s. The bonus increases by {2} per 100 of this Kibo's base EX Power, up to {3}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 927.9%\|1.5%\|0.4%\|7.5% | 210 | 0 | 0 |
| 2 | 1113.3%\|1.5%\|0.5%\|9% | 210 | 0 | 0 |
| 3 | 1391.7%\|1.5%\|0.7%\|11.3% | 210 | 0 | 0 |
| 4 | 1670.1%\|1.5%\|0.8%\|13.5% | 210 | 0 | 0 |
| 5 | 1855.5%\|1.5%\|0.9%\|15% | 210 | 0 | 0 |

**Cooldown: base 18 s / Kibo Arena 3 s / mounted 8 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 100 · Kibo initial SP: 20 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500007069` | `1#30930\|2#0\|7#10000` | `1#37110\|2#0\|7#10000` | `1#46390\|2#0\|7#10000` | `1#55670\|2#0\|7#10000` | `1#61850\|2#0\|7#10000` |
| `500007082` | `1#4000\|2#750\|7#10000\|8#150` | `1#5000\|2#900\|7#10000\|8#150` | `1#6533\|2#1130\|7#10000\|8#150` | `1#8000\|2#1350\|7#10000\|8#150` | `1#9000\|2#1500\|7#10000\|8#150` |
| `500028003` | `1#30930\|2#0\|7#10000` | `1#37110\|2#0\|7#10000` | `1#46390\|2#0\|7#10000` | `1#55670\|2#0\|7#10000` | `1#61850\|2#0\|7#10000` |

## Skills

### Fireball Collapse — Skill

id `501052` · JP 火球崩壊 · internal (CN) 裂解火球 · element Fire Attribute

*Skill*  
Fires 2 small Fireballs into the air and sends them toward enemies in sequence. When the Fireballs hit enemies, they split and home in on nearby enemies, dealing Fire DMG.

> Launches 2 small Fireballs into the air and sends them at the enemy in succession. Upon hitting an enemy or the ground, each splits into 2 small Fireballs that rise into the air and home in on the nearest enemy. Deals {0} of ATK as Fire DMG per 1 Fireball before splitting and {1} of ATK as Fire DMG per 1 Fireball after splitting.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 15.7%\|10.5%\|0% | 45 | 0 | 0 |
| 2 | 18.9%\|12.6%\|0% | 45 | 0 | 0 |
| 3 | 23.6%\|15.7%\|0% | 45 | 0 | 0 |
| 4 | 28.3%\|18.9%\|0% | 45 | 0 | 0 |
| 5 | 31.5%\|21%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 7 s / base 1 s / Kibo Arena 15 s / mounted 1 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7 s · CD: 1 s · Kibo vs. CD: 15 s · mount CD: 1 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50105201` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |
| `50105202` | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |

### Meteor Smash — Skill

id `501065` · JP メテオスマッシュ · internal (CN) 陨石坠落 · element Fire Attribute

*Skill*  
Summons 1 meteor overhead and drops it on the enemy, dealing Fire DMG.

> Summons 1 meteor overhead and drops it on the enemy, dealing {0} of ATK as Fire DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0%\|0% | 45 | 0 | 0 |
| 2 | 62.9%\|0%\|0% | 45 | 0 | 0 |
| 3 | 78.7%\|0%\|0% | 45 | 0 | 0 |
| 4 | 94.4%\|0%\|0% | 45 | 0 | 0 |
| 5 | 104.9%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 7 s / base 6 s / Kibo Arena 15 s / mounted 6 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7 s · CD: 6 s · Kibo vs. CD: 15 s · mount CD: 6 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50106501` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Ignest's Fireball — Co-op Attack

id `50000715` · JP イグネストの火球 · internal (CN) 焰灵火球 · element Fire Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires a flame shot at enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauges.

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
| `500007012` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50000703` · internal (CN) 宠物大招瞬移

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

### 焰灵偶-家园摸摸 — slot 50206

id `50000716` · internal (CN) 焰灵偶-家园摸摸

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 1 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 1 s · self CD: 3 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 2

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

### Trait — slot 603

id `5102046` · JP 特性 · internal (CN) 不稳定态-爆炸

-7987762654710342039

> -5979433198047864024

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 3 · lock range: 20.0 · cast priority: 4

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

### Scorching Flame Ring — Arena Special

id `50000730` · JP 灼熱の炎環 · internal (CN) 灼焰火环 · element Fire Attribute

*Special Skill*  
Creates a ring of fire around self to deal Fire DMG to enemies, then changes the weather to "Scorching Sun". "Scorching Sun": All on-field Fire Kibo deal more Fire DMG. Kibo of other elements take continuous Fire DMG.

> Creates a ring of fire around self, dealing Fire DMG equal to 120% of ATK to nearby enemies. Then resonates with the Star Vessels to change the weather to "Scorching Sun" for 30s. "Scorching Sun": Increases Fire DMG dealt by all on-field Fire Kibo by 30%. On-field Kibo of other elements take Fire DMG equal to 1% of their Max HP every second.

**Cooldown: base 12 s / mounted 8 s · SP 100/560 · Duration (text): 30 s**

**Logic** — logic type (6 = passive): 0 · CD: 12 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 560 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500007080` | `1#12000\|2#0\|7#10000` |

## Traits

### Energy Body — Trait (fixed)

id `5101302` · JP エネルギー体 · internal (CN) 能量体

Increases this Kibo's and partner Energy recovery rate by 12%.

> Increases this Kibo's and partner Energy recovery rate by 12%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510130201` | `1#1200\|2#0` |

[trait page / other Kibo with it](../traits/Energy_Body.md)

### Trait — Arena Trait (fixed)

id `51020007` · JP 特性 · internal (CN) 爆炎

*Trait*  
While on-field, increases allied Fire Kibo's Energy Recovery Efficiency. When near death, restores Energy to allied Fire Kibo. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Fire Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Fire Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200072` | `1#2000\|2#0\|7#10000` |
| `510200075` | `1#300\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020007.md)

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
