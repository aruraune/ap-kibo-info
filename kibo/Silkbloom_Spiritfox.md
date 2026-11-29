# Silkbloom Spiritfox

JP 綺華の霊狐 · pet id `500610` · unit `220476` · element Fire Attribute, Wind · tier (petrare) 6 · race Unique, Beast · role Support

> As Silkbloom Spiritfox grows, it becomes more supple and graceful. A thicker coat, 3 tails, and an even brighter shade of crimson are all signs of its growing power. Around the Bluebloom Kits that look up to it, Silkbloom Spiritfox acts mature, composed, and elegant. As soon as the kits are out of sight, its mischievous side comes out. It may have shed its youthful innocence, but it hasn't entirely grown up.

[← index](../README.md)

## Special Skill

### Silkbloom Bondfire — Special Skill

id `50061001` · JP 綺芳縁火 · internal (CN) 绮芳缘火 · element Fire Attribute

*Special Skill*  
Gathers flames and attacks enemies for Fire DMG. Grants all allies "Bond" and 1 Fire Mark. "Bond": Increases Fire DMG dealt. "Interwoven Bonds": Gained when "Bond" reaches 9 stacks. Further increases Fire DMG dealt.

> Gathers 3 flames to attack enemies, dealing {0} of ATK as Fire DMG per 1 flame to enemies hit. Grants all allies 1 Fire Mark and 3 stacks of "Bond". If "Interwoven Bonds" is already active, fires 2 additional spirit fox flames and 1 enhanced spirit fox flame, dealing {1} of base ATK as Fire DMG per 1 flame to enemies in the area. "Bond": Increases Fire DMG dealt by {2} per 1 stack, plus {3} for every 100 base EX Power of the inflicting Kibo, up to {4}, for 16s. "Interwoven Bonds": Gained at 9 stacks of "Bond". Increases Fire DMG dealt by an additional {5}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 278.3%\|579.9%\|0.3%\|0.2%\|3%\|5% | 265 | 0 | 0 |
| 2 | 334%\|695.9%\|0.3%\|0.2%\|3%\|5% | 265 | 0 | 0 |
| 3 | 417.5%\|869.8%\|0.3%\|0.2%\|3%\|5% | 265 | 0 | 0 |
| 4 | 501%\|1043.8%\|0.3%\|0.2%\|3%\|5% | 265 | 0 | 0 |
| 5 | 556.7%\|1159.8%\|0.3%\|0.2%\|3%\|5% | 265 | 0 | 0 |

**Cooldown: Kibo 8 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500610002` | `1#27830\|2#0\|7#10000` | `1#33400\|2#0\|7#10000` | `1#41750\|2#0\|7#10000` | `1#50100\|2#0\|7#10000` | `1#55670\|2#0\|7#10000` |
| `500610003` | `1#57990\|2#0\|7#10000` | `1#69590\|2#0\|7#10000` | `1#86980\|2#0\|7#10000` | `1#104380\|2#0\|7#10000` | `1#115980\|2#0\|7#10000` |

## Skills

### Homing Fireball — Skill

id `501004` · JP 追尾する火球 · internal (CN) 追踪火球 · element Fire Attribute

*Skill*  
Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21.9%\|0%\|0% | 15 | 0 | 0 |
| 2 | 26.1%\|0%\|0% | 15 | 0 | 0 |
| 3 | 32.7%\|0%\|0% | 15 | 0 | 0 |
| 4 | 39.3%\|0%\|0% | 15 | 0 | 0 |
| 5 | 43.8%\|0%\|0% | 15 | 0 | 0 |

**Cooldown: Kibo 4 s / base 4 s / Kibo Arena 6 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 4 s · Kibo vs. CD: 6 s · mount CD: 4 s · self CD: 3 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50100403` | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |
| `50701315` | `1#1940\|2#0\|3#0\|7#10000` | `1#2330\|2#0\|3#0\|7#10000` | `1#2910\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` | `1#3880\|2#0\|3#0\|7#10000` |

### Spiral Wind Cannon — Skill

