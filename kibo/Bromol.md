# Bromol

JP ブローモル · pet id `500137` · unit `220457` · element Earth · tier (petrare) 4 · race Unique, Beast · role One Hit

> Bromol's movements are relatively quick among the same-sized Kibo. Once in combat mode, he fires rapid charges repeatedly in quick succession to break down defenses and closes before the opponent regains their position. It also has excellent loading capacity, reducing the burden on companions by taking on luggage. However, in unexpected situations, it prioritizes protecting companions over carrying luggage.

[← index](../README.md)

## Special Skill

### Armored Charge — Special Skill

id `50013701` · JP 装甲の突撃 · internal (CN) 护甲冲锋 · element Earth

*Special Skill*  
Increases this Kibo's Break Efficiency and attacks enemies, dealing Earth DMG. On hit, grants all allies 1 Earth Mark and can attack again.

> Lets out a short roar to gain "Break Efficiency Up (L)", increasing own Break Efficiency by {0} for 16s. Then rams enemies for up to {1} of ATK as Earth DMG. On hit, grants all allies 1 Earth Mark and rams again, dealing up to {2} of ATK as Earth DMG to enemies ahead.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 25%\|232.1%\|541.4% | 280 | 0 | 0 |
| 2 | 25%\|278.5%\|649.7% | 280 | 0 | 0 |
| 3 | 25%\|347.9%\|811.9% | 280 | 0 | 0 |
| 4 | 25%\|417.6%\|974.4% | 280 | 0 | 0 |
| 5 | 25%\|464%\|1082.7% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500137000` | `1#160\|2#0\|7#10000` | `1#190\|2#0\|7#10000` | `1#220\|2#0\|7#10000` | `1#240\|2#0\|7#10000` | `1#270\|2#0\|7#10000` |
| `500137001` | `1#7730\|2#0\|7#10000` | `1#9280\|2#0\|7#10000` | `1#11600\|2#0\|7#10000` | `1#13920\|2#0\|7#10000` | `1#15470\|2#0\|7#10000` |
| `500137005` | `1#5160\|2#0\|7#10000` | `1#6190\|2#0\|7#10000` | `1#7730\|2#0\|7#10000` | `1#9280\|2#0\|7#10000` | `1#10310\|2#0\|7#10000` |
| `500137006` | `1#5160\|2#0\|7#10000` | `1#6190\|2#0\|7#10000` | `1#7730\|2#0\|7#10000` | `1#9280\|2#0\|7#10000` | `1#10310\|2#0\|7#10000` |
| `500137007` | `1#7730\|2#0\|7#10000` | `1#9280\|2#0\|7#10000` | `1#11600\|2#0\|7#10000` | `1#13920\|2#0\|7#10000` | `1#15470\|2#0\|7#10000` |
| `500137009` | `1#5160\|2#0\|7#10000` | `1#6190\|2#0\|7#10000` | `1#7730\|2#0\|7#10000` | `1#9280\|2#0\|7#10000` | `1#10310\|2#0\|7#10000` |
| `500137010` | `1#15470\|2#0\|7#10000` | `1#18560\|2#0\|7#10000` | `1#23200\|2#0\|7#10000` | `1#27840\|2#0\|7#10000` | `1#30930\|2#0\|7#10000` |
| `500137013` | `1#7730\|2#0\|7#10000` | `1#9280\|2#0\|7#10000` | `1#11600\|2#0\|7#10000` | `1#13920\|2#0\|7#10000` | `1#15470\|2#0\|7#10000` |
| `500137038` | `1#3500\|2#0\|7#10000` | `1#4200\|2#0\|7#10000` | `1#5250\|2#0\|7#10000` | `1#6300\|2#0\|7#10000` | `1#7000\|2#0\|7#10000` |

## Skills

### Earthsplit Spike — Skill

id `506006` · JP 地裂の岩突 · internal (CN) 裂地岩突 · element Earth

*Skill*  
Raises rocks from the ground, dealing Earth DMG to enemies in a rectangular area ahead.

> Shakes the ground to raise rocks, dealing {0} of ATK as Earth DMG to enemies in a rectangular area ahead.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 174.8%\|0%\|0% | 115 | 0 | 0 |
| 2 | 209.8%\|0%\|0% | 115 | 0 | 0 |
| 3 | 262.2%\|0%\|0% | 115 | 0 | 0 |
| 4 | 314.7%\|0%\|0% | 115 | 0 | 0 |
| 5 | 349.6%\|0%\|0% | 115 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 8 s / Kibo Arena 12 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 8 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701362` | `1#17480\|2#0\|3#0\|7#10000` | `1#20980\|2#0\|3#0\|7#10000` | `1#26220\|2#0\|3#0\|7#10000` | `1#31470\|2#0\|3#0\|7#10000` | `1#34960\|2#0\|3#0\|7#10000` |

