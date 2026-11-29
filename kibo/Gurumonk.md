# Gurumonk

JP グルマンク · pet id `500131` · unit `220312` · element Lightning · tier (petrare) 4 · race Unique, Beast · role Attack

> Gurumonk cuts an imposing figure with its slender body and nimble limbs. Its long, arcing tail is marked with black and white rings. Often tasked with protecting its troop, it uses its size and its cry to intimidate hostile intruders and drive them off.

[← index](../README.md)

## Special Skill

### Great Ape's Scratch — Special Skill

id `50013101` · JP 大猿のひっかき · internal (CN) 环影连击 · element Lightning

*Special Skill*  
Repeatedly attacks enemies, dealing Lightning DMG and increasing this Kibo's CRIT DMG for 16s. Also grants all allies 1 Lightning Mark.

> Repeatedly attacks enemies, dealing up to {0} of ATK as Lightning DMG. Gains "CRIT DMG Up (S)", increasing CRIT DMG by {1} for 16s. Grants all allies 1 Lightning Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1629.1%\|4.5%\|2.3% | 280 | 0 | 0 |
| 2 | 1954.7%\|4.5%\|2.3% | 280 | 0 | 0 |
| 3 | 2443.1%\|4.5%\|2.3% | 280 | 0 | 0 |
| 4 | 2931.5%\|4.5%\|2.3% | 280 | 0 | 0 |
| 5 | 3257.1%\|4.5%\|2.3% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500131002` | `1#14810\|2#0\|7#10000` | `1#17770\|2#0\|7#10000` | `1#22210\|2#0\|7#10000` | `1#26650\|2#0\|7#10000` | `1#29610\|2#0\|7#10000` |
| `500131005` | `1#14810\|2#0\|7#10000` | `1#17770\|2#0\|7#10000` | `1#22210\|2#0\|7#10000` | `1#26650\|2#0\|7#10000` | `1#29610\|2#0\|7#10000` |
| `500131008` | `1#14810\|2#0\|7#10000` | `1#17770\|2#0\|7#10000` | `1#22210\|2#0\|7#10000` | `1#26650\|2#0\|7#10000` | `1#29610\|2#0\|7#10000` |
| `500131010` | `1#14810\|2#0\|7#10000` | `1#17770\|2#0\|7#10000` | `1#22210\|2#0\|7#10000` | `1#26650\|2#0\|7#10000` | `1#29610\|2#0\|7#10000` |

## Skills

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

### Electric Shock — Skill

id `507021` · JP 電撃 · internal (CN) 电击 · element Lightning

*Skill*  
Releases Chain Lightning, dealing Lightning DMG to 1 enemy and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's action.

> Strikes 1 enemy with Chain Lightning, dealing up to {0} of ATK as Lightning DMG and inflicting 2 stacks of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 22% | 15 | 0 | 0 |
| 2 | 26% | 15 | 0 | 0 |
| 3 | 33% | 15 | 0 | 0 |
| 4 | 39.5% | 15 | 0 | 0 |
| 5 | 43.5% | 15 | 0 | 0 |

**Cooldown: Kibo 4 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s · Duration (text): 3 s, 9 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 1.6 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50702104` | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` |

## Co-op Attack

### The Thunder Claw of the Gurumonk — Co-op Attack

id `50013103` · JP グルマンクの雷爪 · internal (CN) 环影雷爪 · element Lightning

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

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500131004` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Lightning Claw Assault — Mounted Skill

id `50013105` · JP 雷爪襲撃 · internal (CN) 雷爪扑袭 · element Lightning

*Mounted Skill*  
Pounces forward and claws enemies, dealing up to {0} of ATK as Lightning DMG. Deals 2400 DMG to trees.

> Pounces forward and claws enemies, dealing up to **732.9%** of ATK as Lightning DMG. Deals 2400 DMG to trees.

**Cooldown: Kibo 8 s / base 4 s / Kibo Arena 8 s / mounted 4 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 4 s · Kibo vs. CD: 8 s · mount CD: 4 s · GCD: 6 s · target type: 1 · lock range: 20.0 · pet logic tag: 503 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500131016` | `1#24430\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50013102` · internal (CN) 宠物大招瞬移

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

### Great Ape's Scratch — Arena Special

id `50013106` · JP 大猿のひっかき · internal (CN) 环影连击 · element Lightning

*Special Skill*  
Attacks enemies repeatedly, dealing Lightning DMG.

> Claws enemies repeatedly, dealing up to 543% of ATK as Lightning DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/510**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500131011` | `1#12700\|2#0\|7#10000` |
| `500131012` | `1#12900\|2#0\|7#10000` |
| `500131013` | `1#14000\|2#0\|7#10000` |
| `500131014` | `1#14700\|2#0\|7#10000` |

## Traits

### Steel Tail — Trait (fixed)

id `5101206` · JP 鋼の尾 · internal (CN) 钢尾

Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

> Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

**Cooldown: — (passive) · Duration (text): 1 s, 30 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Steel_Tail.md)

### Trait — Arena Trait (fixed)

id `5102131` · JP 特性 · internal (CN) 钢爪

*Trait*  
Each time it deals DMG to an enemy, increases the Lightning DMG that enemy takes. Stacks.

> Each time it deals DMG, increases enemy Lightning DMG Taken by 2% (lasts 10s, max 10 stacks).

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510213102` | `1#-200\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_5102131.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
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
