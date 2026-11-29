# Kaea

JP カエア · pet id `500752` · unit `220440` · element Water Attribute · tier (petrare) 5 · race Unique, Beast · role Support · special

> Kaea was born on a farm outside Fleece. While still little, Kaea was taken in by the former director of Carnon Sanatorium, who placed the young Kibo in Anais's care. Over time, Kaea grew into a dependable Star Link companion, helping Anais treat patients and ease their families' worries. Anais made the medical bag Kaea carries, and whenever Anais needs help, Kaea is the first to rush to her side. Sometimes Anais feels that Kaea protects her just as much as she protects Kaea.

[← index](../README.md)

## Special Skill

### Rainbow Rain — Special Skill

id `50075201` · JP 虹の雨 · internal (CN) 彩虹之雨 · element Water Attribute

*Special Skill*  
Summons a field that increases DEF and Healing Received for allies inside.

> Summons a field for 10s. Increases the DEF of allies inside by {0}, plus {1} for every 100 base DEF this Kibo has, up to {2}. Also grants allies inside "Healing Received Up (S)", increasing Healing Received by {3}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 3.6%\|1.8%\|18%\|4% | 280 | 0 | 0 |
| 2 | 3.6%\|2.3%\|21.6%\|4% | 280 | 0 | 0 |
| 3 | 3.6%\|2.9%\|27%\|4% | 280 | 0 | 0 |
| 4 | 3.6%\|3.6%\|32.4%\|4% | 280 | 0 | 0 |
| 5 | 3.6%\|4.1%\|36%\|4% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 30 s · SP 100/100 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 30 s · SP cost: 100 · Kibo SP max: 100 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500752006` | `1#29250\|2#2700\|7#10000\|8#360` |  |  |  |  |
| `500752008` | `1#18000\|2#1800\|7#10000\|8#360` | `1#22500\|2#2160\|7#10000\|8#360` | `1#29250\|2#2700\|7#10000\|8#360` | `1#36000\|2#3240\|7#10000\|8#360` | `1#40500\|2#3600\|7#10000\|8#360` |

## Skills

### Water Shot Launch — Skill

id `502013` · JP 水弾発射 · internal (CN) 弹射水弹 · element Water Attribute

*Skill*  
Fires a large bouncing Water Orb at enemies. It splashes and rebounds on hitting the ground, dealing Water DMG.

> Fires 1 large bouncing water ball at enemies, dealing {0} of ATK as Water DMG. Every time it hits the ground, it splashes and bounces, dealing {1} of ATK as Water DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17%\|68.2%\|0% | 80 | 0 | 0 |
| 2 | 20.4%\|81.8%\|0% | 80 | 0 | 0 |
| 3 | 25.6%\|102.3%\|0% | 80 | 0 | 0 |
| 4 | 30.7%\|122.7%\|0% | 80 | 0 | 0 |
| 5 | 34.1%\|136.3%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 4 s / base 17 s / Kibo Arena 25.5 s / mounted 17 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 17 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50201301` | `1#1700\|2#0\|3#0\|7#10000` | `1#2040\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50201302` | `1#6820\|2#0\|3#0\|7#10000` | `1#8180\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` | `1#12270\|2#0\|3#0\|7#10000` | `1#13630\|2#0\|3#0\|7#10000` |

### Healing Bubble — Skill

id `502112` · JP 治癒バブル · internal (CN) 治愈泡泡 · element Water Attribute

*Skill*  
Fires healing bubbles at allies, restoring their HP.

> Fires 1 Healing Bubble at an ally, restoring HP equal to {0} of this Kibo's Max HP.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 2.1%\|0%\|0% | 45 | 0 | 0 |
| 2 | 2.5%\|0%\|0% | 45 | 0 | 0 |
| 3 | 3.2%\|0%\|0% | 45 | 0 | 0 |
| 4 | 3.8%\|0%\|0% | 45 | 0 | 0 |
| 5 | 4.2%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 10 s / Kibo Arena 15 s / mounted 10 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 10 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 2 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50211201` | `1#210\|2#0\|3#0\|7#10000` | `1#250\|2#0\|3#0\|7#10000` | `1#320\|2#0\|3#0\|7#10000` | `1#380\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Kaea's Charge — Co-op Attack

