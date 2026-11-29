# Judgment Knight

JP 審問の聖裁騎士 · id `500648` · element Light · tier 0 · race Special Lifeforms · role 

> Church knights devoted to their faith and doctrine. Their chief duty is to investigate, try, and pass judgment on those the Church of the Highest Light deems wicked heretics. They also imprison or execute dissenters. They all swear allegiance to the Holy Church of Radiance and hold the Rosia Empire's crown in contempt, making them a formidable means for the Church to intimidate the imperial nobility.

[← index](../README.md) · [Kibo Arena version](../arena/Judgment_Knight.md)

## Special Skill

### 阿比-大招 — Special Skill

id `50026401` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500264004` **Damage** — 水龙激流-伤害-远击飞 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(20000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20000\|2#0\|7#10000` |

- `500264006` **Damage** — 水龙激流-伤害-击退 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(20000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20000\|2#0\|7#10000` |

- `500264018` **Damage** — 水龙激流-伤害-远击飞 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(20000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20000\|2#0\|7#10000` |

- `500264019` **Damage** — 水龙激流-伤害-击退 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(20000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20000\|2#0\|7#10000` |

## Skills

### Bubble Attack — Skill

id `502007` · JP バブルアタック · internal 泡泡攻击 · element Water Attribute

Fires a bubble at the target, dealing Water DMG.

> Fires 3 bubbles at the target, dealing {0} of ATK as Water DMG per 1 bubble that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 175% | 0% | 0% |
| 2 | 210% | 0% | 0% |
| 3 | 262.5% | 0% | 0% |
| 4 | 315% | 0% | 0% |
| 5 | 350% | 0% | 0% |

**Cooldown in battle:** 8 s

### Water Shot Blast — Skill

id `502003` · JP 水弾ブラスト · internal 爆裂水球 · element Water Attribute

Fires a homing water orb at the target. It explodes on hit, dealing Water DMG to enemies in range.

> Fires a large homing Water Orb at the target. It explodes on hit, dealing {0} of ATK as Water DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87% | 0% | 0% |
| 2 | 104.4% | 0% | 0% |
| 3 | 130.5% | 0% | 0% |
| 4 | 156.6% | 0% | 0% |
| 5 | 174% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `502002101` **Damage** — 【擂台临时】烈焰弹（水属性）-伤害 (160%-水属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |

## Co-op Attack

### 阿比-合击技能 — Co-op Attack

id `50026403` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500264015` **Damage** — 【宠物】精灵龙 - 合击技能（击破break）伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(20000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#20000\|2#0\|7#10000` |

## World / fixed-slot skills

### 光-解密技能 — world skill: Attack

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-光 — world skill: Mining

id `700108`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-光 — world skill: Swift Step

id `700208`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-光 — slot 506

id `700308`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 阿比-大招瞬移 — helper (blink)

id `50026402`

*No in-game name or description: the game has no player text for this skill.*
