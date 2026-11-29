# Radiva

JP ラディーバ · id `500168` · element Lightning · tier 5 · race Unique, Beast · role Support

> Radiva are calm and carry themselves with maturity. It may be natural pride that keeps them independent even after befriending intelligent beings, but at heart they're deeply loyal and dependable. Their command of lightning is all but perfect. Powerful attacks and lightning-quick movement let them deal tremendous damage, making them an intimidating presence on the battlefield.

[← index](../README.md) · [Kibo Arena version](../arena/Radiva.md)

## Special Skill

### Flash of Thunder — Special Skill

id `50016801` · JP 雷霆の閃撃 · internal 雷霆闪击 · element Lightning

Attacks enemies, dealing Lightning DMG and increasing their DMG Taken. Also grants all allies 1 Lightning Mark.

> Transforms into lightning and charges forward 3 times, dealing {0} of ATK as Lightning DMG per 1 charge to enemies. Also unleashes lightning forward, dealing up to {1} of ATK as Lightning DMG. Inflicts "DMG Taken Up (L)" on enemies, increasing their DMG Taken by {2} for 16s. Grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 115.1% | 805.9% | 4% |
| 2 | 138.1% | 966.9% | 4% |
| 3 | 172.7% | 1208.7% | 4% |
| 4 | 207.2% | 1450.3% | 4% |
| 5 | 230.2% | 1611.5% | 4% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500168000` **Damage** — 【正式】专属—霆羽兽雷击第一段 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(23020*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#23020\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(27630*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#27630\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(34530*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#34530\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(41440*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#41440\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(46040*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#46040\|2#0\|7#10000` |

