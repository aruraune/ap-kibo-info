# Picarin

JP ピカリン · pet id `500365` · unit `220430` · element Light · tier (petrare) 3 · race Fantasy, Spirit · role Healing

> Picarin is born in dense forests and can absorb and emit light with its tail. That glow is its most striking feature. Timid and shy, it startles at the slightest noise. It often hides among leaves or blades of grass to enjoy a little peace undisturbed.

[← index](../README.md)

## Special Skill

### Picarin's Dance — Special Skill

id `50036503` · JP ピカリンの舞 · internal (CN) 萤萤之舞 · element Light

*Special Skill*  
Shields and heals all allies, and grants them 1 Light Mark.

> Grants all allies a shield equal to {0} of this Kibo's Max HP for 10s. Then dances for 4s, healing all allies for {1} of this Kibo's Max HP every 1s. When the dance ends, heals an additional {2} of this Kibo's Max HP. Grants all allies 1 Light Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 5%\|0.3%\|0.6% | 210 | 0 | 0 |
| 2 | 5%\|0.4%\|0.7% | 210 | 0 | 0 |
| 3 | 5%\|0.5%\|0.8% | 210 | 0 | 0 |
| 4 | 5%\|0.6%\|1% | 210 | 0 | 0 |
| 5 | 5%\|0.7%\|1.1% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 1 s, 4 s, 10 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500365001` | `1#30\|2#0\|7#10000` | `1#40\|2#0\|7#10000` | `1#50\|2#0\|7#10000` | `1#60\|2#0\|7#10000` | `1#70\|2#0\|7#10000` |
| `500365002` | `1#60\|2#0\|7#10000` | `1#70\|2#0\|7#10000` | `1#80\|2#0\|7#10000` | `1#100\|2#0\|7#10000` | `1#110\|2#0\|7#10000` |
| `500365003` | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` |

## Skills

### Homing Light Orb — Skill

id `508028` · JP 追尾光体 · internal (CN) 光体追击 · element Light

*Skill*  
Fires a homing light orb at the enemy, dealing Light DMG.

> Gathers light and fires 3 homing light orbs at enemies, dealing {0} of ATK as Light DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 7.3%\|0%\|0% | 15 | 0 | 0 |
| 2 | 8.7%\|0%\|0% | 15 | 0 | 0 |
| 3 | 10.9%\|0%\|0% | 15 | 0 | 0 |
| 4 | 13.1%\|0%\|0% | 15 | 0 | 0 |
| 5 | 14.6%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 1 s / Kibo Arena 1.5 s / mounted 1 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 1 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50802801` | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

### Falling Light Spear — Skill

id `508123` · JP 光槍の墜撃 · internal (CN) 光矛坠击 · element Light

*Skill*  
Summons spears of light above enemies, dealing Light DMG.

> Gathers light and summons 1 spear of light above the target location, dealing {0} of ATK as Light DMG to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9%\|0%\|0% | 15 | 0 | 0 |
| 2 | 26.2%\|0%\|0% | 15 | 0 | 0 |
| 3 | 32.8%\|0%\|0% | 15 | 0 | 0 |
| 4 | 39.3%\|0%\|0% | 15 | 0 | 0 |
| 5 | 43.7%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50812301` | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Picarin's Attack — Co-op Attack

id `50036501` · JP ピカリンの攻撃 · internal (CN) 萤萤击 · element Light

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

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
| `500365000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50036502` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2182277178066176 — World skill: Attack

id `508101` · JP 2182277178066176 · internal (CN) 光-解密技能 · element Light

*Skill*  
Light Puzzle Skill

> Light Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006940963669248 — World skill: Mining

id `700108` · JP 3006940963669248 · internal (CN) 关卡-沟通-光

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 3007370460398848 — World skill: Swift Step

id `700208` · JP 3007370460398848 · internal (CN) 关卡-开心-光

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 3007799957128448 — slot 506

id `700308` · JP 3007799957128448 · internal (CN) 关卡-伤心-光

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

### Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal (CN) 光体连射 · element Light

*Skill*  
Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal (CN) 光体追击 · element Light

*Skill*  
Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown: Kibo 8 s / base 3 s / Kibo Arena 8 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 3 s · Kibo vs. CD: 8 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Picarin's Dance — Arena Special

id `50036504` · JP ピカリンの舞 · internal (CN) 萤萤之舞 · element Light

*Special Skill*  
Continuously restores HP to allied Kibo in the area. When the effect ends, restores additional HP to the nearest allied Kibo.

> For 4s, heals allied Kibo in range for 23% of this Kibo's ATK every second. Afterwards, heals the nearest allied Kibo for an additional 124% of this Kibo's ATK.

**Cooldown: base 24 s / Kibo Arena 6.3 s / mounted 12 s · SP 100/560 · Duration (text): 4 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 6.3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500365004` | `1#2300\|2#0\|7#10000` |
| `500365005` | `1#12400\|2#0\|7#10000` |

## Traits

### Healing Glimmer — Trait (fixed)

id `5101403` · JP 癒しの微光 · internal (CN) 治愈微光

After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

> After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510140302` | `1#2700\|2#0` |

[trait page / other Kibo with it](../traits/Healing_Glimmer.md)

### Trait — Arena Trait (fixed)

id `51020367` · JP 特性 · internal (CN) 愈合

*Trait*  
After an allied Kibo uses a Special Skill, restores HP to that Kibo. Continuously restores this Kibo's Energy while off-field.

> After an allied Kibo uses a Special Skill, restores HP to that Kibo equal to 15% of this Kibo's ATK. While waiting to be deployed, restores 25 Energy to self every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510203672` | `1#6667\|2#5000\|7#10000` |
| `510203675` | `1#1500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020367.md)

## Factors

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Caring I](../factors/Caring_I.md) (`532086`)
- Innate factor pool: [Caring II](../factors/Caring_II.md) (`532087`)
- Innate factor pool: [Caring III](../factors/Caring_III.md) (`532088`)
- Innate factor pool: [Altruistic I](../factors/Altruistic_I.md) (`532101`)
- Innate factor pool: [Altruistic II](../factors/Altruistic_II.md) (`532102`)
- Innate factor pool: [Altruistic III](../factors/Altruistic_III.md) (`532103`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
