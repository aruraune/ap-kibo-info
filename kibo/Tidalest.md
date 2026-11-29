# Tidalest

JP タイダレスト · pet id `500004` · unit `200023` · element Water Attribute · tier (petrare) 1 · race Fantasy, Elemental · role Healing

Variant name: Variant Tidalest

> Tidalest could be called the embodiment of the will of water. Though it has gained immense power, it remains gentle and easygoing and prefers peaceful surroundings.

[← index](../README.md)

## Special Skill

### Tidal Ripple — Special Skill

id `50000404` · JP 潮汐の波紋 · internal (CN) 潮汐涟漪 · element Water Attribute

*Special Skill*  
Restores HP to all allies. Water allies gain increased Healing Received. Grants all allies 1 Water Mark.

> Sends out 1 ripple, restoring HP to all allies equal to {0} of this Kibo's Max HP. Also restores {1} of its own Max HP every 2s for 10s. Grants Water allies "Healing Received Up (S)", increasing Healing Received by {2} for 16s. Also grants all allies 1 Water Mark.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 3.4%\|0.7%\|4% | 280 | 0 | 0 |
| 2 | 4.1%\|0.8%\|4% | 280 | 0 | 0 |
| 3 | 5.1%\|1%\|4% | 280 | 0 | 0 |
| 4 | 6.1%\|1.2%\|4% | 280 | 0 | 0 |
| 5 | 6.8%\|1.4%\|4% | 280 | 0 | 0 |

**Cooldown: base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/120 · Duration (text): 2 s, 10 s, 16 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 120 · Kibo initial SP: 50 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500004023` | `1#340\|2#0\|7#10000` | `1#410\|2#0\|7#10000` | `1#510\|2#0\|7#10000` | `1#610\|2#0\|7#10000` | `1#680\|2#0\|7#10000` |
| `500004024` | `1#230\|2#10000\|7#10000` | `1#260\|2#10000\|7#10000` | `1#300\|2#10000\|7#10000` | `1#340\|2#10000\|7#10000` | `1#380\|2#10000\|7#10000` |
| `500004025` | `1#70\|2#0\|7#10000` | `1#80\|2#0\|7#10000` | `1#100\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#140\|2#0\|7#10000` |

## Skills

### Bubble Volley — Skill

id `502162` · JP 連発バブル · internal (CN) 连射水泡 · element Water Attribute

*Skill*  
Fires several small bubbles at enemies, dealing Water DMG and reducing ATK.

> Fires 6 small bubbles that drift slowly toward the enemy, dealing {0} of ATK as Water DMG per 1 bubble. Inflicts "ATK Down (S)" on enemies, reducing their ATK by {1} for 16s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 5.3%\|2.5%\|0% | 45 | 0 | 0 |
| 2 | 6.4%\|2.5%\|0% | 45 | 0 | 0 |
| 3 | 8%\|2.5%\|0% | 45 | 0 | 0 |
| 4 | 9.6%\|2.5%\|0% | 45 | 0 | 0 |
| 5 | 10.6%\|2.5%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 6 s / Kibo Arena 9 s / mounted 6 s · GCD 2 s · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 6 s · Kibo vs. CD: 9 s · mount CD: 6 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50216201` | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#800\|2#0\|3#0\|7#10000` | `1#960\|2#0\|3#0\|7#10000` | `1#1060\|2#0\|3#0\|7#10000` |

### Water Shot Jet — Skill

id `502152` · JP 水弾噴射 · internal (CN) 水弹速射 · element Water Attribute

*Skill*  
Rapidly fires Water Orbs at enemies, dealing Water DMG.

> Rapidly fires 6 Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 8.7%\|0%\|0% | 45 | 0 | 0 |
| 2 | 10.5%\|0%\|0% | 45 | 0 | 0 |
| 3 | 13.1%\|0%\|0% | 45 | 0 | 0 |
| 4 | 15.7%\|0%\|0% | 45 | 0 | 0 |
| 5 | 17.5%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 4 s / base 1 s / Kibo Arena 1.5 s / mounted 1 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 1 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50215201` | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Tidalest's Water Orb — Co-op Attack

id `50000417` · JP タイダレストの水球 · internal (CN) 汐灵水球 · element Water Attribute

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires 1 water ball at enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500004030` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50000403` · internal (CN) 宠物大招瞬移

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

### Tidal Ripple — Arena Special

id `50000406` · JP 潮汐の波紋 · internal (CN) 潮汐涟漪 · element Water Attribute

*Special Skill*  
Restores HP to allied Kibo on the field, then changes the weather to "Rain". "Rain": Increases Water DMG dealt by all Water Kibo on the field and continuously applies "Damp" to all Kibo. "Damp": A common Water effect. Some Kibo can use it to trigger other powerful effects.

> Creates 1 ripple that heals on-field allied Kibo for 50% of this Kibo's ATK, then restores HP equal to 1% of own Max HP every 2s for 10s. Then resonates with the Star Vessels to change the weather to "Overcast Rain" for 30s. "Overcast Rain": Increases Water DMG dealt by all on-field Water Kibo by 30% and applies "Soaked" to all on-field Kibo every second. "Soaked": A general Water effect. Some Kibo can use it to trigger other powerful effects.

**Cooldown: base 24 s / mounted 12 s · SP 100/560 · Duration (text): 2 s, 10 s, 30 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500004038` | `1#100\|2#0\|7#10000` |
| `500004039` | `1#5000\|2#0\|7#10000` |

## Traits

### Self-Cleansing — Trait (fixed)

id `5101404` · JP 自浄 · internal (CN) 自清洁

Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

> Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

**Cooldown: — (passive) · Duration (text): 20 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510140401` | `1#0\|2#0` |

[trait page / other Kibo with it](../traits/Self-Cleansing.md)

### Trait — Arena Trait (fixed)

id `51020004` · JP 特性 · internal (CN) 治愈水体

*Trait*  
While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field. When near defeat, restores Energy to allied Water Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Water Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Water Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200041` | `1#2000\|2#0\|7#10000` |
| `510200042` | `1#300\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020004.md)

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
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
