# Frogremi

JP フログレーミ · pet id `500370` · unit `220357` · element Wind, Lightning · tier (petrare) 4 · race Unique, Molt · role Support

> Frogremi are brimming with confidence. They control the sound waves around them to create a powerful zone where no other sound can drown them out. That's how they make sure everyone knows they've arrived!

[← index](../README.md)

## Special Skill

### Tempest Register — Special Skill

id `50037001` · JP 暴風の音域 · internal (CN) 风暴音域 · element Wind

*Special Skill*  
Continuously restores HP to all allies and restores Energy to Wind allies. Also grants all allies 1 Wind Mark.

> Plays music for 5s, restoring HP to all allies equal to {0} of this Kibo's Max HP every 1s and restoring {1} Energy to Wind allies. When the music ends, restores additional HP to all allies equal to {2} of this Kibo's Max HP. Also grants all allies 1 Wind Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 0.2%\|0.8%\|0.5% | 350 | 0 | 0 |
| 2 | 0.3%\|1%\|0.6% | 350 | 0 | 0 |
| 3 | 0.3%\|1.2%\|0.7% | 350 | 0 | 0 |
| 4 | 0.4%\|1.4%\|0.9% | 350 | 0 | 0 |
| 5 | 0.5%\|1.6%\|1% | 350 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 1 s, 5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500370000` | `1#8000\|2#0\|7#10000` | `1#1000\|2#0\|7#10000` | `1#12000\|2#0\|7#10000` | `1#14000\|2#0\|7#10000` | `1#16000\|2#0\|7#10000` |
| `500370017` | `1#20\|2#0\|7#10000` | `1#30\|2#0\|7#10000` | `1#30\|2#0\|7#10000` | `1#40\|2#0\|7#10000` | `1#50\|2#0\|7#10000` |
| `500370018` | `1#50\|2#0\|7#10000` | `1#60\|2#0\|7#10000` | `1#70\|2#0\|7#10000` | `1#90\|2#0\|7#10000` | `1#100\|2#0\|7#10000` |

## Skills

### Whirlwind Barrage — Skill

id `504032` · JP 旋風連射 · internal (CN) 旋风连射 · element Wind

*Skill*  
Summons 3 tornadoes that circle around self, dealing Wind DMG to enemies.

> Summons 3 tornadoes that orbit enemies, dealing up to {0} of ATK as Wind DMG over 4.8s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 84.8%\|0%\|0% | 80 | 0 | 0 |
| 2 | 102.4%\|0%\|0% | 80 | 0 | 0 |
| 3 | 128%\|0%\|0% | 80 | 0 | 0 |
| 4 | 153.6%\|0%\|0% | 80 | 0 | 0 |
| 5 | 171.2%\|0%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 17 s / Kibo Arena 25.5 s / mounted 3 s · GCD 2 s · Duration (text): 4.8 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 3 s · self CD: 17 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50403201` | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#800\|2#0\|3#0\|7#10000` | `1#960\|2#0\|3#0\|7#10000` | `1#1070\|2#0\|3#0\|7#10000` |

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

## Co-op Attack

### Frogremi's Leap — Co-op Attack

id `50037003` · JP フログレーミの跳躍 · internal (CN) 音霸跃 · element Lightning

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
| `500370003` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Peaceful Companion — Mounted Skill

id `50037005` · JP 穏やかな同行 · internal (CN) 音霸蛙-坐骑技能 · element Wind

*Mounted Skill*  
Passive: Enemies in the field do not initiate attacks against you while you are mounted.

> Passive: Enemies in the field do not initiate attacks against you while you are mounted.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · pet logic tag: 505 · validity condition: 5 · cast priority: 4

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50037002` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2165097308882176 — World skill: Attack

id `504101` · JP 2165097308882176 · internal (CN) 风-解密技能 · element Wind

*Skill*  
Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006919488832768 — World skill: Mining

id `700103` · JP 3006919488832768 · internal (CN) 关卡-沟通-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007348985562368 — World skill: Swift Step

id `700203` · JP 3007348985562368 · internal (CN) 关卡-开心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007778482291968 — slot 506

id `700303` · JP 3007778482291968 · internal (CN) 关卡-伤心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 2177982210770176 — slot 507

id `507101` · JP 2177982210770176 · internal (CN) 雷-解密技能 · element Lightning

*Skill*  
Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3006928078767360 — slot 508

id `700105` · JP 3006928078767360 · internal (CN) 关卡-沟通-雷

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

### Tempest Register — Arena Special

id `50037004` · JP 暴風の音域 · internal (CN) 风暴音域 · element Wind

*Special Skill*  
Plays a tune that continuously restores HP and Energy to allied Kibo on the field.

> Plays music for 5s. Every 1s, restores HP to allied Kibo on the field equal to 2% of this Kibo's Max HP and restores 15 Energy. When the music ends, restores additional HP equal to 5% of this Kibo's Max HP and 55 Energy to allied Kibo on the field.

*11111111111111111111*

**Cooldown: base 24 s / Kibo Arena 6.8 s / mounted 12 s · SP 100/560 · Duration (text): 1 s, 5 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 6.8 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500370010` | `1#15\|2#0\|7#10000` |
| `500370011` | `1#55\|2#0\|7#10000` |
| `500370019` | `1#200\|2#0\|7#10000` |
| `500370020` | `1#500\|2#0\|7#10000` |

## Traits

### Performer — Trait (fixed)

id `5101313` · JP 演奏家 · internal (CN) 演奏家

After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

> After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

**Cooldown: — (passive) · Duration (text): 24 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131302` | `1#200\|2#0` |
| `510131303` | `1#-1000\|2#0` |

[trait page / other Kibo with it](../traits/Performer.md)

### Trait — Arena Trait (fixed)

id `51020370` · JP 特性 · internal (CN) 演奏

*Trait*  
Increases Wind and Lightning DMG of allied Kibo on the field. Continuously restores this Kibo's Energy while off-field.

> Increases the Wind and Lightning DMG of allied Kibo on the field by 20% each. While off-field, restores 25 Energy to self every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510203702` | `1#2000\|2#0\|7#10000` |
| `510203703` | `1#2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020370.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Innate factor pool: [Cheerleader III](../factors/Cheerleader_III.md) (`532085`)
- Innate factor pool: [Cooperative I](../factors/Cooperative_I.md) (`532074`)
- Innate factor pool: [Cooperative II](../factors/Cooperative_II.md) (`532075`)
- Innate factor pool: [Cooperative III](../factors/Cooperative_III.md) (`532076`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
