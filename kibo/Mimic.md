# Mimic

JP ミミック · id `500602` · element Dark · tier 3 · race Fantasy, Elemental · role Support

> Mimic is a cunning but timid Kibo that lives by possessing treasure chests. It prowls around places where chests appear, diligently scavenging whatever explorers drop along the way. What people dismiss as worthless "Junk" is all part of a treasured collection to Mimic. From time to time, it takes out a piece to admire or play with and lets out a satisfied, eerie laugh.

[← index](../README.md) · [Kibo Arena version](../arena/Mimic.md)

## Special Skill

### Gloomy Mist — Special Skill

id `50060201` · JP 仄暗い霧 · internal 幽幽雾气 · element Dark

Breathes mist that deals continuous Dark DMG to enemies and increases their Dark DMG Taken. Also inflicts "Poison". "Poison": Deals Non-elemental DMG that ignores DEF every 1s.

> Breathes out a mist for 5s. Every 0.5s, it deals {0} of ATK as Dark DMG to enemies inside and increases the Dark DMG they take by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}. Also inflicts "Poison". Enemies that remain in the mist for more than 3s take 1 additional hit of {4} of ATK as Dark DMG. "Poison": Deals Non-elemental DMG equal to {5} of the inflicting Kibo's ATK every 1s, ignoring DEF. Lasts 30s, max 9 stacks.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 76.2% | 1.5% | 0.2% | 7.5% | 148% | 0.4% |
| 2 | 91.5% | 1.5% | 0.3% | 9% | 177.6% | 0.4% |
| 3 | 114.3% | 1.5% | 0.4% | 11.3% | 222% | 0.4% |
| 4 | 137.2% | 1.5% | 0.5% | 13.5% | 266.4% | 0.4% |
| 5 | 152.5% | 1.5% | 0.5% | 15% | 296% | 0.4% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500602006` **Damage** — 雾气-伤害 (5%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*7620)/10000` | `1#7620\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*9150)/10000` | `1#9150\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*11430)/10000` | `1#11430\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*13720)/10000` | `1#13720\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*15250)/10000` | `1#15250\|2#0\|7#10000` |

- `500602018` **ChangeProperty** — 【正式】宝箱怪 雾气 降暗抗 · combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2085 `F_MAX(B,(source.ATK[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `F_MAX(-750,(source.ATK[4]*-2308)/10000+-150)` | `1#-2308\|2#-750\|7#10000\|8#-150` |
  | 2 | 10 s | `F_MAX(-900,(source.ATK[4]*-2885)/10000+-150)` | `1#-2885\|2#-900\|7#10000\|8#-150` |
  | 3 | 10 s | `F_MAX(-1130,(source.ATK[4]*-3769)/10000+-150)` | `1#-3769\|2#-1130\|7#10000\|8#-150` |
  | 4 | 10 s | `F_MAX(-1350,(source.ATK[4]*-4615)/10000+-150)` | `1#-4615\|2#-1350\|7#10000\|8#-150` |
  | 5 | 10 s | `F_MAX(-1500,(source.ATK[4]*-5192)/10000+-150)` | `1#-5192\|2#-1500\|7#10000\|8#-150` |

- `500602019` **Damage** — 雾气-爆发伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(14800*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#14800\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(17760*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#17760\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(22200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#22200\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(26640*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#26640\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(29600*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#29600\|2#0\|7#10000` |

- `500602035` **DotDamage** — 幽幽雾气-中毒 · combineType Overlying, combineNumber 9, snapshot True, elementType DotDamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | 30 s | `10000/10000` | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` |
  | 2 | 30 s | `10000/10000` | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` |
  | 3 | 30 s | `10000/10000` | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` |
  | 4 | 30 s | `10000/10000` | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` |
  | 5 | 30 s | `10000/10000` | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` | `1#40\|2#0\|7#10000\|8#500602035\|9#40` |

## Skills

### Ghostfire Barrage — Skill

id `509006` · JP 幽火連射 · internal 鬼火连射 · element Dark

Fires 6 Ghostfire Orbs at enemies, dealing Dark DMG and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Fires 6 slow-moving Ghostfire Orbs at enemies in succession, dealing up to {0} of ATK as Dark DMG on hit and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {1} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {2} of the inflicter's ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21% | 3.5% | 10.5% |
| 2 | 25.2% | 4.2% | 12.6% |
| 3 | 31.2% | 5.2% | 15.7% |
| 4 | 37.8% | 6.3% | 18.9% |
| 5 | 42% | 7% | 21% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `509002146` **Damage** — 【正式】多重鬼火-伤害 (35%-暗属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(350*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#350\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(420*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#420\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(520*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#520\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(630*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#630\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(700*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#700\|2#0\|3#0\|7#10000` |

- `509002154` **Damage** — 诅咒-(宠物)多重鬼火-伤害 终结伤害 (施法者的20%攻击力) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 110 `source.ATK[0]*A/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `source.ATK[0]*1050/10000` | `1#1050\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `source.ATK[0]*1260/10000` | `1#1260\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `source.ATK[0]*1570/10000` | `1#1570\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `source.ATK[0]*1890/10000` | `1#1890\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `source.ATK[0]*2100/10000` | `1#2100\|2#0\|3#0\|7#10000` |

- `509002155` **Damage** — 诅咒-(宠物)多重鬼火-伤害 每跳伤害 (施法者的10%攻击力) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 110 `source.ATK[0]*A/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `source.ATK[0]*350/10000` | `1#350\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `source.ATK[0]*420/10000` | `1#420\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `source.ATK[0]*520/10000` | `1#520\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `source.ATK[0]*630/10000` | `1#630\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `source.ATK[0]*700/10000` | `1#700\|2#0\|3#0\|7#10000` |

- `510002002` **Damage** — 【宠物】精灵龙 - 大招即时 - 横斩 (14%) · combineType Coexist, combineNumber -1, elementType DamageElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#17480\|2#0\|3#0\|7#10000` |
  | 2 | none |  | `1#20980\|2#0\|3#0\|7#10000` |
  | 3 | none |  | `1#26220\|2#0\|3#0\|7#10000` |
  | 4 | none |  | `1#31470\|2#0\|3#0\|7#10000` |
  | 5 | none |  | `1#34960\|2#0\|3#0\|7#10000` |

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

## Co-op Attack

### Mimic's Ambush — Co-op Attack

id `50060203` · JP ミミックの突襲 · internal 宝箱突袭 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500602003` **Damage** — 合击技能伤害 · combineType Coexist, combineNumber -1, elementType DamageElement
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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50060202`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Reverse Conversion — Trait

id `5101314` · JP 逆変換 · internal 逆向转化

Taking damage over time increases this Kibo's ATK by 10% for 15s.

> Taking damage over time increases this Kibo's ATK by 10% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131401` **ChangeProperty** — 神秘空间 (获得Debuff时，攻击提升20%，持续15秒。) · maxCount -1, combineType Cover, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `1000/10000` | `1#1000\|2#0` |

[other Kibo with this trait](../traits/Reverse_Conversion.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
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
