# Larappo

JP ララッポ · pet id `500820` · unit `220461` · element Lightning · tier (petrare) 3 · race Fantasy, Spirit · role Support

> Larappo is Larati's mature form. Soft down charged with Lightning covers its whole body, giving a faint tingle when touched. It looks like a tiny thundercloud drifting through the air. Larappo can change its size by absorbing moisture and lightning from the air. Moisture makes it swell into a ball, slowing its flight but making it steadier. When it discharges electricity, it shrinks slightly and speeds up, darting across the night sky like a flash of lightning.

[← index](../README.md)

## Special Skill

### Larappo's Seed — Special Skill

id `50082001` · JP ララッポの種 · internal (CN) 雷云种子 · element Lightning

*Special Skill*  
Deals continuous Lightning DMG to enemies and increases their Lightning DMG Taken.

> Fires Larappo's seeds, which stick to enemies and deal {0} of ATK as Lightning DMG 1 time every 4s (max 5 triggers). Increases enemy Lightning DMG Taken by {1} for 16s. The increase rises by {2} per 100 of this Kibo's base ATK, up to {3}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 387.6%\|1.5%\|0.2%\|7.5% | 350 | 0 | 0 |
| 2 | 465.1%\|1.5%\|0.3%\|9% | 350 | 0 | 0 |
| 3 | 581.4%\|1.5%\|0.4%\|11.3% | 350 | 0 | 0 |
| 4 | 697.7%\|1.5%\|0.5%\|13.5% | 350 | 0 | 0 |
| 5 | 775.2%\|1.5%\|0.5%\|15% | 350 | 0 | 0 |

**Cooldown: Kibo 6 s / base 30 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 4 s, 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 30 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500820001` | `1#38760\|2#0` | `1#46510\|2#0` | `1#58140\|2#0` | `1#69770\|2#0` | `1#77520\|2#0` |
| `500820008` | `1#-2308\|2#-750\|7#10000\|8#-150` | `1#-2885\|2#-900\|7#10000\|8#-150` | `1#-3769\|2#-1130\|7#10000\|8#-150` | `1#-4615\|2#-1350\|7#10000\|8#-150` | `1#-5192\|2#-1500\|7#10000\|8#-150` |

## Skills

### 3x Lightning Bolt — Skill

id `507042` · JP 3連落雷 · internal (CN) 滚滚落雷 · element Lightning

*Skill*  
Calls down 3 lightning bolts in succession ahead, dealing Lightning DMG to enemies in range per 1 bolt.

> Calls down 3 lightning bolts in succession ahead, dealing up to {0} of ATK as Lightning DMG to enemies in range per 1 bolt.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4% | 45 | 0 | 0 |
| 2 | 63% | 45 | 0 | 0 |
| 3 | 78.6% | 45 | 0 | 0 |
| 4 | 94.4% | 45 | 0 | 0 |
| 5 | 104.8% | 45 | 0 | 0 |

**Cooldown: Kibo 10 s / base 10 s / Kibo Arena 10 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 10 s · CD: 10 s · Kibo vs. CD: 10 s · mount CD: 10 s · self CD: 4 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50704201` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

### Electric Lightning Spear — Skill

id `507052` · JP 射電の雷槍 · internal (CN) 射电雷矛 · element Lightning

*Skill*  
Throws 1 lightning spear at enemies. It deals Lightning DMG on hit and sticks in the ground. It then continuously releases Chain Lightning, dealing Lightning DMG to enemies in range and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's action.

> Throws 1 lightning spear at enemies. It deals up to {0} of ATK as Lightning DMG on hit and sticks in the ground. For 6s, releases Chain Lightning every 1s. Each 1 pulse deals {1} of ATK as Lightning DMG to enemies in range and inflicts 1 stack of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's action every 3s for 9s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 10.4%\|6.9% | 60 | 0 | 0 |
| 2 | 12.6%\|8.4% | 60 | 0 | 0 |
| 3 | 15.8%\|10.5% | 60 | 0 | 0 |
| 4 | 18.8%\|12.6% | 60 | 0 | 0 |
| 5 | 21%\|14.1% | 60 | 0 | 0 |

**Cooldown: Kibo 14 s / base 14 s / Kibo Arena 14 s / mounted 14 s · GCD 2 s · Duration (text): 1 s, 3 s, 6 s, 9 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 14 s · CD: 14 s · Kibo vs. CD: 14 s · mount CD: 14 s · self CD: 5.6 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50705201` | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` |
| `50705204` | `1#230\|2#0\|3#0\|7#10000` | `1#280\|2#0\|3#0\|7#10000` | `1#350\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` | `1#470\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Larappo's Strike — Co-op Attack

id `50082004` · JP ララッポの打撃 · internal (CN) 雷云打击 · element Lightning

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
| `500820002` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Mounted Skill

### Roaring Thunderbolt — Mounted Skill

id `50082007` · JP 落雷轟撃 · internal (CN) 落雷轰击 · element Lightning

*Mounted Skill*  
Calls down lightning, dealing {0} of ATK as Lightning DMG to enemies.

> Calls down lightning, dealing **203.6%** of ATK as Lightning DMG to enemies.

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · pet logic tag: 501 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500820005` | `1#20360\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50082003` · internal (CN) 宠物大招瞬移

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

### Larappo's Seed — Arena Special

id `50082005` · JP ララッポの種 · internal (CN) 强电种子 · element Lightning

*Special Skill*  
Deals continuous Lightning DMG to enemies and inflicts "Shock". "Shock": Taking a Lightning critical hit triggers 1 lightning bolt that deals Lightning DMG to the target.

> Fires thundercloud seeds that stick to enemies. Deals Lightning DMG equal to 94% of ATK 1 time every 4s, up to 5 times. Also inflicts "Shock" for 6s. "Shock": Taking a Lightning critical hit calls down 1 lightning bolt, dealing Lightning DMG equal to 3% of the target's Max HP.

**Cooldown: base 30 s / mounted 12 s · SP 100/560 · Duration (text): 4 s, 6 s**

**Logic** — logic type (6 = passive): 0 · CD: 30 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500820004` | `1#9400\|2#0\|7#10000` |

## Traits

### Charge-Storing Core — Trait (fixed)

id `5101516` · JP 蓄電する芯 · internal (CN) 蓄变电芯

After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

> After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

**Cooldown: — (passive) · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510151602` | `1#2200\|2#0` |

[trait page / other Kibo with it](../traits/Charge-Storing_Core.md)

### Trait — Arena Trait (fixed)

id `5102820` · JP 特性 · internal (CN) 静电

*Trait*  
While on-field, increases Lightning DMG Taken by all enemies on the field.

> While on-field, increases the Lightning DMG taken by all enemies on the field by 20%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510282002` | `1#-2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_5102820.md)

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
