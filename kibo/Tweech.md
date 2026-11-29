# Tweech

JP ツイーチ · pet id `500605` · unit `220391` · element Wind · tier (petrare) 4 · race Unique, Feather · role Healing

> Round little birds that often sit together in rows, Tweech are famous chatterboxes. Their quick, short calls never seem to stop, and their faces are wonderfully expressive. They chatter to socialize or to get the attention of other Kibo and intelligent folk. Perhaps only food and sleep can keep them quiet.

[← index](../README.md)

## Special Skill

### Healing Dust — Special Skill

id `50060502` · JP 癒しの粉塵 · internal (CN) 治愈粉尘 · element Wind

*Special Skill*  
Continuously restores HP to nearby allies.

> Circles its partner, healing nearby allies up to 3 times. Restores {0} of this Kibo's Max HP per 1 heal.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1.8% | 210 | 0 | 0 |
| 2 | 2.2% | 210 | 0 | 0 |
| 3 | 2.7% | 210 | 0 | 0 |
| 4 | 3.3% | 210 | 0 | 0 |
| 5 | 3.6% | 210 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500605005` | `2#0\|3#180\|7#10000` | `2#0\|3#220\|7#10000` | `2#0\|3#270\|7#10000` | `2#0\|3#330\|7#10000` | `2#0\|3#360\|7#10000` |

## Skills

### Breeze Shot — Skill

id `504012` · JP そよ風弾 · internal (CN) 小风弹 · element Wind

*Skill*  
Fires a wind shot at the target, dealing Wind DMG.

> Fires 3 Breeze Shots at enemies in succession, dealing {0} of ATK as Wind DMG per 1 shot to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 2.9%\|0%\|0% | 5 | 0 | 0 |
| 2 | 3.5%\|0%\|0% | 5 | 0 | 0 |
| 3 | 4.4%\|0%\|0% | 5 | 0 | 0 |
| 4 | 5.2%\|0%\|0% | 5 | 0 | 0 |
| 5 | 5.8%\|0%\|0% | 5 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 1 s / Kibo Arena 1.5 s / mounted 1 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 1 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50401201` | `1#290\|2#0\|3#0\|7#10000` | `1#350\|2#0\|3#0\|7#10000` | `1#440\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#580\|2#0\|3#0\|7#10000` |

### Wind Blade Expansion — Skill

id `504014` · JP 風刃の拡張 · internal (CN) 扩散风刃 · element Wind

*Skill*  
Sends a growing wind blade toward the target, dealing Wind DMG.

> Fires 1 growing Wind Blade at the target, dealing {0} of ATK as Wind DMG per 1 hit. Can hit up to 12 times.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 29.1%\|0%\|0% | 55 | 0 | 0 |
| 2 | 35%\|0%\|0% | 55 | 0 | 0 |
| 3 | 43.7%\|0%\|0% | 55 | 0 | 0 |
| 4 | 52.4%\|0%\|0% | 55 | 0 | 0 |
| 5 | 58.3%\|0%\|0% | 55 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50401401` | `1#2910\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#5830\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Tweech's Ambush — Co-op Attack

id `50060505` · JP ツイーチの突襲 · internal (CN) 啾啾突袭 · element Wind

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1%\|65% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500605004` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50060503` · internal (CN) 宠物大招瞬移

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

### Wind Blade — Skill

id `5040013` · JP 風刃 · internal (CN) 风刃 · element Wind

*Skill*  
Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Restorative Dust — Arena Special

id `50060506` · JP 回復の粉塵 · internal (CN) 治疗粉尘 · element Wind

*Special Skill*  
Continuously restores HP to nearby allied Kibo.

> Circles in the air, healing nearby allied Kibo up to 3 times. Restores 3.2% of this Kibo's Max HP per 1 heal.

**Cooldown: base 24 s / mounted 12 s · SP 100/560**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500605003` | `1#320\|2#0\|7#10000` |

## Traits

### Warm and Cozy — Trait (fixed)

id `5101402` · JP ぽかぽか · internal (CN) 暖绒绒

Increases all allies' Healing Received by 14%.

> Increases all allies' Healing Received by 14%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510140201` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Warm_and_Cozy.md)

### Trait — Arena Trait (fixed)

id `51020606` · JP 特性 · internal (CN) 信使

*Trait*  
When using a Kibo Special Skill, increases this Kibo's Healing Bonus. Can stack. While off-field, continuously restores this Kibo's Energy.

> Using a Kibo Special Skill increases own Healing Bonus by 6%, up to 5 stacks. While waiting to be deployed, restores 25 Energy to self every second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510206062` | `1#-1000\|2#0\|7#10000` |
| `510206063` | `1#3000\|2#0\|7#10000` |
| `510206064` | `1#600\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020606.md)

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
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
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
