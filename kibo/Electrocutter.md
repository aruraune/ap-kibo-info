# Electrocutter

JP エレキカッター · pet id `500070` · unit `220429` · element Lightning, Light · tier (petrare) 6 · race Unique, Molt · role Attack

> Electrocutter is encased in rigid, cold exoskeletal armor. Its forelegs have evolved into plasma-wielding chainsaws, an intimidating sight at a glance. Someone once asked, "When Electrocutter catches a Bio Cicada, does it notice the Mecha Siskin stalking it from behind?" In fact, organic food holds little interest for Electrocutter. Aside from self-defense, its formidable electrified forelegs are mainly for cutting energy-rich minerals out of rock.

[← index](../README.md)

## Special Skill

### Thunderstorm Whirlwind — Special Skill

id `50007001` · JP 雷嵐の旋風 · internal (CN) 雷暴旋风 · element Lightning

*Special Skill*  
Deals Lightning DMG to enemies and increases its Lightning partner's EX CRIT Rate. Also grants all allies 1 Lightning Mark.

> Slashes repeatedly ahead, dealing up to {0} of ATK as Lightning DMG to enemies. Increases the Lightning partner's base EX CRIT Rate by {1}, plus {2} for every 100 EX Power this Kibo has, up to {3}, for 16s. Grants all allies 1 Lightning Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1830.1%\|1.5%\|0.5%\|9% | 350 | 0 | 0 |
| 2 | 2196.1%\|1.5%\|0.6%\|10.8% | 350 | 0 | 0 |
| 3 | 2745.1%\|1.5%\|0.8%\|13.5% | 350 | 0 | 0 |
| 4 | 3294.5%\|1.5%\|1%\|16.2% | 350 | 0 | 0 |
| 5 | 3660.5%\|1.5%\|1.1%\|18% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500070001` | `1#12200\|2#0\|7#10000` | `1#14640\|2#0\|7#10000` | `1#18300\|2#0\|7#10000` | `1#21960\|2#0\|7#10000` | `1#24400\|2#0\|7#10000` |
| `500070002` | `1#18300\|2#0\|7#10000` | `1#21960\|2#0\|7#10000` | `1#27450\|2#0\|7#10000` | `1#32950\|2#0\|7#10000` | `1#36610\|2#0\|7#10000` |
| `500070003` | `1#36610\|2#0\|7#10000` | `1#43930\|2#0\|7#10000` | `1#54910\|2#0\|7#10000` | `1#65890\|2#0\|7#10000` | `1#73210\|2#0\|7#10000` |
| `500070007` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` | `1#600\|2#0\|7#10000` |
| `500070013` | `1#5000\|2#900\|7#10000\|8#150` | `1#6200\|2#1080\|7#10000\|8#150` | `1#8000\|2#1350\|7#10000\|8#150` | `1#9800\|2#1620\|7#10000\|8#150` | `1#11000\|2#1800\|7#10000\|8#150` |

## Skills

### Lightning Spear — Skill

id `507051` · JP 雷槍 · internal (CN) 雷矛 · element Lightning

*Skill*  
Throws 1 lightning spear at the enemy, dealing Lightning DMG on hit and sticking in the ground. The spear explodes, dealing Lightning DMG to enemies in the area and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's actions.

> Throws 1 lightning spear at the enemy, dealing up to {0} of ATK as Lightning DMG on hit. The spear embeds in the ground, then explodes after a delay, dealing {1} of ATK as Lightning DMG to enemies in the area and inflicting 3 stacks of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 13.2%\|8.7% | 15 | 0 | 0 |
| 2 | 15.8%\|10.5% | 15 | 0 | 0 |
| 3 | 19.6%\|13.2% | 15 | 0 | 0 |
| 4 | 23.6%\|15.6% | 15 | 0 | 0 |
| 5 | 26.2%\|17.4% | 15 | 0 | 0 |