- `500168001` **Damage** — 【正式】专属—霆羽兽多段 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(19190*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#19190\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(23020*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#23020\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(28780*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#28780\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(34530*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#34530\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(38370*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#38370\|2#0\|7#10000` |

- `500168003` **Damage** — 【正式】专属—霆羽兽 冲刺 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(11510*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#11510\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(13810*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#13810\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(17270*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#17270\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(20720*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20720\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(23020*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#23020\|2#0\|7#10000` |

## Skills

### Summon Lightning — Skill

id `507041` · JP 召雷 · internal 落雷 · element Lightning

Calls down lightning, dealing Lightning DMG to enemies in range.

> Calls down lightning at the target location, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} |
|---|---|
| 1 | 21.8% |
| 2 | 26.2% |
| 3 | 32.8% |
| 4 | 39.4% |
| 5 | 43.8% |

**Cooldown in battle:** 4 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50704101` **Damage** — 【正式】落雷-伤害 (8%) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(1090*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1090\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(1310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1310\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1640*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1640\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1970*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1970\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(2190*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2190\|2#0\|3#0\|7#10000` |

### Thunderstorm — Skill

id `507043` · JP サンダーストーム · internal 雷电风暴 · element Lightning

Calls down 2 consecutive lightning strikes nearby, dealing Lightning DMG to enemies in the area per 1 strike.

> Calls down a total of 10 lightning bolts in 2 waves around self. Each 1 bolt deals up to {0} of ATK as Lightning DMG to enemies in range.

| Lv | {0} |
|---|---|
| 1 | 85.2% |
| 2 | 102.2% |
| 3 | 127.8% |
| 4 | 153.4% |
| 5 | 170.4% |

**Cooldown in battle:** 17 s · starts on cooldown for 8 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50704301` **Damage** — 【正式】雷电风暴-伤害 (15%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(4260*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4260\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(5110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5110\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(6390*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6390\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(7670*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#7670\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(8520*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#8520\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Radiva's Charge — Co-op Attack

id `50016803` · JP ラディーバの突撃 · internal 宠物合击技能 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Calls down lightning on the enemy's location, dealing {0} of ATK as Lightning DMG and heavy damage to the enemy's Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500168002` **Damage** — 【正式】专属—霆羽兽（破） (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Piercing Lightning — Mounted Skill

id `50016805` · JP 雷光貫通 · internal 宠物坐骑技能 · element Lightning

Rushes forward, dealing up to {0} of ATK as Lightning DMG to enemies and inflicting "Lightning DMG Taken Up (L)", increasing the Lightning DMG they take by {1} for 16s.

> Rushes forward, dealing up to {0} of ATK as Lightning DMG to enemies and inflicting "Lightning DMG Taken Up (L)", increasing the Lightning DMG they take by {1} for 16s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 651.6% | 9% |

**Cooldown in battle:** 16 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500168010` **Damage** — 【正式】专属—坐骑霆羽兽 冲刺 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(21720*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#21720\|2#0\|7#10000` |

## World / fixed-slot skills

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

id `700305`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 霆羽冲击 — helper (blink)

id `50016802`

*No in-game name or description: the game has no player text for this skill.*

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Calls down lightning on the enemy's location, dealing {0} of ATK as Lightning DMG and heavy damage to the enemy's Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 0 |

### Flash of Thunder — helper (blink)

id `50016801` · JP 雷霆の閃撃 · internal 雷霆闪击 · element Lightning

Attacks enemies, dealing Lightning DMG and increasing their DMG Taken. Also grants all allies 1 Lightning Mark.

> Transforms into lightning and charges forward 3 times, dealing {0} of ATK as Lightning DMG per 1 charge to enemies. Also unleashes lightning forward, dealing up to {1} of ATK as Lightning DMG. Inflicts "DMG Taken Up (L)" on enemies, increasing their DMG Taken by {2} for 16s. Grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 115.1% | 805.9% | 4% |
| 2 | 138.1% | 966.9% | 4% |
| 3 | 172.7% | 1208.7% | 4% |
| 4 | 207.2% | 1450.3% | 4% |
| 5 | 230.2% | 1611.5% | 4% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500168000` **Damage** — 【正式】专属—霆羽兽雷击第一段 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(23020*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#23020\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(27630*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#27630\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(34530*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#34530\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(41440*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#41440\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(46040*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#46040\|2#0\|7#10000` |

- `500168001` **Damage** — 【正式】专属—霆羽兽多段 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(19190*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#19190\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(23020*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#23020\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(28780*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#28780\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(34530*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#34530\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(38370*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#38370\|2#0\|7#10000` |

- `500168003` **Damage** — 【正式】专属—霆羽兽 冲刺 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(11510*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#11510\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(13810*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#13810\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(17270*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#17270\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(20720*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20720\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(23020*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#23020\|2#0\|7#10000` |

## Traits (fixed for this Kibo)

### Elemental Affinity — Trait

id `5101103` · JP 元素親和 · internal 元素亲和

Reduces this Kibo's All Elemental DMG taken by 7% and increases this Kibo's All Elemental DMG dealt by 7%.

> Reduces this Kibo's All Elemental DMG taken by 7% and increases this Kibo's All Elemental DMG dealt by 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510110301` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-无 ) · maxCount -1, combineType Cover, attributeID NORMAL_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110302` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-火 ) · maxCount -1, combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110303` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-风 ) · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110304` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-地 ) · maxCount -1, combineType Cover, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110305` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-木 ) · maxCount -1, combineType Cover, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110306` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-冰 ) · maxCount -1, combineType Cover, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110307` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-水 ) · maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110308` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-雷 ) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110309` **ChangeProperty** — 幻生种 (全队奇波全属性伤害增幅+15%-光 ) · maxCount -1, combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110310` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-暗 ) · maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110311` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-无 ) · maxCount -1, combineType Cover, attributeID NORMAL_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110312` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-火 ) · maxCount -1, combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110313` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-风 ) · maxCount -1, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110314` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-地 ) · maxCount -1, combineType Cover, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110315` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-木 ) · maxCount -1, combineType Cover, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110316` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-冰 ) · maxCount -1, combineType Cover, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110317` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-水 ) · maxCount -1, combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110318` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-雷 ) · maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110319` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-光 ) · maxCount -1, combineType Cover, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

- `510110320` **ChangeProperty** — 幻生种 (全队奇波全属性伤害减免+15%-暗 ) · maxCount -1, combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

[other Kibo with this trait](../traits/Elemental_Affinity.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
