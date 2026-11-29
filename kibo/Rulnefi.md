# Rulnefi

JP ルルネフィ · pet id `500166` · unit `220254` · element Lightning · tier (petrare) 2 · race Fantasy, Spirit · role Support

> Rulnefi has a high-spirited personality and a strong sense of justice. The harp grows into a bag-like shape, filled with Star Vessel energy from lightning attributes. When he sees the weak being bullied, he summons thunder to uphold justice, no matter who the opponent is, and imposes punishment.

[← index](../README.md)

## Special Skill

### Rulnefi's Movement — Special Skill

id `50016602` · JP ルルネフィの楽章 · internal (CN) 雷音乐章 · element Lightning

*Special Skill*  
Plays a melody of lightning, increasing Lightning DMG dealt by other allies. Also grants all allies 1 Lightning Mark.

> Plays a melody of thunder, increasing Lightning DMG dealt by other allies by {0} for 16s. The increase rises by {1} per 100 of this Kibo's base EX Power, up to {2}. Also grants all allies 1 Lightning Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1.5%\|0.4%\|7.5% | 280 | 0 | 0 |
| 2 | 1.5%\|0.5%\|9% | 280 | 0 | 0 |
| 3 | 1.5%\|0.7%\|11.3% | 280 | 0 | 0 |
| 4 | 1.5%\|0.8%\|13.5% | 280 | 0 | 0 |
| 5 | 1.5%\|0.9%\|15% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500166002` | `1#660\|2#0\|7#10000` | `1#770\|2#0\|7#10000` | `1#880\|2#0\|7#10000` | `1#990\|2#0\|7#10000` | `1#1100\|2#0\|7#10000` |
| `500166003` | `1#330\|2#0\|7#10000` | `1#380\|2#0\|7#10000` | `1#440\|2#0\|7#10000` | `1#490\|2#0\|7#10000` | `1#550\|2#0\|7#10000` |
| `500166010` | `1#4000\|2#750\|7#10000\|8#150` | `1#5000\|2#900\|7#10000\|8#150` | `1#6533\|2#1130\|7#10000\|8#150` | `1#8000\|2#1350\|7#10000\|8#150` | `1#9000\|2#1500\|7#10000\|8#150` |

## Skills

### Lightning Orb Volley — Skill

id `507081` · JP 雷球連発 · internal (CN) 雷球连射 · element Lightning

*Skill*  
Fires a series of small Thunder Balls, dealing Lightning DMG to enemies.

> Fires 4 small Thunder Balls in succession. Each 1 deals {0} of ATK as Lightning DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 5.5% | 15 | 0 | 0 |
| 2 | 6.6% | 15 | 0 | 0 |
| 3 | 8.2% | 15 | 0 | 0 |
| 4 | 9.8% | 15 | 0 | 0 |
| 5 | 10.9% | 15 | 0 | 0 |

**Cooldown: Kibo 1 s / base 1 s / Kibo Arena 1 s / mounted 1 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 1 s · Kibo vs. CD: 1 s · mount CD: 1 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50708101` | `1#550\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#820\|2#0\|3#0\|7#10000` | `1#980\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` |

### Laser Beam — Skill

id `507013` · JP レーザー光線 · element Lightning

*Skill*  
Fires a laser at the target, dealing Lightning DMG.

> Fires a laser at the target, dealing up to {0} of ATK as Lightning DMG to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 87.3%\|0%\|0% | 55 | 0 | 0 |
| 2 | 105.3%\|0%\|0% | 55 | 0 | 0 |
| 3 | 131.4%\|0%\|0% | 55 | 0 | 0 |
| 4 | 157.5%\|0%\|0% | 55 | 0 | 0 |
| 5 | 174.6%\|0%\|0% | 55 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701301` | `1#970\|2#0\|3#0\|7#10000` | `1#1170\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` | `1#1940\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Rulnefi's Charge — Co-op Attack

id `50016604` · JP ルルネフィの突撃 · internal (CN) 电音突击 · element Lightning

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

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
| `500166004` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 电音花-宠物大招瞬移 — Blink (helper)

id `50016601` · internal (CN) 电音花-宠物大招瞬移 · element Lightning

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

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

### Rulnefi's Movement — Arena Special

id `50016605` · JP ルルネフィの楽章 · internal (CN) 雷音乐章 · element Lightning

*Special Skill*  
Plays a thunderous note, increasing DMG dealt by allied Lightning Kibo on the field.

> Plays a thunderous note, increasing Lightning DMG dealt by on-field allied Kibo by 20% for 15s.

**Cooldown: base 24 s / mounted 12 s · SP 100/560 · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500166008` | `1#2000\|2#0\|7#10000` |

## Traits

### Lief — Trait (fixed)

id `5101318` · JP リィフ · internal (CN) 花灵

Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

> Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131801` | `1#-1000\|2#0` |
| `510131802` | `1#1300\|2#0` |

[trait page / other Kibo with it](../traits/Lief.md)

### Trait — Arena Trait (fixed)

id `51020166` · JP 特性 · internal (CN) 电蕊

*Trait*  
While off-field, continuously restores this Kibo's Energy.

> While off-field, restores 25 own Energy per second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_51020166.md)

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
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