id `504082` · JP 螺旋風砲 · internal (CN) 螺旋风炮 · element Wind

*Skill*  
Fires 1 shot from a Spiral Wind Cannon, dealing Wind DMG to each enemy in its path.

> Fires 1 spiraling wind blast forward, dealing {0} of ATK as Wind DMG per 1 hit to each enemy in its path.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17.5%\|0%\|0% | 45 | 0 | 0 |
| 2 | 21%\|0%\|0% | 45 | 0 | 0 |
| 3 | 26.2%\|0%\|0% | 45 | 0 | 0 |
| 4 | 31.5%\|0%\|0% | 45 | 0 | 0 |
| 5 | 35%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 10 s / Kibo Arena 15 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 10 s · Kibo vs. CD: 15 s · mount CD: 5 s · self CD: 10 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50408201` | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Silkbloom Spiritfox's Strike — Co-op Attack

id `50061004` · JP 綺華の霊狐の打撃 · internal (CN) 灵狐击打 · element Fire Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500610001` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50061003` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2152212406994176 — World skill: Attack

id `501101` · JP 2152212406994176 · internal (CN) 火-解密技能 · element Fire Attribute

*Skill*  
Fire Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006910898898176 — World skill: Mining

id `700101` · JP 3006910898898176 · internal (CN) 关卡-沟通-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3007340395627776 — World skill: Swift Step

id `700201` · JP 3007340395627776 · internal (CN) 关卡-开心-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3007769892357376 — slot 506

id `700301` · JP 3007769892357376 · internal (CN) 关卡-伤心-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 2165097308882176 — slot 507

id `504101` · JP 2165097308882176 · internal (CN) 风-解密技能 · element Wind

*Skill*  
Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3006919488832768 — slot 508

id `700103` · JP 3006919488832768 · internal (CN) 关卡-沟通-风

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

### Fireball — Skill

id `5010012` · JP ファイアボール · internal (CN) 火球 · element Fire Attribute

*Skill*  
Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Wind Blade — Skill

id `5040013` · JP 風刃 · internal (CN) 风刃 · element Wind

*Skill*  
Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Silkbloom Bondfire — Arena Special

id `50061005` · JP 綺芳縁火 · internal (CN) 绮芳缘火 · element Fire Attribute

*Special Skill*  
Gathers flames and deals Fire DMG to enemies. While "Interwoven Bonds" is active, also fires spiritfox flames for Fire DMG. "Interwoven Bonds": Further increases Fire DMG dealt.

> Gathers 3 spirit fox flames to attack enemies, dealing up to 180% of ATK as Fire DMG. While "Gathered Bonds" is active, fires 2 additional spirit fox flames and 1 enhanced spirit fox flame, dealing up to 211% of ATK as Fire DMG. "Gathered Bonds": The bearer deals an additional 20% Fire DMG.

**Cooldown: base 24 s / mounted 12 s · SP 100/460**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500610004` | `1#6000\|2#0\|7#10000` |
| `500610007` | `1#9100\|2#0\|7#10000` |

## Traits

### Interwoven Bonds — Trait (fixed)

id `520189` · JP 繋がる縁 · internal (CN) 缘聚

Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

> Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

**Cooldown: — (passive) · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Interwoven_Bonds_520189.md)

### Trait — Arena Trait (fixed)

id `51020610` · JP 特性 · internal (CN) 结缘

*Trait*  
Each use of a Kibo Special Skill grants "Bond" to allied Kibo. Can stack. "Bond": Increases Fire DMG dealt. At 9 stacks, grants "Interwoven Bonds". "Interwoven Bonds": Further increases Fire DMG dealt.

> Each use of a Kibo Special Skill grants allied Kibo 3 stacks of "Bond". "Bond": Increases Fire DMG dealt by **3%** per 1 stack. Lasts 16s, max 9 stacks. At 9 stacks, also gains "Interwoven Bonds" for 16s. "Interwoven Bonds": Increases Fire DMG dealt by an additional **20%**.

**Cooldown: — (passive) · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_51020610.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Blazing Sun](../factors/Blazing_Sun.md) (`536020`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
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
