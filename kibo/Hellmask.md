# Hellmask

JP 獄鬼面 · pet id `500321` · unit `220324` · element Dark, Fire Attribute · tier (petrare) 5 · race Fantasy, Spirit · role One Hit

> Hellmask is cantankerous and hates being approached. It attacks intruders in its territory without hesitation. Its huge, eerie frame is imposing and full of explosive power. Some of its Will-o'-the-Wisps have turned into arms, and the chains entwined around it seem to bind a part of its raging emotions.

[← index](../README.md)

## Special Skill

### Hellfire Flash — Special Skill

id `50032101` · JP 獄炎一閃 · internal (CN) 狱火一闪 · element Dark

*Special Skill*  
Attacks nearby enemies, dealing Dark DMG and increasing Dark Break Efficiency against them.

> Releases a burst of energy around self and slashes enemies for up to {0} of ATK as Dark DMG. Then detonates nearby flames for up to {1} of ATK as Dark DMG. Inflicts "Dark Break Efficiency Up (M)" on enemies hit, increasing Dark Break Efficiency Taken by {2} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 732%\|1098.1%\|25% | 350 | 0 | 0 |
| 2 | 878.4%\|1317.7%\|25% | 350 | 0 | 0 |
| 3 | 1098%\|1647.1%\|25% | 350 | 0 | 0 |
| 4 | 1317.8%\|1976.9%\|25% | 350 | 0 | 0 |
| 5 | 1464.2%\|2196.5%\|25% | 350 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500321001` | `1#12200\|2#0` | `1#14640\|2#0` | `1#18300\|2#0` | `1#21960\|2#0` | `1#24400\|2#0` |
| `500321002` | `1#18300\|2#0` | `1#21960\|2#0` | `1#27450\|2#0` | `1#32950\|2#0` | `1#36610\|2#0` |
| `500321004` | `1#18300\|2#0` | `1#21960\|2#0` | `1#27450\|2#0` | `1#32950\|2#0` | `1#36610\|2#0` |
| `500321005` | `1#18300\|2#0` | `1#21960\|2#0` | `1#27450\|2#0` | `1#32950\|2#0` | `1#36610\|2#0` |
| `500321007` | `1#36610\|2#0` | `1#43930\|2#0` | `1#54910\|2#0` | `1#65890\|2#0` | `1#73210\|2#0` |
| `500321010` | `1#2500\|2#0` | `1#2500\|2#0` | `1#2500\|2#0` | `1#2500\|2#0` | `1#2500\|2#0` |

## Skills

### Ghostfire Explosion — Skill

id `509019` · JP 幽火爆発 · internal (CN) 鬼火爆裂 · element Dark

*Skill*  
Detonates dark ghostfire around itself, dealing Dark DMG to enemies. Then fires a barrage of ghostfire orbs for Dark DMG and inflicts "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Detonates dark Ghostfire around itself, dealing {0} of ATK as Dark DMG to enemies in the area. Then fires a barrage of Ghostfire Orbs at enemies. On hit, they deal {1} of ATK as Dark DMG per 1 orb and inflict "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {2} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {3} of the inflicter's ATK as Dark DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 8.5%\|3.6%\|3.6%\|12.8% | 75 | 0 | 0 |
| 2 | 10.2%\|4.3%\|4.3%\|15.3% | 75 | 0 | 0 |
| 3 | 12.8%\|5.3%\|5.3%\|19.2% | 75 | 0 | 0 |
| 4 | 15.3%\|6.4%\|6.4%\|23% | 75 | 0 | 0 |
| 5 | 17%\|7.1%\|7.1%\|25.6% | 75 | 0 | 0 |

