# Pamora

JP パモーラ · pet id `500296` · unit `220306` · element Lightning, Wind · tier (petrare) 4 · race Unique, Feather · role One Hit · special

> Among the Skyhawk that love to soar and long for freedom, the one named "Pamora" is special. Wingfolk legend says it is the keen eye of the Hawk God, watching everything from heights beyond ordinary reach. That's why the Wingfolk of Windbreak Weir named this Skyhawk "Pamora," meaning "Spirit of Thunder."

[← index](../README.md)

## Special Skill

### Thunder Dash — Special Skill

id `50029601` · JP 雷霆の疾走 · internal (CN) 雷霆穿梭 · element Lightning

*Special Skill*  
Increases this Kibo's Break Efficiency and charges forward, dealing Lightning DMG to enemies.

> Charges up and gains "Break Efficiency Up (S)", increasing own Break Efficiency by {0} for 16s. Then rushes forward, dealing {1} of own ATK as Lightning DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 12.5%\|1933.2% | 350 | 0 | 0 |
| 2 | 12.5%\|2319.8% | 350 | 0 | 0 |
| 3 | 12.5%\|2899.8% | 350 | 0 | 0 |
| 4 | 12.5%\|3479.7% | 350 | 0 | 0 |
| 5 | 12.5%\|3866.3% | 350 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500296000` | `1#193320\|2#0\|7#10000` | `1#231980\|2#0\|7#10000` | `1#289980\|2#0\|7#10000` | `1#347970\|2#0\|7#10000` | `1#386630\|2#0\|7#10000` |
| `500296103` | `1#3500\|2#0\|7#10000` |  |  |  |  |

## Skills

### Raging Thunder Strike — Skill

id `507002` · JP 怒雷の閃撃 · internal (CN) 惊雷闪击 · element Lightning

*Skill*  
Charges forward, dealing Lightning DMG to enemies in the area.

> Charges forward, dealing {0} of ATK as Lightning DMG to enemies in the area.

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
| `50701380` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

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

### Thunderclaw Strike — Co-op Attack

id `50029604` · JP 雷霆の鋏撃 · internal (CN) 霆剪刺 · element Lightning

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
| `500296003` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Lightning Orb — Mounted Skill

id `50029605` · JP 電光の雷球 · internal (CN) 电光雷球 · element Lightning

*Mounted Skill*  
Fires a Lightning Orb toward the target, dealing up to {0} of ATK as Lightning DMG to enemies.

> Fires a Lightning Orb toward the target, dealing up to **163%** of ATK as Lightning DMG to enemies.

**Cooldown: Kibo 6 s / base 8 s / Kibo Arena 3 s / mounted 8 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 8 s · Kibo vs. CD: 3 s · mount CD: 8 s · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 501 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500296051` | `1#3260\|2#0\|7#10000` |

### Air Combat - Normal Attack — slot 752

id `50029612` · JP 空中戦-通常攻撃 · internal (CN) 空战-普攻 · element Dark

*Aerial Combat*  
Normal Attack

**Cooldown: Kibo 2.5 s / base 0.8 s / Kibo Arena 5 s / mounted 0.8 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 0.8 s · Kibo vs. CD: 5 s · mount CD: 0.8 s · GCD: 6 s · target type: 1 · lock range: 100.0 · skill tag: 15 · cast priority: 4

### Air Combat - Charged Shot — slot 753

id `50029613` · JP 空中戦-チャージ射撃 · internal (CN) 空战-蓄能射击 · element Dark

*Aerial Combat*  
Charged Shot

**Cooldown: Kibo 2.5 s / base 1 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 1 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 100.0 · skill tag: 15 · cast priority: 4

### Air Combat - Melee Ambush — slot 754

id `50029614` · JP 空中戦-近接奇襲 · internal (CN) 空战-近战突袭 · element Dark

*Aerial Combat*  
Melee Assault

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 100.0 · skill tag: 15 · cast priority: 4

### Accelerate — slot 755

id `50029615` · JP 加速 · internal (CN) 加速 · element Dark

*Aerial Combat*  
Accelerate

**Cooldown: Kibo 2.5 s / base 0.8 s / Kibo Arena 5 s / mounted 0.8 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 0.8 s · Kibo vs. CD: 5 s · mount CD: 0.8 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

### Roll Left — slot 756

id `50029616` · JP 左ロール · internal (CN) 左滚转 · element Dark

*Aerial Combat*  
Roll Left

