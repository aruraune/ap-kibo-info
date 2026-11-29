# Firock

JP フィーロック · pet id `500212` · unit `220459` · element Fire Attribute · tier (petrare) 5 · race Fantasy, Elemental · role Support

> Firock retain the calm disposition they had as Fidro and rarely start a fight. Anger one, though, and it quickly turns dangerous, hurling countless rocks wreathed in searing flames at its enemy.

[← index](../README.md)

## Special Skill

### Explosive Rock Ward — Special Skill

id `50021201` · JP 爆岩の守護 · internal (CN) 爆岩护盾 · element Fire Attribute

*Special Skill*  
Slams the ground, dealing Fire DMG to enemies and creating a shield that counterattacks. Also grants all allies 1 Fire Mark.

> Slams the ground, dealing up to {0} of ATK as Fire DMG to nearby enemies. Raises a shield that blocks attacks and explodes when an enemy touches it, dealing {1} of this Kibo's ATK as Fire DMG to enemies in the area. Also grants all allies 1 Fire Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 291.9%\|194.5% | 280 | 0 | 0 |
| 2 | 350.1%\|233.4% | 280 | 0 | 0 |
| 3 | 437.7%\|291.8% | 280 | 0 | 0 |
| 4 | 525.3%\|350.1% | 280 | 0 | 0 |
| 5 | 583.5%\|389% | 280 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500212000` | `1#9730\|2#0\|7#10000` | `1#11670\|2#0\|7#10000` | `1#14590\|2#0\|7#10000` | `1#17510\|2#0\|7#10000` | `1#19450\|2#0\|7#10000` |

## Skills

### Flame Pillar Collapse — Skill

id `501023` · JP 火柱崩壊 · internal (CN) 裂解火柱 · element Fire Attribute

*Skill*  
Raises 1 Flame Pillar at the target location, then spreads more Flame Pillars outward, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG. Then spreads 4 Flame Pillars around it, dealing {1} of ATK as Fire DMG per 1 pillar.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17%\|17.1% | 80 | 0 | 0 |
| 2 | 20.5%\|20.5% | 80 | 0 | 0 |
| 3 | 25.6%\|25.6% | 80 | 0 | 0 |
| 4 | 30.7%\|30.7% | 80 | 0 | 0 |
| 5 | 34.1%\|34.1% | 80 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 13 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50102301` | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50102302` | `1#1070\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` | `1#1600\|2#0\|3#0\|7#10000` | `1#1920\|2#0\|3#0\|7#10000` | `1#2130\|2#0\|3#0\|7#10000` |
| `50102303` | `1#640\|2#0\|3#0\|7#10000` | `1#770\|2#0\|3#0\|7#10000` | `1#960\|2#0\|3#0\|7#10000` | `1#1150\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` |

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

## Co-op Attack

### Firock's Heavy Strike — Co-op Attack

id `50021204` · JP フィーロックの重撃 · internal (CN) 火卫重击 · element Fire Attribute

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

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500212003` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Scorching Charge — Mounted Skill

id `50021206` · JP 灼焔の突進 · internal (CN) 火岩卫-坐骑技能 · element Fire Attribute

*Mounted Skill*  
Dismounts on activation. Charges forward and rams enemies, dealing up to {0} of ATK as Fire DMG.

> Dismounts on activation. Charges forward and rams enemies, dealing up to **399%** of ATK as Fire DMG.

**Cooldown: Kibo 8 s / base 30 s / Kibo Arena 3 s / mounted 30 s**

**Logic** — logic type (6 = passive): 8 · Kibo CD (default): 8 s · CD: 30 s · Kibo vs. CD: 3 s · mount CD: 30 s · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 501 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500212006` | `1#13300\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50021203` · internal (CN) 宠物大招瞬移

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

### Explosive Rock Ward — Arena Special

id `50021205` · JP 爆岩の守護 · internal (CN) 爆岩护盾 · element Fire Attribute

*Special Skill*  
Slams the ground, dealing Fire DMG to enemies and creating a shield that counterattacks.

> Slams the ground, dealing Fire DMG equal to 563% of ATK to nearby enemies and deploying 1 shield that absorbs damage for 5s. When an enemy touches it, the shield explodes in retaliation, dealing Fire DMG equal to 805% of this Kibo's ATK to enemies in range.

**Cooldown: base 24 s / Kibo Arena 11.6 s / mounted 12 s · SP 100/600 · Duration (text): 5 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 11.6 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 600 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500212005` | `1#56300\|2#0\|7#10000` |

## Traits

### Rock Armor — Trait (fixed)

id `5101107` · JP 岩甲 · internal (CN) 岩甲

Increases own DEF by 28%.

> Increases own DEF by 28%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510110701` | `1#2800\|2#0` |

[trait page / other Kibo with it](../traits/Rock_Armor.md)

### Trait — Arena Trait (fixed)

id `51020212` · JP 特性 · internal (CN) 援护

*Trait*  
When using a Special Skill, increases DEF of allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> When using a Special Skill, increases DEF of allied Kibo on the field by 20% for 5s. While waiting to deploy, restores 25 own Energy per second.

**Cooldown: — (passive) · Duration (text): 5 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510202121` | `1#2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020212.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Enterprising I](../factors/Enterprising_I.md) (`533016`)
- Recommended: [Enterprising II](../factors/Enterprising_II.md) (`533017`)
- Recommended: [Enterprising III](../factors/Enterprising_III.md) (`533018`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
