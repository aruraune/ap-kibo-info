# Leoburn

JP レオバーンド · pet id `500216` · unit `220296` · element Fire Attribute · tier (petrare) 5 · race Unique, Beast · role Attack

> Leoburn are agile and exceptionally fast runners. They hide their presence and ambush prey, sometimes bringing it down with a single strike of their sharp claws and fangs. Fiercely independent, they are wary of every Kibo that comes near and treat their roaming grounds as their territory.

[← index](../README.md)

## Special Skill

### Explosive Claws — Special Skill

id `50021601` · JP 爆破の爪 · internal (CN) 爆破爪 · element Fire Attribute

*Special Skill*  
Attacks enemies for Fire DMG.

> Swings its claws fiercely ahead, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1629% | 350 | 0 | 0 |
| 2 | 1954.5% | 350 | 0 | 0 |
| 3 | 2443.4% | 350 | 0 | 0 |
| 4 | 2931.8% | 350 | 0 | 0 |
| 5 | 3257.3% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500216002` | `1#21720\|2#0\|7#10000` | `1#26060\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` | `1#39090\|2#0\|7#10000` | `1#43430\|2#0\|7#10000` |
| `500216011` | `1#32580\|2#0\|7#10000` | `1#39090\|2#0\|7#10000` | `1#48860\|2#0\|7#10000` | `1#58640\|2#0\|7#10000` | `1#65150\|2#0\|7#10000` |

## Skills

### Explosive Fireball — Skill

id `501006` · JP 爆裂火球 · internal (CN) 爆裂火球 · element Fire Attribute

*Skill*  
Fires 1 large Fireball from above at the target location. It splits into embers that scatter around the area. They explode after a delay or when an enemy approaches, dealing Fire DMG.

> Fires 1 large Fireball from above at the target location, dealing up to {0} of ATK as Fire DMG. It splits into embers that scatter around the area, dealing {1} of ATK as Fire DMG per 1 ember. The embers explode after a delay or when enemies approach, dealing {2} of ATK as Fire DMG per 1 explosion.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 34%\|21.3%\|14.9% | 80 | 0 | 0 |
| 2 | 41%\|25.6%\|17.9% | 80 | 0 | 0 |
| 3 | 51.2%\|32%\|22.4% | 80 | 0 | 0 |
| 4 | 61.4%\|38.3%\|26.8% | 80 | 0 | 0 |
| 5 | 68.2%\|42.6%\|29.8% | 80 | 0 | 0 |

**Cooldown: Kibo 6 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 13 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50100601` | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50100602` | `1#1490\|2#0\|3#0\|7#10000` | `1#1790\|2#0\|3#0\|7#10000` | `1#2240\|2#0\|3#0\|7#10000` | `1#2680\|2#0\|3#0\|7#10000` | `1#2980\|2#0\|3#0\|7#10000` |
| `50100603` | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50100604` | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3200\|2#0\|3#0\|7#10000` | `1#3830\|2#0\|3#0\|7#10000` | `1#4260\|2#0\|3#0\|7#10000` |
| `50701397` | `1#31470\|2#0\|3#0\|7#10000` | `1#37760\|2#0\|3#0\|7#10000` | `1#47200\|2#0\|3#0\|7#10000` | `1#56640\|2#0\|3#0\|7#10000` | `1#62930\|2#0\|3#0\|7#10000` |

### Blazing Explosion — Skill

id `501012` · JP 烈火爆発 · internal (CN) 烈焰爆发 · element Fire Attribute

*Skill*  
Releases 2 rapidly expanding flame shockwaves around itself, dealing Fire DMG.

> Releases 2 rapidly expanding shockwaves of fire around self, dealing up to {0} of ATK as Fire DMG to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4% | 45 | 0 | 0 |
| 2 | 63% | 45 | 0 | 0 |
| 3 | 78.6% | 45 | 0 | 0 |
| 4 | 94.4% | 45 | 0 | 0 |
| 5 | 105% | 45 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 8 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50101203` | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `50101204` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Leoburn's Fierce Strike — Co-op Attack

id `50021604` · JP レオバーンドの猛撃 · internal (CN) 烈豹猛击 · element Fire Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Pounces on enemies and bites, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500216009` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Explosive Charge — Mounted Skill

id `50021606` · JP 爆発突進 · internal (CN) 爆发奔袭 · element Fire Attribute

*Mounted Skill*  
Rushes forward, increasing this Kibo's Movement Speed by 15% for 5s.

> Rushes forward, increasing this Kibo's Movement Speed by 15% for 5s.

**Cooldown: Kibo 12 s / base 12 s / Kibo Arena 12 s / mounted 12 s · GCD 6 s · Duration (text): 5 s**

**Logic** — logic type (6 = passive): 9 · Kibo CD (default): 12 s · CD: 12 s · Kibo vs. CD: 12 s · mount CD: 12 s · GCD: 6 s · target type: 1 · lock range: 20.0 · pet logic tag: 505 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500216014` | `1#1500\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50021603` · internal (CN) 宠物大招瞬移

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

### Explosive Claws — Arena Special

id `50021605` · JP 爆破の爪 · internal (CN) 爆破爪 · element Fire Attribute

*Special Skill*  
Attacks enemies for Fire DMG.

> Strikes forward with sharp claws, dealing up to 676% of ATK as Fire DMG to enemies.

**Cooldown: base 24 s / mounted 12 s · SP 100/470**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 470 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500216012` | `1#8131\|2#0\|7#10000` |
| `500216013` | `1#67600\|2#0\|7#10000` |

## Traits

### Flammable Body — Trait (fixed)

id `5101226` · JP 引火体質 · internal (CN) 引火体质

Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

> Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

**Cooldown: — (passive) · Duration (text): 1 s, 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510122601` | `1#0\|2#0` |

[trait page / other Kibo with it](../traits/Flammable_Body.md)

### Trait — Arena Trait (fixed)

id `51020216` · JP 特性 · internal (CN) 烈焰爪

*Trait*  
Increases this Kibo's ATK and reduces this Kibo's DEF. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> Increases own ATK by 20% and reduces own DEF by 10%. While off-field, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510202161` | `1#2000\|2#0\|7#10000` |
| `510202162` | `1#-1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020216.md)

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
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