**Cooldown: Kibo 4 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s · Duration (text): 3 s, 9 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 1.6 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50705101` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#980\|2#0\|3#0\|7#10000` | `1#1180\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` |
| `50705102` | `1#290\|2#0\|3#0\|7#10000` | `1#350\|2#0\|3#0\|7#10000` | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#580\|2#0\|3#0\|7#10000` |

### Multiplying Lightning Shot — Skill

id `507014` · JP 増殖雷弾 · internal (CN) 增殖雷弹 · element Lightning

*Skill*  
Fires 1 large Thunder Ball that continuously releases small Thunder Balls in flight. Both sizes deal Lightning DMG on hit, then explode after a short time, dealing Lightning DMG to enemies in range.

> Fires 1 large Lightning Orb that releases 8 small Lightning Orbs around it in flight. The large orb deals {0} of ATK as Lightning DMG to enemies every 0.2s, and the small orbs deal {1} of ATK as Lightning DMG every 0.5s. After a delay, both sizes explode at once. The large orb deals {2} of ATK as Lightning DMG per 1 explosion to enemies in the area, and the small orbs deal {3} of ATK as Lightning DMG per 1 explosion.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 7%\|7%\|9.2%\|9.2% | 135 | 0 | 0 |
| 2 | 8.4%\|8.4%\|11%\|11% | 135 | 0 | 0 |
| 3 | 10.5%\|10.5%\|13.8%\|13.8% | 135 | 0 | 0 |
| 4 | 12.6%\|12.6%\|16.5%\|16.5% | 135 | 0 | 0 |
| 5 | 14%\|14%\|18.4%\|18.4% | 135 | 0 | 0 |

**Cooldown: Kibo 26 s / base 26 s / Kibo Arena 26 s / mounted 26 s · GCD 2 s · Duration (text): 0.2 s, 0.5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 26 s · CD: 26 s · Kibo vs. CD: 26 s · mount CD: 26 s · CD default: 13000 · self CD: 10.4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701404` | `1#700\|2#0\|3#0\|7#10000` | `1#840\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1400\|2#0\|3#0\|7#10000` |
| `50701405` | `1#920\|2#0\|3#0\|7#10000` | `1#1100\|2#0\|3#0\|7#10000` | `1#1380\|2#0\|3#0\|7#10000` | `1#1650\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Electrocutter's Impact — Co-op Attack

id `50007003` · JP エレキカッターの衝撃 · internal (CN) 电锯冲击 · element Lightning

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
| `500070000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50007002` · internal (CN) 宠物大招瞬移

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

### Thunderstorm Whirlwind — Arena Special

id `50007004` · JP 雷嵐の旋風 · internal (CN) 雷暴旋风 · element Lightning

*Special Skill*  
Increases this Kibo's CRIT Rate, then slashes ahead repeatedly, dealing Lightning DMG to enemies.

> Increases own CRIT Rate by 20% for 4s. Then slashes repeatedly ahead, ignoring 25% of enemy DEF and dealing up to 582% of ATK as Lightning DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/510 · Duration (text): 4 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500070004` | `1#13500\|2#0\|7#10000` |
| `500070005` | `1#14600\|2#0\|7#10000` |
| `500070006` | `1#16600\|2#0\|7#10000` |
| `500070011` | `1#2000\|2#0\|7#10000` |

## Traits

### Conductive Body — Trait (fixed)

id `5101303` · JP 導電体 · internal (CN) 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510130301` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Conductive_Body.md)

### Quick Charge — 102 (fixed)

id `5101620` · JP クイックチャージ · internal (CN) 快速充电

When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

> When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

**Cooldown: — (passive) · Duration (text): 20 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510162001` | `1#240\|2#0` |

[trait page / other Kibo with it](../traits/Quick_Charge.md)

### Trait — Arena Trait (fixed)

id `51020070` · JP 特性 · internal (CN) 电能护盾

*Trait*  
This Kibo gains a shield when it lands a critical hit.

> Scoring a critical hit grants self a shield equal to 8% of Max HP for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200702` | `1#800\|2#10000\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020070.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Herald of Thunder](../factors/Herald_of_Thunder.md) (`536016`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
