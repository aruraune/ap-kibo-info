# Seresha

JP セレーシャ · pet id `500537` · unit `220350` · element Wood Attribute, Light · tier (petrare) 8 · race Fantasy, Spirit · role Healing

> A mysterious Kibo that symbolizes "gold" and "abundance." Some say it embodies the will of the elements and nature itself. Seresha governs the Star Vessel energy of "maturation" and "transmutation," turning intangible wishes into full ears of wheat or gleaming gold. It's said to appear only in the "Golden Land of Plenty" and never set foot outside it. The truth is the other way around: wherever Seresha goes becomes a Golden Land of Plenty.

[← index](../README.md)

## Special Skill

### Bountiful Field — Special Skill

id `50053701` · JP 豊穣領域 · internal (CN) 丰收领域 · element Light

*Special Skill*  
Creates a Bountiful Field that continuously heals all allies and increases their ATK and DEF.

> Creates a field of abundance for 7.5s. Every 0.5s, restores HP to allies in the field equal to {0} of this Kibo's Max HP. Increases their ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}. Also increases their DEF by {4}, plus {5} for every 1000 base Max HP, up to {6}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 0.5%\|1.5%\|0.2%\|7.5%\|3.6%\|0.4%\|18% | 420 | 0 | 0 |
| 2 | 0.6%\|1.5%\|0.2%\|9%\|3.6%\|0.5%\|21.6% | 420 | 0 | 0 |
| 3 | 0.8%\|1.5%\|0.3%\|11.3%\|3.6%\|0.7%\|27% | 420 | 0 | 0 |
| 4 | 1%\|1.5%\|0.3%\|13.5%\|3.6%\|0.8%\|32.4% | 420 | 0 | 0 |
| 5 | 1.1%\|1.5%\|0.4%\|15%\|3.6%\|0.9%\|36% | 420 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 0.5 s, 7.5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500537002` | `1#50\|2#0\|7#10000\|8#0` | `1#60\|2#0\|7#10000\|8#0` | `1#80\|2#0\|7#10000\|8#0` | `1#100\|2#0\|7#10000\|8#0` | `1#110\|2#0\|7#10000\|8#0` |
| `500537004` | `1#171\|2#750\|7#10000\|8#150` | `1#214\|2#900\|7#10000\|8#150` | `1#280\|2#1130\|7#10000\|8#150` | `1#343\|2#1350\|7#10000\|8#150` | `1#386\|2#1500\|7#10000\|8#150` |
| `500537009` | `1#411\|2#1800\|7#10000\|8#360` | `1#514\|2#2160\|7#10000\|8#360` | `1#669\|2#2700\|7#10000\|8#360` | `1#823\|2#3240\|7#10000\|8#360` | `1#926\|2#3600\|7#10000\|8#360` |

## Skills

### Radiant Salvo — Skill

id `508003` · JP 輝光乱射 · internal (CN) 辉光四射 · element Light

*Skill*  
Fires a series of homing light orbs at the target, dealing Light DMG.

> Fires 7 homing radiant orbs at the target in succession, dealing {0} of ATK as Light DMG per 1 orb that hits.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 25%\|0%\|0% | 70 | 0 | 0 |
| 2 | 30%\|0%\|0% | 70 | 0 | 0 |
| 3 | 37.5%\|0%\|0% | 70 | 0 | 0 |
| 4 | 44.9%\|0%\|0% | 70 | 0 | 0 |
| 5 | 49.9%\|0%\|0% | 70 | 0 | 0 |

**Cooldown: Kibo 6 s / base 8 s / Kibo Arena 12 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 5

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701350` | `1#2500\|2#0\|3#0\|7#10000` | `1#3000\|2#0\|3#0\|7#10000` | `1#3750\|2#0\|3#0\|7#10000` | `1#4490\|2#0\|3#0\|7#10000` | `1#4990\|2#0\|3#0\|7#10000` |

### Rapid Leaf Blades — Skill

id `505063` · JP 葉刃速射 · internal (CN) 飞叶速射 · element Wood Attribute