### Lock Roll — Skill

id `506004` · JP ロックロール · internal (CN) 岩石滚撞 · element Earth

*Skill*  
Rolls forward and rams enemies, dealing Earth DMG in the area.

> Rolls forward and rams enemies, dealing {0} of ATK as Earth DMG to enemies ahead.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 39.3%\|0%\|0% | 40 | 0 | 0 |
| 2 | 47.2%\|0%\|0% | 40 | 0 | 0 |
| 3 | 59%\|0%\|0% | 40 | 0 | 0 |
| 4 | 70.8%\|0%\|0% | 40 | 0 | 0 |
| 5 | 78.7%\|0%\|0% | 40 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701360` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Bromol's body hit — Co-op Attack

id `50013703` · JP ブローモルの体当たり · internal (CN) 磐甲撞击 · element Earth

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Earth DMG and heavy damage to their Posture Gauge.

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
| `500137004` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 磐甲兽—瞬移 — Blink (helper)

id `50013702` · internal (CN) 磐甲兽—瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2174073790530816 — World skill: Attack

id `506191` · JP 2174073790530816 · internal (CN) 地-解密技能 · element Earth

*Skill*  
Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006923783800064 — World skill: Mining

id `700104` · JP 3006923783800064 · internal (CN) 关卡-沟通-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3007353280529664 — World skill: Swift Step

id `700204` · JP 3007353280529664 · internal (CN) 关卡-开心-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 3007782777259264 — slot 506

id `700304` · JP 3007782777259264 · internal (CN) 关卡-伤心-地

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 103 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Rock Spike — Skill

id `5060011` · JP 岩錐 · internal (CN) 岩锥 · element Earth

*Skill*  
Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `506001101` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` |

### Stone Throw — Skill

id `5060012` · JP 投石 · internal (CN) 投石 · element Earth

*Skill*  
Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Armored Charge — Arena Special

id `50013708` · JP 装甲の突撃 · internal (CN) 护甲冲锋 · element Earth

*Special Skill*  
Lets out a short roar, shielding nearby allied Kibo and Taunting nearby enemies. Then charges the target, stopping on hit and dealing Earth DMG to enemies in the area.

> Lets out a short bark, giving nearby allied Kibo a shield equal to 5% of this Kibo's Max HP for 10s. Also Taunts nearby enemies for 6s. Then charges at the target, stopping on contact and dealing Earth DMG equal to 215% of ATK to enemies in range.

**Cooldown: base 24 s / mounted 12 s · SP 100/600 · Duration (text): 6 s, 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 600 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500137019` | `1#500\|2#0\|7#10000` |
| `500137023` | `1#8600\|2#0\|7#10000` |
| `500137024` | `1#12900\|2#0\|7#10000` |
| `500137025` | `1#4333\|2#0\|7#10000` |

## Traits

### Bedrock Armor — Trait (fixed)

id `5101309` · JP 磐岩の装甲 · internal (CN) 磐岩护甲

Increases Earth allies' ATK by 30% of this Kibo's base DEF.

> Increases Earth allies' ATK by 30% of this Kibo's base DEF.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510130901` | `1#3000\|2#0` |

[trait page / other Kibo with it](../traits/Bedrock_Armor.md)

### Trait — Arena Trait (fixed)

id `51020137` · JP 特性 · internal (CN) 威慑

*Trait*  
After using a Kibo Special Skill, reduces this Kibo's DMG Taken.

> After using a Kibo Special Skill, reduces own DMG Taken by 40% for 5s.

**Cooldown: — (passive) · Duration (text): 5 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510201372` | `1#10\|2#0\|7#10000` |
| `510201374` | `1#4000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020137.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Steady I](../factors/Steady_I.md) (`532062`)
- Innate factor pool: [Steady II](../factors/Steady_II.md) (`532063`)
- Innate factor pool: [Steady III](../factors/Steady_III.md) (`532064`)
- Innate factor pool: [Proactive I](../factors/Proactive_I.md) (`532059`)
- Innate factor pool: [Proactive II](../factors/Proactive_II.md) (`532060`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
