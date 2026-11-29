# Great Wolf Ur

JP 大狼ウル · id `501018` · element Ice · tier 5 · race Unique, Beast · role Attack

> The will of the wolf pack came down upon Ur, bringing about a great transformation. Ur grew much larger, with a richer, more magnificent coat. A howl can summon phantoms of fellow wolves to join the fight. When the pack's resonance peaks, their power over ice and snow is strong enough to change the weather. Now Ur runs across the land the ancestors once knew. One heartbeat joins the pack's, and a will carried across the ages has at last taken shape here.

[← index](../README.md) · [Kibo Arena version](../arena/Great_Wolf_Ur_501018.md)

## Special Skill

### Ice Pillar Storm — Special Skill

id `50035601` · JP 氷柱ストーム · internal 冰锥风暴 · element Ice

Fires several Ice Pillars at the target enemy, dealing Ice DMG and inflicting "Freeze". Also increases Ice DMG dealt by this Kibo and partner.

> Grants self and partner "Ice DMG Up (S)", increasing Ice DMG by {0}. Then summons a storm of Ice Pillars in 3 waves, each hitting 9 times and dealing {1} of ATK as Ice DMG per hit. Fires a large Ice Pillar afterward, dealing {2} of ATK as Ice DMG and freezing enemies for 5s. When the Ice Pillar shatters, it deals {3} of ATK as Ice DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 4.5% | 45.2% | 162.9% | 244.3% |
| 2 | 4.5% | 54.3% | 195.5% | 293.2% |
| 3 | 4.5% | 67.9% | 244.3% | 366.5% |
| 4 | 4.5% | 81.4% | 293.2% | 439.8% |
| 5 | 4.5% | 90.5% | 325.8% | 488.6% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500356001` **Damage** — 【正式】狼王乌尔—小子弹伤害 (35%-冰属性-物理) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*4520)/10000` | `1#4520\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*5430)/10000` | `1#5430\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*6790)/10000` | `1#6790\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*8140)/10000` | `1#8140\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*9050)/10000` | `1#9050\|2#0\|7#10000` |

- `500356003` **Damage** — 【正式】狼王乌尔—大子弹伤害 (35%-冰属性-物理) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

- `500356007` **Damage** — 【正式】狼王乌尔—大子弹地面破碎伤害 (35%-冰属性-物理) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*36650)/10000` | `1#36650\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*43980)/10000` | `1#43980\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*48860)/10000` | `1#48860\|2#0\|7#10000` |

## Skills

### Ice Pillar Barrage — Skill

id `503004` · JP 氷柱連射 · internal 冰矛连射 · element Ice

Fires several ice pillars at the target, dealing Ice DMG.

> Fires 14 ice pillars in succession at the target. Each 1 pillar deals {0} of ATK as Ice DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701371` **Damage** — 【正式】冰矛连射-伤害 (17%-冰属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(1750*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1750\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(2100*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2100\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(2620*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2620\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(3150*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3150\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(3500*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3500\|2#0\|3#0\|7#10000` |

### Flash-Freeze Laser — Skill

id `503074` · JP 急速冷凍レーザー · internal 速冻光线 · element Ice

Fires a continuous, long beam at enemies while also launching ice pillars. Both deal Ice DMG on hit.

> Fires a continuous long beam at enemies and launches 5 Ice Pillars during the beam. The beam and Ice Pillars deal up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 157.4% | 0% | 0% |
| 2 | 188.6% | 0% | 0% |
| 3 | 235.3% | 0% | 0% |
| 4 | 282.6% | 0% | 0% |
| 5 | 314.3% | 0% | 0% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50307401` **Damage** — 【正式】超级冰激光-基础伤害 (35%-冰属性) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*1840)/10000` | `1#1840\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*2200)/10000` | `1#2200\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*2750)/10000` | `1#2750\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*3300)/10000` | `1#3300\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*3670)/10000` | `1#3670\|2#0\|3#0\|7#10000` |

- `50307402` **Damage** — 【正式】超级冰激光-浮游炮激光伤害 (15%-冰属性) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(1090*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1090\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(1310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1310\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1630*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1630\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1960*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1960\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(2180*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2180\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Ice Shards — Co-op Attack

id `50035604` · JP 氷の破片 · internal 冰棘碎片 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Summons ice spikes to attack enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500356006` **Damage** — 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) · combineType Cover, combineNumber -1, elementType DamageElement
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

### 50002207 — slot 401

id `50002207`

*No in-game name or description: the game has no player text for this skill.*

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-冰 — world skill: Swift Step

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

id `700306`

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

id `50035603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Rise of the Great Wolf — Trait

id `5101639` · JP 大狼降臨 · internal 狼神降临

Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

> Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510163902` **ChangeProperty** — 狼神降临-触发器效果-攻击提高1%，持续40秒，最多累计6层 · maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 40 s | `100/10000` | `1#100\|2#0` |

- `510163903` **ChangeProperty** — 狼神降临-常态效果 (防御穿透提升30%) · combineType Cover, combineNumber 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0` |

[other Kibo with this trait](../traits/Rise_of_the_Great_Wolf.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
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
- Recommended: [Gentle I](../factors/Gentle_I_533082.md) (`533082`)
- Recommended: [Gentle II](../factors/Gentle_II_533083.md) (`533083`)
- Recommended: [Gentle III](../factors/Gentle_III_533084.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