*Skill*  
Fires multiple blades to either side. They fly toward enemies, dealing Wood DMG and increasing the Wood DMG those enemies take.

> Launches several flying blades to either side. They curve toward enemies, dealing {0} of ATK as Wood DMG per 1 blade. Also inflicts "Wood DMG Taken Up (S)", increasing enemies' Wood DMG Taken by {1} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 7.7%\|4.5% | 80 | 0 | 0 |
| 2 | 9.3%\|4.5% | 80 | 0 | 0 |
| 3 | 11.6%\|4.5% | 80 | 0 | 0 |
| 4 | 13.9%\|4.5% | 80 | 0 | 0 |
| 5 | 15.5%\|4.5% | 80 | 0 | 0 |

**Cooldown: Kibo 4 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50506301` | `1#770\|2#0\|3#0\|7#10000` | `1#930\|2#0\|3#0\|7#10000` | `1#1160\|2#0\|3#0\|7#10000` | `1#1390\|2#0\|3#0\|7#10000` | `1#1550\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Power of Plenty — Co-op Attack

id `50053704` · JP 豊穣の力 · internal (CN) 丰收之力 · element Light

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

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500537000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50053702` · internal (CN) 宠物大招瞬移 · element Light

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2169392276178176 — World skill: Attack

id `505101` · JP 2169392276178176 · internal (CN) 木-解密技能 · element Wood Attribute

*Skill*  
Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 2 · lock range: 20.0 · skill tag: 104 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006936668701952 — World skill: Mining

id `700107` · JP 3006936668701952 · internal (CN) 关卡-沟通-木

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 104 · cast priority: 2

### 3007366165431552 — World skill: Swift Step

id `700207` · JP 3007366165431552 · internal (CN) 关卡-开心-木

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 104 · cast priority: 2

### 3007795662161152 — slot 506

id `700307` · JP 3007795662161152 · internal (CN) 关卡-伤心-木

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 104 · cast priority: 2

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

### Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal (CN) 光体连射 · element Light

*Skill*  
Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal (CN) 能量弹 · element Wood Attribute

*Skill*  
Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Bountiful Field — Arena Special

id `50053705` · JP 豊穣領域 · internal (CN) 丰收领域 · element Light

*Special Skill*  
Creates a field of abundance, continuously restoring HP to allied Kibo inside and increasing their Wood and Light DMG.

> Creates a field of abundance for 8s. Every 1s, restores 2% of each allied Kibo's Max HP to that Kibo while inside. Increases the Wood and Light DMG dealt by allied Kibo inside by 20% each.

**Cooldown: base 24 s / Kibo Arena 13.8 s / mounted 12 s · Duration (text): 1 s, 8 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 13.8 s · mount CD: 12 s · Kibo SP max: 560 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500537011` | `1#200\|2#0` |
| `500537012` | `1#2000\|2#0` |
| `500537013` | `1#2000\|2#0` |

## Traits

### Photosynthetic Leaves — Trait (fixed)

id `5101401` · JP 光合成の葉 · internal (CN) 光合叶片

Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

> Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

**Cooldown: — (passive) · Duration (text): 1 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510140101` | `1#60\|2#0` |
| `510140103` | `1#60\|2#0` |

[trait page / other Kibo with it](../traits/Photosynthetic_Leaves.md)

### Golden Eternity — 102 (fixed)

id `520184` · JP 黄金の永遠 · internal (CN) 黄金永恒

When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

> When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `520184008` | `1#3000\|2#0` |

[trait page / other Kibo with it](../traits/Golden_Eternity.md)

### Trait — Arena Trait (fixed)

id `51020537` · JP 特性 · internal (CN) 丰饶

*Trait*  
Increases this Kibo's Healing Bonus and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field.

> Increases own Healing Bonus by 30% and reduces Max HP by 10%. While off-field, restores 25 own Energy per second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510205371` | `1#-1000\|2#0` |
| `510205372` | `1#3000\|2#0` |

[trait page / other Kibo with it](../traits/Trait_51020537.md)

## Factors

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Earth's Kindness](../factors/Earths_Kindness.md) (`536012`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
