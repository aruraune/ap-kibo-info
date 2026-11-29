# Jadeion

JP ジェイディオン · pet id `500871` · unit `220599` · element Ice · tier (petrare) 8 · race Unique, Scale · role Support

> Jadeion lives in the deepest waters of icy seas and excels at ranged attacks and spellwork. It loves to explore the unknown and takes an interest in artifacts that have sunk into the deep. Wild Jadeion rarely come ashore.

[← index](../README.md)

## Special Skill

### Frost Blossom Flurry — Special Skill

id `50087101` · JP 氷華乱舞 · internal (CN) 冰华乱舞 · element Ice

*Special Skill*  
Rains ice pillars ahead, dealing Ice DMG to enemies in range and deploying an array of ice crystals. The crystals continuously fire beams of ice and explode, dealing further Ice DMG. Grants all allies 1 Ice Mark.

> Rains Ice Pillars ahead, dealing {0} of ATK as Ice DMG to enemies in the area. Then creates an array of 10 Ice Crystals. The crystals fire up to 13 icy beams in succession, dealing {1} of ATK as Ice DMG to enemies in a line. Afterward, detonates the ice trails left on the ground, dealing {2} of ATK as Ice DMG to enemies in a wide area. Grants all allies 1 Ice Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 285%\|131.6%\|855.1% | 495 | 0 | 0 |
| 2 | 342%\|157.9%\|1026.1% | 495 | 0 | 0 |
| 3 | 427.6%\|197.3%\|1282.7% | 495 | 0 | 0 |
| 4 | 513.1%\|236.8%\|1539.2% | 495 | 0 | 0 |
| 5 | 570.1%\|263.1%\|1710.2% | 495 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500871001` | `1#13160\|7#10000` | `1#15790\|7#10000` | `1#19730\|7#10000` | `1#23680\|7#10000` | `1#26310\|7#10000` |
| `500871009` | `1#28500\|7#10000` | `1#34200\|7#10000` | `1#42760\|7#10000` | `1#51310\|7#10000` | `1#57010\|7#10000` |
| `500871010` | `1#85510\|7#10000` | `1#102610\|7#10000` | `1#128270\|7#10000` | `1#153920\|7#10000` | `1#171020\|7#10000` |

## Skills

### 3x Ice Pillar — Skill

id `503011` · JP 3連氷柱 · internal (CN) 冰锥 · element Ice

*Skill*  
Fires multiple Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 ice pillars at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9%\|0%\|0% | 10 | 0 | 0 |
| 2 | 26.1%\|0%\|0% | 10 | 0 | 0 |
| 3 | 32.7%\|0%\|0% | 10 | 0 | 0 |
| 4 | 39.3%\|0%\|0% | 10 | 0 | 0 |
| 5 | 43.8%\|0%\|0% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 3 s / Kibo Arena 4.5 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 3 s · Kibo vs. CD: 4.5 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50302401` | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

### Freeze Laser — Skill

id `503073` · JP 凍結レーザー · internal (CN) 冰冻光线 · element Ice

*Skill*  
Fires a continuous, long beam at enemies, dealing Ice DMG on hit.

> Fires a continuous long beam at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 127.8%\|0%\|0% | 75 | 0 | 0 |
| 2 | 153.6%\|0%\|0% | 75 | 0 | 0 |
| 3 | 192%\|0%\|0% | 75 | 0 | 0 |
| 4 | 229.8%\|0%\|0% | 75 | 0 | 0 |
| 5 | 255.6%\|0%\|0% | 75 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 16 s / Kibo Arena 24 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 16 s · Kibo vs. CD: 24 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50307301` | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3200\|2#0\|3#0\|7#10000` | `1#3830\|2#0\|3#0\|7#10000` | `1#4260\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Polar Breath — Co-op Attack

id `50087103` · JP 極地の吐息 · internal (CN) 极地吐息 · element Ice

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires an icy beam at the target, dealing {0} of ATK as Ice DMG and heavy damage to the enemy's Posture Gauge.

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
| `500871000` | `1#25110\|7#10000` | `1#35160\|7#10000` | `1#45200\|7#10000` | `1#55250\|7#10000` | `1#65290\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50087102` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 50002207 — slot 401

id `50002207`

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 10.0 · cast priority: 1

### 2160802341586176 — World skill: Attack

id `503101` · JP 2160802341586176 · internal (CN) 冰-解密技能 · element Ice

*Skill*  
Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006932373734656 — World skill: Mining

id `700106` · JP 3006932373734656 · internal (CN) 关卡-沟通-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 3007361870464256 — World skill: Swift Step

id `700206` · JP 3007361870464256 · internal (CN) 关卡-开心-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 3007791367193856 — slot 506

id `700306` · JP 3007791367193856 · internal (CN) 关卡-伤心-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal (CN) 冰锥 · element Ice

*Skill*  
Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal (CN) 冰矛 · element Ice

*Skill*  
Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Frost Blossom Flurry — Arena Special

id `50087110` · JP 氷華乱舞 · internal (CN) 冰菱矩阵 · element Ice

*Special Skill*  
Fires multiple clusters of ice, dealing Ice DMG to enemies, increasing their Ice DMG Taken, and inflicting "Chill". "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Fires multiple clusters of ice, dealing up to 634% of ATK as Ice DMG and increasing enemy Ice DMG Taken by 20% for 16s. Also inflicts up to 10 stacks of "Chill". "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

**Cooldown: base 24 s / mounted 12 s · SP 100/560 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500871006` | `1#12200\|2#0\|7#10000` |
| `500871007` | `1#-2000\|2#0\|7#10000` |
| `500871008` | `1#3000\|2#0\|7#10000` |

## Traits

### Might of the Frost King — Trait (fixed)

id `5101643` · JP 極寒の王威 · internal (CN) 极寒王威

When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

> When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

**Cooldown: — (passive) · Duration (text): 2 s, 16 s, 30 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `520201028` | `1#-1467\|2#-270\|7#10000\|8#-50` |

[trait page / other Kibo with it](../traits/Might_of_the_Frost_King.md)

### Dragon Bloodline — 102 (fixed)

id `5101201` · JP 竜族の血脈 · internal (CN) 龙族血脉

Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

> Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510120101` | `1#470\|2#0` |
| `510120102` | `1#470\|2#0` |
| `510120103` | `1#470\|2#0` |

[trait page / other Kibo with it](../traits/Dragon_Bloodline.md)

### Trait — Arena Trait (fixed)

id `51020871` · JP 特性 · internal (CN) 玉鳞玄龙-冰天气

*Trait*  
On entering the field, changes the weather to "Frost and Snow". "Frost and Snow": Increases Ice DMG dealt by all on-field Ice Kibo and continuously applies "Chill" to on-field Kibo of other elements. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> On entry, resonates with a Star Vessel to change the weather to "Frost and Snow" for 30s. "Frost and Snow": All Ice Kibo on the field deal 30% more Ice DMG. All other Kibo on the field gain 1 stack of "Chill" every second. "Chill": At 10 stacks, becomes "Freeze". "Freeze": The bearer cannot act.

**Cooldown: — (passive) · Duration (text): 30 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_51020871.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Superconductor](../factors/Superconductor.md) (`536031`)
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
