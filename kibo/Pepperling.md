# Pepperling

JP カラベッコ · pet id `500817` · unit `220485` · element Fire Attribute · tier (petrare) 3 · race Unique, Feather · role Support

> Pepperling is the young form of Pepperbird. It loves burrowing in the soil and is fairly mild-mannered. If angered, it sometimes rams others, but it can't do any serious harm. The vegetable growing on its head is edible and said to be popular for its moderate kick. For that reason, Pepperling has its leaves plucked much more often than Pepperbird.

[← index](../README.md)

## Special Skill

### It's Getting Hot — Special Skill

id `50081701` · JP 熱くなってきた · internal (CN) 太燃了 · element Fire Attribute

*Special Skill*  
Deals Fire DMG to enemies and increases their Fire DMG Taken.

> Flies up and dives toward enemies, crashing into the ground. Deals {0} of ATK as Fire DMG on hit and increases enemy Fire DMG Taken by {1} for 16s. The increase rises by {2} per 100 of own base EX Power, up to {3}. Then skims along the ground and breathes fire, dealing up to {4} of ATK as Fire DMG to nearby enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 148%\|1.5%\|0.4%\|7.5%\|591.9% | 155 | 0 | 0 |
| 2 | 177.6%\|1.5%\|0.5%\|9%\|710.4% | 155 | 0 | 0 |
| 3 | 222%\|1.5%\|0.7%\|11.3%\|888% | 155 | 0 | 0 |
| 4 | 266.4%\|1.5%\|0.8%\|13.5%\|1065.6% | 155 | 0 | 0 |
| 5 | 296%\|1.5%\|0.9%\|15%\|1183.8% | 155 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500817000` | `1#14800\|2#0` | `1#17760\|2#0` | `1#22200\|2#0` | `1#26640\|2#0` | `1#29600\|2#0` |
| `500817003` | `1#19730\|2#0` | `1#23680\|2#0` | `1#29600\|2#0` | `1#35520\|2#0` | `1#39460\|2#0` |
| `500817005` | `1#-4000\|2#-750\|7#10000\|8#-150` | `1#-5000\|2#-900\|7#10000\|8#-150` | `1#-6533\|2#-1130\|7#10000\|8#-150` | `1#-8000\|2#-1350\|7#10000\|8#-150` | `1#-9000\|2#-1500\|7#10000\|8#-150` |

## Skills

### Floating Fireball — Skill

id `501051` · JP 火球浮遊 · internal (CN) 浮游火球 · element Fire Attribute

*Skill*  
Launches 2 small Fireballs into the air and sends them toward enemies, dealing Fire DMG.

> Fires 2 small Fireballs into the air and sends them toward enemies, dealing {0} of ATK as Fire DMG per 1 Fireball.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 10.9%\|0%\|0% | 15 | 0 | 0 |
| 2 | 13.1%\|0%\|0% | 15 | 0 | 0 |
| 3 | 16.4%\|0%\|0% | 15 | 0 | 0 |
| 4 | 19.7%\|0%\|0% | 15 | 0 | 0 |
| 5 | 21.9%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 7 s / base 1 s / Kibo Arena 15 s / mounted 1 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 7 s · CD: 1 s · Kibo vs. CD: 15 s · mount CD: 1 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50105101` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1640\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2190\|2#0\|3#0\|7#10000` |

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

### Pepperling's Charge — Co-op Attack

id `50081703` · JP カラベッコの突進 · internal (CN) 椒椒冲撞 · element Fire Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies ahead, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauges.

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
| `500817002` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 椒鸡-宠物大招瞬移 — Blink (helper)

id `50081702` · internal (CN) 椒鸡-宠物大招瞬移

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

### Trait — slot 603

id `5102048` · JP 特性 · internal (CN) 部署支援-技能

*Trait*  
**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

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

### It's Getting Hot — Arena Special

id `50081704` · JP 熱くなってきた · internal (CN) 太燃了 · element Fire Attribute

*Special Skill*  
Deals Fire DMG to enemies and increases their Fire DMG Taken.

> Flies up, then dives at enemies and crashes into the ground. On hit, deals Fire DMG equal to 208% of ATK and increases the Fire DMG enemies take by 20% for 16s.

**Cooldown: base 30 s / mounted 12 s · SP 100/560 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · CD: 30 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500817006` | `1#20800\|2#0\|7#10000` |
| `500817007` | `1#-2000\|2#0\|7#10000` |

## Traits

### Charge Sigil — Trait (fixed)

id `5101502` · JP チャージの紋様 · internal (CN) 聚能花纹

Gaining a Mark restores 1 Energy to this Kibo.

> Gaining a Mark restores 1 Energy to this Kibo.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510150202` | `1#1\|2#0` |

[trait page / other Kibo with it](../traits/Charge_Sigil.md)

### Trait — Arena Trait (fixed)

id `51020818` · JP 特性 · internal (CN) 燃起来

*Trait*  
After using a Kibo Special Skill, restores Deployment Cost. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> After using a Kibo Special Skill, restores 1 Deployment Cost, up to 5 per 1 battle. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_51020818.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Fierce I](../factors/Fierce_I.md) (`532050`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
