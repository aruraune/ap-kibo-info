# Electrocutter

JP エレキカッター · id `500070` · element Lightning, Light · tier 6 · race Unique, Molt · role Attack

> Electrocutter is encased in rigid, cold exoskeletal armor. Its forelegs have evolved into plasma-wielding chainsaws, an intimidating sight at a glance. Someone once asked, "When Electrocutter catches a Bio Cicada, does it notice the Mecha Siskin stalking it from behind?" In fact, organic food holds little interest for Electrocutter. Aside from self-defense, its formidable electrified forelegs are mainly for cutting energy-rich minerals out of rock.

[← index](../README.md) · [Kibo Arena version](../arena/Electrocutter.md)

## Special Skill

### Thunderstorm Whirlwind — Special Skill

id `50007001` · JP 雷嵐の旋風 · internal 雷暴旋风 · element Lightning

Deals Lightning DMG to enemies and increases its Lightning partner's EX CRIT Rate. Also grants all allies 1 Lightning Mark.

> Slashes repeatedly ahead, dealing up to {0} of ATK as Lightning DMG to enemies. Increases the Lightning partner's base EX CRIT Rate by {1}, plus {2} for every 100 EX Power this Kibo has, up to {3}, for 16s. Grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1830.1% | 1.5% | 0.5% | 9% |
| 2 | 2196.1% | 1.5% | 0.6% | 10.8% |
| 3 | 2745.1% | 1.5% | 0.8% | 13.5% |
| 4 | 3294.5% | 1.5% | 1% | 16.2% |
| 5 | 3660.5% | 1.5% | 1.1% | 18% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500070001` **Damage** — 【正式】旋转挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12200)/10000` | `1#12200\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*14640)/10000` | `1#14640\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*18300)/10000` | `1#18300\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*21960)/10000` | `1#21960\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*24400)/10000` | `1#24400\|2#0\|7#10000` |

- `500070002` **Damage** — 【正式】旋转挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*18300)/10000` | `1#18300\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*21960)/10000` | `1#21960\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*27450)/10000` | `1#27450\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*32950)/10000` | `1#32950\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*36610)/10000` | `1#36610\|2#0\|7#10000` |

- `500070003` **Damage** — 【正式】旋转挥砍伤害最后一击 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*36610)/10000` | `1#36610\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*43930)/10000` | `1#43930\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*54910)/10000` | `1#54910\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*65890)/10000` | `1#65890\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*73210)/10000` | `1#73210\|2#0\|7#10000` |

- `500070007` **ChangeProperty** — 【正式】提升攻击力 · combineType Cover, frequency 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 2 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 3 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 4 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 5 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |

- `500070013` **ChangeProperty** — 【正式】提升雷属性角色超限会心率-属性变更 · combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `F_MIN(900,(source.MASTERY[4]*5000)/10000+150)` | `1#5000\|2#900\|7#10000\|8#150` |
  | 2 | 16 s | `F_MIN(1080,(source.MASTERY[4]*6200)/10000+150)` | `1#6200\|2#1080\|7#10000\|8#150` |
  | 3 | 16 s | `F_MIN(1350,(source.MASTERY[4]*8000)/10000+150)` | `1#8000\|2#1350\|7#10000\|8#150` |
  | 4 | 16 s | `F_MIN(1620,(source.MASTERY[4]*9800)/10000+150)` | `1#9800\|2#1620\|7#10000\|8#150` |
  | 5 | 16 s | `F_MIN(1800,(source.MASTERY[4]*11000)/10000+150)` | `1#11000\|2#1800\|7#10000\|8#150` |

## Skills

### Lightning Spear — Skill

id `507051` · JP 雷槍 · internal 雷矛 · element Lightning

Throws 1 lightning spear at the enemy, dealing Lightning DMG on hit and sticking in the ground. The spear explodes, dealing Lightning DMG to enemies in the area and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's actions.

> Throws 1 lightning spear at the enemy, dealing up to {0} of ATK as Lightning DMG on hit. The spear embeds in the ground, then explodes after a delay, dealing {1} of ATK as Lightning DMG to enemies in the area and inflicting 3 stacks of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 13.2% | 8.7% |
| 2 | 15.8% | 10.5% |
| 3 | 19.6% | 13.2% |
| 4 | 23.6% | 15.6% |
| 5 | 26.2% | 17.4% |

**Cooldown in battle:** 4 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50705101` **Damage** — 【正式】雷矛-落矛伤害 (5%) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(660*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#660\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(790*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#790\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(980*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#980\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1180*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1180\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1310\|2#0\|3#0\|7#10000` |

- `50705102` **Damage** — 【正式】雷矛-爆炸伤害 (6%) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#290\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(350*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#350\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(440*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#440\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(520*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#520\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(580*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#580\|2#0\|3#0\|7#10000` |

### Multiplying Lightning Shot — Skill

id `507014` · JP 増殖雷弾 · internal 增殖雷弹 · element Lightning

Fires 1 large Thunder Ball that continuously releases small Thunder Balls in flight. Both sizes deal Lightning DMG on hit, then explode after a short time, dealing Lightning DMG to enemies in range.

> Fires 1 large Lightning Orb that releases 8 small Lightning Orbs around it in flight. The large orb deals {0} of ATK as Lightning DMG to enemies every 0.2s, and the small orbs deal {1} of ATK as Lightning DMG every 0.5s. After a delay, both sizes explode at once. The large orb deals {2} of ATK as Lightning DMG per 1 explosion to enemies in the area, and the small orbs deal {3} of ATK as Lightning DMG per 1 explosion.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 7% | 7% | 9.2% | 9.2% |
| 2 | 8.4% | 8.4% | 11% | 11% |
| 3 | 10.5% | 10.5% | 13.8% | 13.8% |
| 4 | 12.6% | 12.6% | 16.5% | 16.5% |
| 5 | 14% | 14% | 18.4% | 18.4% |

**Cooldown in battle:** 26 s · starts on cooldown for 13 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701404` **Damage** — 【正式】BFG-母球-碰撞伤害 (5%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(700*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#700\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(840*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#840\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1050*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1050\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1260*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1260\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1400*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1400\|2#0\|3#0\|7#10000` |

- `50701405` **Damage** — 【正式】BFG-爆炸伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(920*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#920\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(1100*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1100\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1380*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1380\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1650*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1650\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1840*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1840\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Electrocutter's Impact — Co-op Attack

id `50007003` · JP エレキカッターの衝撃 · internal 电锯冲击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500070000` **Damage** — 【正式】宠物蓝羽西格尼合击技能（击破break）伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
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

### 光-解密技能 — slot 507

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡-沟通-光 — slot 508

id `700108`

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

id `50007002`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Conductive Body — Trait

id `5101303` · JP 導電体 · internal 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130301` **ChangeProperty** — 导电体 (队伍中所有雷属性角色和奇波的雷属性伤害增加13%。) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1400` | `1#1400\|2#0` |

[other Kibo with this trait](../traits/Conductive_Body.md)

### Quick Charge — Trait

id `5101620` · JP クイックチャージ · internal 快速充电

When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

> When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510162001`: no config asset
[other Kibo with this trait](../traits/Quick_Charge.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Herald of Thunder](../factors/Herald_of_Thunder.md) (`536016`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
