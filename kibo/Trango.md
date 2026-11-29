# Trango

JP トランゴ · pet id `500206` · unit `220302` · element Light · tier (petrare) 3 · race Unique, Scale · role Support

Variant name: Variant Trango

> A very gentle Kibo found all over the world. Trango are good at carrying loads and like to pile food or anything interesting on their backs. The trouble is, it always falls off along the way.

[← index](../README.md)

## Special Skill

### Earthquake Reverberation — Special Skill

id `50020601` · JP 地揺れの残響 · internal (CN) 震地回响 · element Light

*Special Skill*  
Deals Light DMG to nearby enemies and increases all allies' ATK. Also grants all allies 1 Light Mark.

> Stomps the ground, dealing up to {0} of ATK as Light DMG to nearby enemies. Increases all allies' ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}, for 8s. Grants all allies 1 Light Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 157.2%\|0.9%\|0.1%\|4.5% | 280 | 0 | 0 |
| 2 | 188.7%\|0.9%\|0.1%\|5.4% | 280 | 0 | 0 |
| 3 | 235.8%\|0.9%\|0.2%\|6.8% | 280 | 0 | 0 |
| 4 | 282.9%\|0.9%\|0.2%\|8.1% | 280 | 0 | 0 |
| 5 | 314.4%\|0.9%\|0.2%\|9% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 8 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500206002` | `1#270\|2#10000\|7#10000` | `1#310\|2#10000\|7#10000` | `1#350\|2#10000\|7#10000` | `1#400\|2#10000\|7#10000` | `1#440\|2#10000\|7#10000` |
| `500206003` | `1#5240\|2#0\|7#10000` | `1#6290\|2#0\|7#10000` | `1#7860\|2#0\|7#10000` | `1#9430\|2#0\|7#10000` | `1#10480\|2#0\|7#10000` |
| `500206004` | `1#130\|2#0\|7#10000` | `1#150\|2#0\|7#10000` | `1#170\|2#0\|7#10000` | `1#190\|2#0\|7#10000` | `1#210\|2#0\|7#10000` |
| `500206013` | `1#103\|2#450\|7#10000\|8#90` | `1#129\|2#540\|7#10000\|8#90` | `1#169\|2#680\|7#10000\|8#90` | `1#206\|2#810\|7#10000\|8#90` | `1#231\|2#900\|7#10000\|8#90` |

## Skills

### Light Orb Barrage — Skill

id `508022` · JP 光体連射 · internal (CN) 光体连射 · element Light

*Skill*  
Fires 3 bursts of light at enemies, dealing Light DMG.

> Gathers light and fires 3 masses of light at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.5%\|0%\|0% | 45 | 0 | 0 |
| 2 | 63%\|0%\|0% | 45 | 0 | 0 |
| 3 | 78.6%\|0%\|0% | 45 | 0 | 0 |
| 4 | 94.5%\|0%\|0% | 45 | 0 | 0 |
| 5 | 105%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 10 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 10 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50802201` | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

### Piercing Laser — Skill

id `508051` · JP 貫通レーザー · internal (CN) 穿透光束 · element Light

*Skill*  
Fires a Piercing Laser at enemies, dealing Light DMG.

> Gathers light and fires a piercing laser at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9%\|0%\|0% | 15 | 0 | 0 |
| 2 | 26.2%\|0%\|0% | 15 | 0 | 0 |
| 3 | 32.8%\|0%\|0% | 15 | 0 | 0 |
| 4 | 39.3%\|0%\|0% | 15 | 0 | 0 |
| 5 | 43.7%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 4 s / Kibo Arena 6 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 4 s · Kibo vs. CD: 6 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50805101` | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Trango's Crushing Pressure — Co-op Attack

id `50020604` · JP トランゴの重圧 · internal (CN) 驮驮重压 · element Light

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
| `500206000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Energy Saver — Mounted Skill

id `50020606` · JP 省エネ体質 · internal (CN) 驮驮龙-坐骑技能 · element Light

*Mounted Skill*  
Passive: Moving consumes no Fullness. Dashing consumes less Fullness.

> Passive: Moving consumes no Fullness. Dashing consumes less Fullness.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 13 · pet logic tag: 505 · validity condition: 5 · cast priority: 4

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50020603` · internal (CN) 宠物大招瞬移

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

### Earthquake Reverberation — Arena Special

id `50020605` · JP 地揺れの残響 · internal (CN) 震地回响 · element Light

*Special Skill*  
Deals Light DMG to nearby enemies and shields allied Kibo on the field. Allied Kibo with this shield deal more Light DMG.

> Stomps the ground for Light DMG equal to 172% of ATK to nearby enemies. Also grants on-field allied Kibo a shield equal to 8% of their individual Max HP for 10s. While shielded, they deal 20% more Light DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/600 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 600 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500206007` | `1#800\|2#10000\|7#10000` |
| `500206008` | `1#2000\|2#0\|7#10000` |
| `500206009` | `1#17200\|2#0\|7#10000` |

## Traits

### Polarizing Hide — Trait (fixed)

id `5101311` · JP 偏光表皮 · internal (CN) 折光表皮

Increases all allies' Light EX DMG by 22%.

> Increases all allies' Light EX DMG by 22%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131101` | `1#2200\|2#0` |

[trait page / other Kibo with it](../traits/Polarizing_Hide.md)

### Trait — Arena Trait (fixed)

id `51020206` · JP 特性 · internal (CN) 光肤

*Trait*  
Reduces this Kibo's ATK and increases allied Kibo's DEF and Light DMG.

> Reduces own ATK by 10%, increases allied Kibo DEF by 20%, and increases their Light DMG dealt by 10%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510202061` | `1#-1000\|2#0\|7#10000` |
| `510202062` | `1#2000\|2#0\|7#10000` |
| `510202063` | `1#1000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020206.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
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
