# Radiva

JP ラディーバ · pet id `500168` · unit `220380` · element Lightning · tier (petrare) 5 · race Unique, Beast · role Support

> Radiva are calm and carry themselves with maturity. It may be natural pride that keeps them independent even after befriending intelligent beings, but at heart they're deeply loyal and dependable. Their command of lightning is all but perfect. Powerful attacks and lightning-quick movement let them deal tremendous damage, making them an intimidating presence on the battlefield.

[← index](../README.md)

## Special Skill

### Flash of Thunder — Special Skill

id `50016801` · JP 雷霆の閃撃 · internal (CN) 雷霆闪击 · element Lightning

*Special Skill*  
Attacks enemies, dealing Lightning DMG and increasing their DMG Taken. Also grants all allies 1 Lightning Mark.

> Transforms into lightning and charges forward 3 times, dealing {0} of ATK as Lightning DMG per 1 charge to enemies. Also unleashes lightning forward, dealing up to {1} of ATK as Lightning DMG. Inflicts "DMG Taken Up (L)" on enemies, increasing their DMG Taken by {2} for 16s. Grants all allies 1 Lightning Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 115.1%\|805.9%\|4% | 280 | 0 | 0 |
| 2 | 138.1%\|966.9%\|4% | 280 | 0 | 0 |
| 3 | 172.7%\|1208.7%\|4% | 280 | 0 | 0 |
| 4 | 207.2%\|1450.3%\|4% | 280 | 0 | 0 |
| 5 | 230.2%\|1611.5%\|4% | 280 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 16 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 16 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500168000` | `1#23020\|2#0\|7#10000` | `1#27630\|2#0\|7#10000` | `1#34530\|2#0\|7#10000` | `1#41440\|2#0\|7#10000` | `1#46040\|2#0\|7#10000` |
| `500168001` | `1#19190\|2#0\|7#10000` | `1#23020\|2#0\|7#10000` | `1#28780\|2#0\|7#10000` | `1#34530\|2#0\|7#10000` | `1#38370\|2#0\|7#10000` |
| `500168003` | `1#11510\|2#0\|7#10000` | `1#13810\|2#0\|7#10000` | `1#17270\|2#0\|7#10000` | `1#20720\|2#0\|7#10000` | `1#23020\|2#0\|7#10000` |

## Skills

### Summon Lightning — Skill

id `507041` · JP 召雷 · internal (CN) 落雷 · element Lightning

*Skill*  
Calls down lightning, dealing Lightning DMG to enemies in range.

> Calls down lightning at the target location, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.8% | 15 | 0 | 0 |
| 2 | 26.2% | 15 | 0 | 0 |
| 3 | 32.8% | 15 | 0 | 0 |
| 4 | 39.4% | 15 | 0 | 0 |
| 5 | 43.8% | 15 | 0 | 0 |

**Cooldown: Kibo 4 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 1.6 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50704101` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1640\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2190\|2#0\|3#0\|7#10000` |

### Thunderstorm — Skill

id `507043` · JP サンダーストーム · internal (CN) 雷电风暴 · element Lightning

*Skill*  
Calls down 2 consecutive lightning strikes nearby, dealing Lightning DMG to enemies in the area per 1 strike.

> Calls down a total of 10 lightning bolts in 2 waves around self. Each 1 bolt deals up to {0} of ATK as Lightning DMG to enemies in range.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 85.2% | 80 | 0 | 0 |
| 2 | 102.2% | 80 | 0 | 0 |
| 3 | 127.8% | 80 | 0 | 0 |
| 4 | 153.4% | 80 | 0 | 0 |
| 5 | 170.4% | 80 | 0 | 0 |

**Cooldown: Kibo 17 s / base 17 s / Kibo Arena 17 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 17 s · CD: 17 s · Kibo vs. CD: 17 s · mount CD: 17 s · CD default: 8000 · self CD: 6.8 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50704301` | `1#4260\|2#0\|3#0\|7#10000` | `1#5110\|2#0\|3#0\|7#10000` | `1#6390\|2#0\|3#0\|7#10000` | `1#7670\|2#0\|3#0\|7#10000` | `1#8520\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Radiva's Charge — Co-op Attack

id `50016803` · JP ラディーバの突撃 · internal (CN) 宠物合击技能 · element Lightning

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Calls down lightning on the enemy's location, dealing {0} of ATK as Lightning DMG and heavy damage to the enemy's Posture Gauge.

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
| `500168002` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Piercing Lightning — Mounted Skill

id `50016805` · JP 雷光貫通 · internal (CN) 宠物坐骑技能 · element Lightning

*Mounted Skill*  
Rushes forward, dealing up to {0} of ATK as Lightning DMG to enemies and inflicting "Lightning DMG Taken Up (L)", increasing the Lightning DMG they take by {1} for 16s.

> Rushes forward, dealing up to **651.6%** of ATK as Lightning DMG to enemies and inflicting "Lightning DMG Taken Up (L)", increasing the Lightning DMG they take by **9%** for 16s.

**Cooldown: Kibo 12 s / base 16 s / Kibo Arena 16 s / mounted 16 s · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 12 s · CD: 16 s · Kibo vs. CD: 16 s · mount CD: 16 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 501 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500168010` | `1#21720\|2#0\|7#10000` |

## Helper skills

### 霆羽冲击 — Blink (helper)

