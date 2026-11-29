# Nightmit

JP ニートミット · id `500816` · element Dark, Earth · tier 4 · race Fantasy, Automaton · role Attack

> Nightmit searches for a territory it deems worthy and stakes its claim by driving a giant, sharp scythe into the ground. As a youngster it could only "guard in fear." Now it "stands watch, unshaken." Nightmit lets small Dark creatures make their homes on its body. It is always gentle and quiet with them. Perhaps it has never truly left its lonely youth behind.

[← index](../README.md) · [Kibo Arena version](../arena/Nightmit.md)

## Special Skill

### Shadow Scythe — Special Skill

id `50081601` · JP 暗影の鎌 · internal 暗影收割 · element Dark, Earth

Attacks repeatedly, dealing Dark DMG to enemies. The final hit deals additional DMG based on the enemy's missing HP. Can spend 1 Dark Mark to deal EX DMG 1 time.

> Spins and repeatedly charges at enemies, dealing up to {0} of ATK as Dark DMG. Then leaps and slashes 3 times. The first 2 slashes each deal up to {1} of ATK as Dark DMG. The last 1 deals up to {2} of ATK as Dark DMG. The final hit also deals {3} of the enemy's missing HP as Dark DMG, capped at {4} of ATK. Can consume 1 Dark Mark to deal EX DMG 1 time.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 513.8% | 266.3% | 307% | 16% | 244.3% |
| 2 | 616.5% | 319.5% | 368.4% | 20% | 293.2% |
| 3 | 770.7% | 399.4% | 460.5% | 24% | 366.5% |
| 4 | 924.8% | 479.3% | 552.6% | 28% | 439.8% |
| 5 | 1027.5% | 532.5% | 614% | 32% | 488.6% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500816000` **Damage** — 专属1-连段-1/4-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*6270)/10000` | `1#6270\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*7520)/10000` | `1#7520\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*9400)/10000` | `1#9400\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*11280)/10000` | `1#11280\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*12530)/10000` | `1#12530\|2#0` |

- `500816001` **Damage** — 专属1-连段小终结-2/4-基础伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0` |

- `500816002` **Damage** — 专属1-连段-3/4-砸地1段-击飞 (25%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*19550)/10000` | `1#19550\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*29320)/10000` | `1#29320\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0` |

- `500816003` **Damage** — 专属1-连段-4/4-砸地1段远击飞-已损失血量结算 (MIN(35%,70%*敌方已损失生命)) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 50081601 `F_MIN((self.ATK[0]*B)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*A/10000)`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `F_MIN((self.ATK[0]*24430)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*1600/10000)` | `1#1600\|2#24430` |
  | 2 | none | `10000/10000` | `F_MIN((self.ATK[0]*29320)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*2000/10000)` | `1#2000\|2#29320` |
  | 3 | none | `10000/10000` | `F_MIN((self.ATK[0]*36650)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*2400/10000)` | `1#2400\|2#36650` |
  | 4 | none | `10000/10000` | `F_MIN((self.ATK[0]*43980)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*2800/10000)` | `1#2800\|2#43980` |
  | 5 | none | `10000/10000` | `F_MIN((self.ATK[0]*48860)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*3200/10000)` | `1#3200\|2#48860` |

- `500816005` **Damage** — 专属1-连段-1_1/4-基础伤害-R (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*8140)/10000` | `1#8140\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*9770)/10000` | `1#9770\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*14660)/10000` | `1#14660\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*16290)/10000` | `1#16290\|2#0` |

- `500816006` **Damage** — 专属1-连段-3_1/4-砸地1段-击飞远一点 (25%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12220)/10000` | `1#12220\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*14660)/10000` | `1#14660\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*18320)/10000` | `1#18320\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*21990)/10000` | `1#21990\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*24430)/10000` | `1#24430\|2#0` |

## Skills

### Shadow Barrage — Skill

id `509001` · JP 暗影連射 · internal 暗影连射 · element Dark

Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701353` **Damage** — 【正式】暗魂影-伤害 (35%-暗属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(730*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#730\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(870*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#870\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1090*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1090\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1310\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1460*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1460\|2#0\|3#0\|7#10000` |

### Shadow Blast — Skill

id `509005` · JP 暗影爆破 · internal 暗影爆破 · element Dark

Fires 1 large shadow ball at enemies, dealing Dark DMG. Then creates a shadow vortex that draws in nearby enemies and deals Dark DMG.

> Fires 1 large shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit. Also creates a shadow vortex that pulls nearby enemies in, then explodes and deals {1} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 34.1% | 51.1% | 0% |
| 2 | 40.9% | 61.4% | 0% |
| 3 | 51.1% | 76.7% | 0% |
| 4 | 61.4% | 92% | 0% |
| 5 | 68.2% | 102.3% | 0% |

**Cooldown in battle:** 16 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50900803` **Damage** — 【正式】巨暗球爆炸-击飞 (35%-暗属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(3410*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3410\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(4090*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4090\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(5110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5110\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(6140*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6140\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(6820*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6820\|2#0\|3#0\|7#10000` |

- `50900804` **Damage** — 【正式】巨暗球-吸引击飞 (5%-暗属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(5110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5110\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(6140*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6140\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(7670*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#7670\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(9200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#9200\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(10230*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#10230\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Nightmit's Slash — Co-op Attack

id `50081603` · JP ニートミットの斬撃 · internal 暗夜斩击 · element Dark, Earth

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

- `500816004` **Damage** — 击破Break效果 · combineType Coexist, combineNumber -1, elementType DamageElement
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

### 暗夜守望者-宠物大招瞬移 — helper (blink)

id `50081602` · element Dark, Earth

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