**Cooldown: Kibo 4 s / base 16 s / Kibo Arena 24 s / mounted 8 s · GCD 2 s · Duration (text): 1 s, 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 16 s · Kibo vs. CD: 24 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50901902` | `1#360\|2#0\|3#0\|7#10000` | `1#430\|2#0\|3#0\|7#10000` | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` |
| `509001901` | `1#850\|2#0\|3#0\|7#10000` | `1#1020\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` |
| `509002158` | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1920\|2#0\|3#0\|7#10000` | `1#2300\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` |
| `509002159` | `1#360\|2#0\|3#0\|7#10000` | `1#430\|2#0\|3#0\|7#10000` | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` |

### Dark Bouncer — Skill

id `509096` · JP ダークバウンサー · element Dark

*Skill*  
Charges briefly and fires 1 Dark Bouncer forward, dealing Dark DMG to enemies hit.

> Charges briefly, then fires 1 Dark Bouncer ahead. It bounces after landing and deals {0} of ATK as Dark DMG each time it hits an enemy.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0% | 35 | 0 | 0 |
| 2 | 62.9%\|0% | 35 | 0 | 0 |
| 3 | 78.7%\|0% | 35 | 0 | 0 |
| 4 | 94.4%\|0% | 35 | 0 | 0 |
| 5 | 104.9%\|0% | 35 | 0 | 0 |

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50909601` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

## Co-op Attack

### The Claw of the Hellmask — Co-op Attack

id `50032103` · JP 獄鬼面の爪 · internal (CN) 狱鬼爪 · element Dark

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
| `500321006` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50032102` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2186572145362176 — World skill: Attack

id `509101` · JP 2186572145362176 · internal (CN) 暗-解密技能 · element Dark

*Skill*  
**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.01 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.01 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006945258636544 — World skill: Mining

id `700109` · JP 3006945258636544 · internal (CN) 关卡-沟通-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007374755366144 — World skill: Swift Step

id `700209` · JP 3007374755366144 · internal (CN) 关卡-开心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007804252095744 — slot 506

id `700309` · JP 3007804252095744 · internal (CN) 关卡-伤心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 2152212406994176 — slot 507

id `501101` · JP 2152212406994176 · internal (CN) 火-解密技能 · element Fire Attribute

*Skill*  
Fire Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3006910898898176 — slot 508

id `700101` · JP 3006910898898176 · internal (CN) 关卡-沟通-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Dark Star — Skill

id `5090012` · JP 暗星 · internal (CN) 暗星 · element Dark

*Skill*  
Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal (CN) 爆裂火球 · element Fire Attribute

*Skill*  
Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Hellfire Flash — Arena Special

id `50032104` · JP 獄炎一閃 · internal (CN) 【擂台】狱火一闪 · element Dark

*Special Skill*  
Releases a burst of energy around itself, then dashes forward and slashes enemies, dealing Dark DMG and increasing the Dark DMG they take. Deals heavy additional Dark DMG to enemies with at least 10 stacks of "Corrosion". "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> Detonates energy around self, dashes forward, and slashes enemies for up to 341% of ATK as Dark DMG. Finishes by detonating nearby flames for up to 121% of ATK as Dark DMG and increasing enemy Dark DMG Taken by 20% for 16s. On hit, if the enemy has at least 10 stacks of "Corrosion", removes all "Corrosion" stacks and deals DMG equal to 25% of the target's Max HP. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown: base 24 s / mounted 12 s · SP 100/470 · Duration (text): 10 s, 16 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 470 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500321011` | `1#12100\|2#0\|7#10000` |
| `500321012` | `1#6800\|2#0\|7#10000` |
| `500321013` | `1#6200\|2#0\|7#10000` |
| `500321014` | `1#2000\|2#0\|7#10000` |
| `500321015` | `1#12100\|2#0\|7#10000` |
| `500321016` | `1#-2000\|2#0\|7#10000` |
| `500321019` | `1#2500\|2#0\|7#10000` |
| `500321020` | `1#8400\|2#0\|7#10000` |

## Traits

### Darkflame Erosion — Trait (fixed)

id `5101609` · JP 闇炎の侵蝕 · internal (CN) 暗焰侵蚀

Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

> Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510160902` | `1#50\|2#0` |
| `510160903` | `1#-40\|2#0` |
| `510160904` | `1#-40\|2#0` |

[trait page / other Kibo with it](../traits/Darkflame_Erosion.md)

### Ghost Blade — 102 (fixed)

id `5101616` · JP 幽剣 · internal (CN) 幽剑

Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

> Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510161602` | `1#220` |

[trait page / other Kibo with it](../traits/Ghost_Blade.md)

### Trait — Arena Trait (fixed)

id `510200639` · JP 特性 · internal (CN) 薄金鬼特性

*Trait*  
When an attack hits an enemy, has a chance to inflict "Corrosion". Continuously restores this Kibo's Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> On hit, has a 30% chance to inflict 1 stack of "Corrosion" on enemies. While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_510200639.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
