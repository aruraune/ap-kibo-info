# Tsurnefi

JP ツルネフィ · pet id `500048` · unit `200191` · element Wood Attribute · tier (petrare) 2 · race Fantasy, Spirit · role Healing

Variant name: Variant Tsurnefi

> Tsurnefi are fairly laid-back. They like to play music as they walk, though they usually just wander around a spot they like. As they play, they call on the wind to carry pollen shed by the tufts on their branches. You can spot where a Tsurnefi has passed by the plants it favors growing in its wake.

[← index](../README.md)

## Special Skill

### The Reverberation of Tsurnefi — Special Skill

id `50004805` · JP ツルネフィの残響 · internal (CN) 蔓音回响 · element Wood Attribute

*Special Skill*  
Creates a field of Wood energy that continuously restores HP and grants shields to allies in range.

> Creates a field of Wood energy for 10s. Every 2s, restores HP to allies in the area equal to {0} of this Kibo's Max HP and shields them for 10s for {1} of this Kibo's Max HP.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1.2%\|13% | 280 | 0 | 0 |
| 2 | 1.4%\|15.6% | 280 | 0 | 0 |
| 3 | 1.7%\|19.5% | 280 | 0 | 0 |
| 4 | 2.1%\|23.5% | 280 | 0 | 0 |
| 5 | 2.3%\|26.1% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 7.2 s / mounted 12 s · SP 100/100 · Duration (text): 2 s, 10 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 7.2 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500048003` | `1#120\|2#0\|7#10000` | `1#140\|2#0\|7#10000` | `1#170\|2#0\|7#10000` | `1#210\|2#0\|7#10000` | `1#230\|2#0\|7#10000` |
| `500048019` | `1#1300\|2#10000\|7#10000` | `1#1560\|2#10000\|7#10000` | `1#1950\|2#10000\|7#10000` | `1#2350\|2#10000\|7#10000` | `1#2610\|2#10000\|7#10000` |

## Skills

### Triple Blossom Shot — Skill

id `505122` · JP 開花の三連弾 · internal (CN) 绽放打击 · element Wood Attribute

*Skill*  
Summons 3 Flower Cannons nearby. They fire missiles at enemies in several volleys, dealing Wood DMG.

> Summons 3 Flower Cannons nearby. They fire missiles at enemies in several volleys, dealing {0} of ATK as Wood DMG per 1 volley.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 4.4% | 45 | 0 | 0 |
| 2 | 5.2% | 45 | 0 | 0 |
| 3 | 6.6% | 45 | 0 | 0 |
| 4 | 7.9% | 45 | 0 | 0 |
| 5 | 8.7% | 45 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 6 s / Kibo Arena 9 s / mounted 6 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 6 s · Kibo vs. CD: 9 s · mount CD: 6 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50512201` | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#660\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` |

### Floating Missile Barrage — Skill

id `505112` · JP 浮遊連弾 · internal (CN) 浮游连弹 · element Wood Attribute

*Skill*  
Fires multiple energy missiles in succession, dealing Wood DMG to enemies. On the 5th attack, fires 1 additional giant energy missile.

> Fires several energy missiles in succession, dealing {0} of ATK as Wood DMG per 1 missile. On the 5th attack, fires 1 additional giant energy missile, dealing {1} of ATK as Wood DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 2%\|21% | 45 | 0 | 0 |
| 2 | 2.4%\|25.2% | 45 | 0 | 0 |
| 3 | 2.9%\|31.5% | 45 | 0 | 0 |
| 4 | 3.5%\|37.8% | 45 | 0 | 0 |
| 5 | 3.9%\|42% | 45 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 1 s / Kibo Arena 1.5 s / mounted 1 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 1 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50511201` | `1#200\|2#0\|3#0\|7#10000` | `1#240\|2#0\|3#0\|7#10000` | `1#290\|2#0\|3#0\|7#10000` | `1#350\|2#0\|3#0\|7#10000` | `1#390\|2#0\|3#0\|7#10000` |
| `50511202` | `1#2100\|2#0\|3#0\|7#10000` | `1#2520\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3780\|2#0\|3#0\|7#10000` | `1#4200\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Tsurnefi's Charge — Co-op Attack

id `50004804` · JP ツルネフィの突撃 · internal (CN) 蔓音冲击 · element Wood Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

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
| `500048002` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50004803` · internal (CN) 宠物大招瞬移 · element Wood Attribute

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

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Flying Blade — Skill

id `5050013` · JP 飛刃 · internal (CN) 飞叶 · element Wood Attribute

*Skill*  
Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal (CN) 能量弹 · element Wood Attribute

*Skill*  
Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### The Reverberation of Tsurnefi — Arena Special

id `50004806` · JP ツルネフィの残響 · internal (CN) 蔓音回响 · element Wood Attribute

*Special Skill*  
Grants allied Kibo on the field an effect that restores their this Kibo's Energy every 1s while waiting to be deployed. Stacks. Then changes the weather to "Breath of the Forest". "Breath of the Forest": Increases Wood DMG dealt by all Kibo and continuously restores their HP.

> Grants allied Kibo on the field 1 stack of an effect that restores 10 of their own Energy every 1s while waiting to deploy (max 3 stacks). Then resonates with the Star Vessels to change the weather to "Breath of the Forest" for 30s. "Breath of the Forest": All on-field Kibo deal 30% more Wood DMG and recover 0.2% of their Max HP every 2s.

**Cooldown: base 24 s / mounted 12 s · SP 100/560 · Duration (text): 1 s, 2 s, 30 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500048010` | `1#20\|2#0\|7#10000` |
| `500048018` | `1#3900\|2#0\|7#10000` |
| `500048020` | `1#10\|2#0\|7#10000` |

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

### Trait — Arena Trait (fixed)

id `51020048` · JP 特性 · internal (CN) 木花苞

*Trait*  
Increases nearby allied Kibo's ATK. Allied Wood Kibo also gain Healing Received. While off-field, continuously restores this Kibo's Energy.

> Increases nearby allied Kibo's ATK by 10%. Allied Wood Kibo also gain 15% Healing Received. While waiting to deploy, restores 25 own Energy per second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200482` | `1#1000\|2#0\|7#10000` |
| `510200483` | `1#1500\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020048.md)

## Factors

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Persistent I](../factors/Persistent_I.md) (`532092`)
- Innate factor pool: [Persistent II](../factors/Persistent_II.md) (`532093`)
- Innate factor pool: [Persistent III](../factors/Persistent_III.md) (`532094`)
- Innate factor pool: [Indomitable I](../factors/Indomitable_I.md) (`532095`)
- Innate factor pool: [Indomitable II](../factors/Indomitable_II.md) (`532096`)
- Innate factor pool: [Indomitable III](../factors/Indomitable_III.md) (`532097`)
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