id `50016802` · internal (CN) 霆羽冲击

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Calls down lightning on the enemy's location, dealing **0** of ATK as Lightning DMG and heavy damage to the enemy's Posture Gauge.

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### Flash of Thunder — Blink (helper)

id `50016801` · JP 雷霆の閃撃 · internal (CN) 雷霆闪击 · element Lightning

*Special Skill*  
Attacks enemies, dealing Lightning DMG and increasing their DMG Taken. Also grants all allies 1 Lightning Mark.

> Transforms into lightning and charges forward 3 times, dealing {0} of ATK as Lightning DMG per 1 charge to enemies. Also unleashes lightning forward, dealing up to {1} of ATK as Lightning DMG. Inflicts "DMG Taken Up (L)" on enemies, increasing their DMG Taken by {2} for 16s. Grants all allies 1 Lightning Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 115.1%\|805.9%\|4% | 280 | 0 | 0 |
| 2 | 138.1%\|966.9%\|4% | 280 | 0 | 0 |
| 3 | 172.7%\|1208.7%\|4% | 280 | 0 | 0 |
| 4 | 207.2%\|1450.3%\|4% | 280 | 0 | 0 |
| 5 | 230.2%\|1611.5%\|4% | 280 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 16 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 16 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500168000` | `1#23020\|2#0\|7#10000` | `1#27630\|2#0\|7#10000` | `1#34530\|2#0\|7#10000` | `1#41440\|2#0\|7#10000` | `1#46040\|2#0\|7#10000` |
| `500168001` | `1#19190\|2#0\|7#10000` | `1#23020\|2#0\|7#10000` | `1#28780\|2#0\|7#10000` | `1#34530\|2#0\|7#10000` | `1#38370\|2#0\|7#10000` |
| `500168003` | `1#11510\|2#0\|7#10000` | `1#13810\|2#0\|7#10000` | `1#17270\|2#0\|7#10000` | `1#20720\|2#0\|7#10000` | `1#23020\|2#0\|7#10000` |

## Fixed-slot / world skills

### 2177982210770176 — World skill: Attack

id `507101` · JP 2177982210770176 · internal (CN) 雷-解密技能 · element Lightning

*Skill*  
Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006928078767360 — World skill: Mining

id `700105` · JP 3006928078767360 · internal (CN) 关卡-沟通-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007357575496960 — World skill: Swift Step

id `700205` · JP 3007357575496960 · internal (CN) 关卡-开心-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007787072226560 — slot 506

id `700305` · JP 3007787072226560 · internal (CN) 关卡-伤心-雷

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

### Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal (CN) 雷弹 · element Lightning

*Skill*  
Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal (CN) 爆裂雷弹 · element Lightning

*Skill*  
Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Flash of Thunder — Arena Special

id `50016804` · JP 雷霆の閃撃 · internal (CN) 雷霆闪击 · element Lightning

*Special Skill*  
Dashes forward and calls down lightning, dealing Lightning DMG.

> Charges forward 3 times, dealing Lightning DMG equal to 144% of ATK per 1 charge. Then channels lightning to attack enemies ahead, dealing up to 537% of ATK as Lightning DMG.

**Cooldown: base 18 s / mounted 12 s · SP 100/470**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 470 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500168011` | `1#14400\|2#0\|7#10000` |
| `500168012` | `1#14000\|2#0\|7#10000` |
| `500168013` | `1#53700\|2#0\|7#10000` |
| `500168014` | `1#7000\|2#0\|7#10000` |

## Traits

### Elemental Affinity — Trait (fixed)

id `5101103` · JP 元素親和 · internal (CN) 元素亲和

Reduces this Kibo's All Elemental DMG taken by 7% and increases this Kibo's All Elemental DMG dealt by 7%.

> Reduces this Kibo's All Elemental DMG taken by 7% and increases this Kibo's All Elemental DMG dealt by 7%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510110301` | `1#700\|2#0` |
| `510110302` | `1#700\|2#0` |
| `510110303` | `1#700\|2#0` |
| `510110304` | `1#700\|2#0` |
| `510110305` | `1#700\|2#0` |
| `510110306` | `1#700\|2#0` |
| `510110307` | `1#700\|2#0` |
| `510110308` | `1#700\|2#0` |
| `510110309` | `1#700\|2#0` |
| `510110310` | `1#700\|2#0` |
| `510110311` | `1#700\|2#0` |
| `510110312` | `1#700\|2#0` |
| `510110313` | `1#700\|2#0` |
| `510110314` | `1#700\|2#0` |
| `510110315` | `1#700\|2#0` |
| `510110316` | `1#700\|2#0` |
| `510110317` | `1#700\|2#0` |
| `510110318` | `1#700\|2#0` |
| `510110319` | `1#700\|2#0` |
| `510110320` | `1#700\|2#0` |

[trait page / other Kibo with it](../traits/Elemental_Affinity.md)

### Trait — Arena Trait (fixed)

id `5102168` · JP 特性 · internal (CN) 霆羽

*Trait*  
On first deployment, increases this Kibo's CRIT Rate and CRIT DMG.

> On first deployment, increases own CRIT Rate by 10% and CRIT DMG by 20% for 15s.

**Cooldown: — (passive) · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510216802` | `1#1000\|2#0\|7#10000` |
| `510216803` | `1#2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_5102168.md)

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
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
