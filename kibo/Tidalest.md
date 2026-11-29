# Tidalest

JP タイダレスト · id `500004` · element Water Attribute · tier 1 · race Fantasy, Elemental · role Healing

Variant name: Variant Tidalest

> Tidalest could be called the embodiment of the will of water. Though it has gained immense power, it remains gentle and easygoing and prefers peaceful surroundings.

[← index](../README.md) · [Kibo Arena version](../arena/Tidalest.md)

## Special Skill

### Tidal Ripple — Special Skill

id `50000404` · JP 潮汐の波紋 · internal 潮汐涟漪 · element Water Attribute

Restores HP to all allies. Water allies gain increased Healing Received. Grants all allies 1 Water Mark.

> Sends out 1 ripple, restoring HP to all allies equal to {0} of this Kibo's Max HP. Also restores {1} of its own Max HP every 2s for 10s. Grants Water allies "Healing Received Up (S)", increasing Healing Received by {2} for 16s. Also grants all allies 1 Water Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 3.4% | 0.7% | 4% |
| 2 | 4.1% | 0.8% | 4% |
| 3 | 5.1% | 1% | 4% |
| 4 | 6.1% | 1.2% | 4% |
| 5 | 6.8% | 1.4% | 4% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500004023` **Damage** — 涌泉激荡-恢复 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*340)/10000` | `1#340\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.MAXHP[0]*410)/10000` | `1#410\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.MAXHP[0]*510)/10000` | `1#510\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.MAXHP[0]*610)/10000` | `1#610\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.MAXHP[0]*680)/10000` | `1#680\|2#0\|7#10000` |

- `500004024` **Shield** — 护盾 (5%最大生命值) · combineType Cover, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(target.MAXHP[0]*230)/10000` | `1#230\|2#10000\|7#10000` |
  | 2 | 10 s | `(target.MAXHP[0]*260)/10000` | `1#260\|2#10000\|7#10000` |
  | 3 | 10 s | `(target.MAXHP[0]*300)/10000` | `1#300\|2#10000\|7#10000` |
  | 4 | 10 s | `(target.MAXHP[0]*340)/10000` | `1#340\|2#10000\|7#10000` |
  | 5 | 10 s | `(target.MAXHP[0]*380)/10000` | `1#380\|2#10000\|7#10000` |

- `500004025` **Damage** — 涌泉激荡-持续恢复 (5%最大生命值) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*70)/10000` | `1#70\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.MAXHP[0]*80)/10000` | `1#80\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.MAXHP[0]*100)/10000` | `1#100\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.MAXHP[0]*120)/10000` | `1#120\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.MAXHP[0]*140)/10000` | `1#140\|2#0\|7#10000` |

## Skills

### Bubble Volley — Skill

id `502162` · JP 連発バブル · internal 连射水泡 · element Water Attribute

Fires several small bubbles at enemies, dealing Water DMG and reducing ATK.

> Fires 6 small bubbles that drift slowly toward the enemy, dealing {0} of ATK as Water DMG per 1 bubble. Inflicts "ATK Down (S)" on enemies, reducing their ATK by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.3% | 2.5% | 0% |
| 2 | 6.4% | 2.5% | 0% |
| 3 | 8% | 2.5% | 0% |
| 4 | 9.6% | 2.5% | 0% |
| 5 | 10.6% | 2.5% | 0% |

**Cooldown in battle:** 6 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50216201` **Damage** — 【正式】水泡浮游炮L1-泡泡伤害 (17%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(530*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#530\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(640*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#640\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(800*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#800\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(960*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#960\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1060*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1060\|2#0\|3#0\|7#10000` |

### Water Shot Jet — Skill

id `502152` · JP 水弾噴射 · internal 水弹速射 · element Water Attribute

Rapidly fires Water Orbs at enemies, dealing Water DMG.

> Rapidly fires 6 Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 8.7% | 0% | 0% |
| 2 | 10.5% | 0% | 0% |
| 3 | 13.1% | 0% | 0% |
| 4 | 15.7% | 0% | 0% |
| 5 | 17.5% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50215201` **Damage** — 【正式】水弹浮游炮L2-水弹伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(870*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#870\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(1050*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1050\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1310\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1570*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1570\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1750*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1750\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Tidalest's Water Orb — Co-op Attack

id `50000417` · JP タイダレストの水球 · internal 汐灵水球 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires 1 water ball at enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500004030` **Damage** — 苍波灵偶合击技能 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0\|7#10000` |

## World / fixed-slot skills

### Water - Puzzle Skill — world skill: Attack

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

id `700302`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50000403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Self-Cleansing — Trait

id `5101404` · JP 自浄 · internal 自清洁

Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

> Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510140401` **rigger** — 流体生物 (每20秒，移除自身及搭档1个负面效果。) · maxCount -1, combineType Cover, elementType TriggerElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | -0.001 s |  | `1#0\|2#0` |

[other Kibo with this trait](../traits/Self-Cleansing.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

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
