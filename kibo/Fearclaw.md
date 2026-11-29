# Fearclaw

JP フィアーク · id `500815` · element Dark, Earth · tier 4 · race Fantasy, Automaton · role Attack

> Fearing light, Fearclaw typically appears in farmland, near mountains of dead grass, or on desolate paths. Fearing light, he only quietly appears after dusk. He hugs a small wooden sword tightly, cherishing it as if it's his only support. Though timid, he follows his innate instincts to protect the quiet night. If someone enters his territory, Fearclaw, he somehow lifts and wields the wooden sword—with little power as an attack, yet desperately trying to distance himself from danger.

[← index](../README.md) · [Kibo Arena version](../arena/Fearclaw.md)

## Special Skill

### Shadow Blade — Special Skill

id `50081501` · JP 暗影の刃 · internal 暗影刀刃 · element Dark, Earth

Attacks repeatedly, dealing Dark DMG to enemies. The final hit deals additional DMG based on the enemy's missing HP. Can spend 1 Dark Mark to deal EX DMG 1 time.

> Hits enemies repeatedly for up to {0} of ATK as Dark DMG. Follows up with the scythe, dealing {1} of ATK as Dark DMG 1 time and {2} of the enemy's missing HP as Dark DMG 1 time. Total DMG cannot exceed {3} of own ATK. Can consume 1 Dark Mark to deal EX DMG 1 time.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 916.4% | 122.2% | 16% | 183.2% |
| 2 | 1099.6% | 146.6% | 20% | 219.9% |
| 3 | 1374.1% | 183.2% | 24% | 274.9% |
| 4 | 1649.1% | 219.9% | 28% | 329.8% |
| 5 | 1832.3% | 244.3% | 32% | 366.5% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500815001` **Damage** — 专属1-终结段-7/7-额外伤害 (MIN(35%,70%*敌方已损失生命)) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 50081601 `F_MIN((self.ATK[0]*B)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*A/10000)`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `F_MIN((self.ATK[0]*18320)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*1600/10000)` | `1#1600\|2#18320` |
  | 2 | none | `10000/10000` | `F_MIN((self.ATK[0]*21990)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*2000/10000)` | `1#2000\|2#21990` |
  | 3 | none | `10000/10000` | `F_MIN((self.ATK[0]*27490)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*2400/10000)` | `1#2400\|2#27490` |
  | 4 | none | `10000/10000` | `F_MIN((self.ATK[0]*32980)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*2800/10000)` | `1#2800\|2#32980` |
  | 5 | none | `10000/10000` | `F_MIN((self.ATK[0]*36650)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*3200/10000)` | `1#3200\|2#36650` |

- `500815002` **Damage** — 专属1-终结段-6/7-基础伤害 (25%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*14660)/10000` | `1#14660\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*18320)/10000` | `1#18320\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*21990)/10000` | `1#21990\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |

- `500815004` **Damage** — 专属1-中间连段-弱-2/7-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*14660)/10000` | `1#14660\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*18320)/10000` | `1#18320\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*21990)/10000` | `1#21990\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |

- `500815005` **Damage** — 专属1-中间连段-强-4/7-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*14660)/10000` | `1#14660\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*18320)/10000` | `1#18320\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*21990)/10000` | `1#21990\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |

- `500815007` **Damage** — 专属1-中间连段-弱-1/7-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*14660)/10000` | `1#14660\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*18320)/10000` | `1#18320\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*21990)/10000` | `1#21990\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |

- `500815008` **Damage** — 专属1-中间连段-弱-3/7-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*14660)/10000` | `1#14660\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*18320)/10000` | `1#18320\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*21990)/10000` | `1#21990\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |

- `500815009` **Damage** — 专属1-中间连段-弱-5/7-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*10180)/10000` | `1#10180\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*15270)/10000` | `1#15270\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*18320)/10000` | `1#18320\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*20360)/10000` | `1#20360\|2#0` |

## Skills

### Shadow Might — Skill

id `509002` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701354` **Damage** — 【正式】暗魂影爆阵-伤害 (35%-暗属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(5240*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5240\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(6290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6290\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(7870*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#7870\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(9440*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#9440\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(10490*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#10490\|2#0\|3#0\|7#10000` |

### Shadow Slash — Skill

id `509003` · JP シャドウスラッシュ · internal 暗影斩 · element Dark

Slashes forward, dealing Dark DMG to enemies ahead.

> Slashes forward, dealing {0} of ATK as Dark DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 2026/10/27 0:00:00 |  |  |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701355` **Damage** — 【正式】暗影斩-伤害 (35%-暗属性-物理) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*3930)/10000` | `1#3930\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*4720)/10000` | `1#4720\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*5900)/10000` | `1#5900\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*7080)/10000` | `1#7080\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*7870)/10000` | `1#7870\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Fearclaw's Slashing — Co-op Attack

id `50081503` · JP フィアークの斬撃 · internal 幽幽斩击 · element Dark, Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500815006` **Damage** — 宠物幽幽稻草人-合击技能（击破break）子弹 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0` |

## World / fixed-slot skills

### 暗-解密技能 — world skill: Attack

id `509101` · element Dark

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-暗 — world skill: Mining

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

id `700309`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-地 — slot 508

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 幽幽稻草人-宠物大招瞬移 — helper (blink)

id `50081502` · element Dark, Earth

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Overflowing Edge — Trait

id `5101208` · JP 溢れる鋒芒 · internal 锋芒毕露

Increases this Kibo's DEF Penetration by 12%.

> Increases this Kibo's DEF Penetration by 12%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510120801` **ChangeProperty** — 利刃 (自身获得20%防御穿透) · maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1200` | `1#1200\|2#0` |

[other Kibo with this trait](../traits/Overflowing_Edge.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Focused I](../factors/Focused_I.md) (`532053`)
- Innate factor pool: [Focused II](../factors/Focused_II.md) (`532054`)
- Innate factor pool: [Focused III](../factors/Focused_III.md) (`532055`)
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