**Cooldown: Kibo 2.5 s / base 1 s / Kibo Arena 5 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 1 s · Kibo vs. CD: 5 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

### Roll Right — slot 757

id `50029617` · JP 右ロール · internal (CN) 右滚转 · element Dark

*Aerial Combat*  
Roll Right

**Cooldown: Kibo 2.5 s / base 1 s / Kibo Arena 5 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 1 s · Kibo vs. CD: 5 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

### Roll Up — slot 758

id `50029618` · JP 上方ロール · internal (CN) 上滚转 · element Dark

*Aerial Combat*  
Roll Up

**Cooldown: Kibo 2.5 s / base 1 s / Kibo Arena 5 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 1 s · Kibo vs. CD: 5 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

### Roll Down — slot 759

id `50029619` · JP 下方ロール · internal (CN) 下滚转 · element Dark

*Aerial Combat*  
Roll Down

**Cooldown: Kibo 2.5 s / base 1 s / Kibo Arena 5 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 1 s · Kibo vs. CD: 5 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50029603` · internal (CN) 宠物大招瞬移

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

### 2165097308882176 — slot 507

id `504101` · JP 2165097308882176 · internal (CN) 风-解密技能 · element Wind

*Skill*  
Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3006919488832768 — slot 508

id `700103` · JP 3006919488832768 · internal (CN) 关卡-沟通-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Wind Shot — Skill

id `5040012` · JP 風弾 · internal (CN) 风弹 · element Wind

*Skill*  
Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown: Kibo 1 s / base 5 s / Kibo Arena 3 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 5 s · Kibo vs. CD: 3 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal (CN) 爆裂雷弹 · element Lightning

*Skill*  
Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Thunder Dash — Arena Special

id `50029620` · JP 雷霆の疾走 · internal (CN) 雷霆穿梭 · element Lightning

*Special Skill*  
Increases this Kibo's CRIT Rate and rushes forward, dealing Lightning DMG to enemies and inflicting "Shock". "Shock": Taking a Lightning critical hit triggers 1 lightning bolt that deals Lightning DMG to the target.

> Increases own CRIT Rate by 20% and rushes forward across the battlefield, dealing Lightning DMG equal to 567% of ATK to enemies and inflicting "Shock" for 6s. "Shock": When the bearer takes Lightning CRIT DMG, calls down 1 lightning bolt that deals Lightning DMG equal to 3% of the bearer's Max HP.

**Cooldown: base 24 s / mounted 12 s · SP 100/470 · Duration (text): 6 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 470 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500296104` | `1#56700\|2#0\|7#10000` |
| `500296106` | `1#2000\|2#0\|7#10000` |

## Traits

### Hawk Eyes — Trait (fixed)

id `5101220` · JP 鷹の眼 · internal (CN) 鹰眼

Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

> Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510122001` | `1#550\|2#0` |
| `510122002` | `1#1300\|2#0` |

[trait page / other Kibo with it](../traits/Hawk_Eyes.md)

### Trait — Arena Trait (fixed)

id `51020296` · JP 特性 · internal (CN) 雷羽

*Trait*  
Dealing DMG to an enemy increases the Lightning DMG that enemy takes. Continuously restores this Kibo's Energy while off-field.

> Dealing DMG to an enemy increases the Lightning DMG it takes by 15% for 12s. While off-field, restores 25 Energy to self every second.

**Cooldown: — (passive) · Duration (text): 12 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510202962` | `1#-1500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020296.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
- Recommended: [Spirited I](../factors/Spirited_I.md) (`533052`)
- Recommended: [Spirited II](../factors/Spirited_II.md) (`533053`)
- Recommended: [Spirited III](../factors/Spirited_III.md) (`533054`)
- Recommended: [Steadfast I](../factors/Steadfast_I.md) (`533055`)
- Recommended: [Steadfast II](../factors/Steadfast_II.md) (`533056`)
- Recommended: [Steadfast III](../factors/Steadfast_III.md) (`533057`)
- Recommended: [Stubborn I](../factors/Stubborn_I.md) (`533091`)
- Recommended: [Stubborn II](../factors/Stubborn_II.md) (`533092`)
- Recommended: [Stubborn III](../factors/Stubborn_III.md) (`533093`)
- Recommended: [Belligerent I](../factors/Belligerent_I.md) (`533094`)
- Recommended: [Belligerent II](../factors/Belligerent_II.md) (`533095`)
- Recommended: [Belligerent III](../factors/Belligerent_III.md) (`533096`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