id `50075203` · JP カエアの突進 · internal (CN) 盖娅冲撞 · element Water Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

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
| `500752001` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Mounted Skill

### Blessing of Tidal Rain — Mounted Skill

id `50075205` · JP 潮雨の祝福 · internal (CN) 盖娅-坐骑技能 · element Water Attribute

*Mounted Skill*  
Dismounts on activation and flies up into the sky to rain down a blessing. Increases DEF by {0} and Healing Received by {1} for allies in the area. Adds {2} to the bonuses for every 1000 base Max HP this Kibo has, up to {3}, for 10s.

> Dismounts on activation and flies up into the sky to rain down a blessing. Increases DEF by **3.6%** and Healing Received by **3.6%** for allies in the area. Adds **0.7%** to the bonuses for every 1000 base Max HP this Kibo has, up to **27%**, for 10s.

**Cooldown: Kibo 8 s / base 30 s / Kibo Arena 3 s / mounted 30 s · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 8 · Kibo CD (default): 8 s · CD: 30 s · Kibo vs. CD: 3 s · mount CD: 30 s · Kibo SP max: 100 · target type: 2 · lock range: 20.0 · skill tag: 14 · pet logic tag: 502 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500752016` | `1#669\|2#2700\|7#10000\|8#360` |
| `500752017` | `1#669\|2#2700\|7#10000\|8#360` |

## Helper skills

### 盖娅-宠物大招瞬移 — Blink (helper)

id `50075202` · internal (CN) 盖娅-宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### Water - Puzzle Skill — World skill: Attack

id `502101` · JP 水 - 謎解きスキル · internal (CN) 水-解密技能 · element Water Attribute

*Skill*  
Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown: Kibo 2.25 s / base 4.5 s / Kibo Arena 4.5 s / mounted 4.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.25 s · CD: 4.5 s · Kibo vs. CD: 4.5 s · mount CD: 4.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006915193865472 — World skill: Mining

id `700102` · JP 3006915193865472 · internal (CN) 关卡-沟通-水

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 3007344690595072 — World skill: Swift Step

id `700202` · JP 3007344690595072 · internal (CN) 关卡-开心-水

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 3007774187324672 — slot 506

id `700302` · JP 3007774187324672 · internal (CN) 关卡-伤心-水

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 106 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Water Shot — Skill

id `5020012` · JP 水弾 · internal (CN) 水弹 · element Water Attribute

*Skill*  
Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal (CN) 水爆弹 · element Water Attribute

*Skill*  
Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 5 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 5 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Rainbow Rain — Arena Special

id `50075204` · JP 虹の雨 · internal (CN) 彩虹之雨 · element Water Attribute

*Special Skill*  
Summons a field that increases DEF and Healing Received for allied Kibo inside. Also deals Water DMG to enemies in the field.

> Summons a field that lasts 10s. Increases DEF of allied Kibo inside by 20% for 10s, and their Healing Received by 15% for 10s. Also deals up to 380% of ATK as Water DMG to enemies in the field.

**Cooldown: base 24 s / Kibo Arena 12 s / mounted 12 s · SP 100/560 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 12 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500752010` | `1#1500\|2#0\|7#10000` |
| `500752011` | `1#2000\|2#0\|7#10000` |
| `500752018` | `1#3800\|2#0\|7#10000` |

## Traits

### Water Spray — Trait (fixed)

id `5101308` · JP 飛び散る水しぶき · internal (CN) 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510130802` | `1#290\|2#0` |

[trait page / other Kibo with it](../traits/Water_Spray.md)

### Trait — Arena Trait (fixed)

id `51020752` · JP 特性 · internal (CN) 治愈云朵

*Trait*  
When dealing DMG, has a chance to restore HP to allied Kibo on the field. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> When dealing DMG, has a 30% chance to heal each on-field allied Kibo for 1% of its Max HP. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510752002` | `1#100\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020752.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Enterprising I](../factors/Enterprising_I.md) (`533016`)
- Recommended: [Enterprising II](../factors/Enterprising_II.md) (`533017`)
- Recommended: [Enterprising III](../factors/Enterprising_III.md) (`533018`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
