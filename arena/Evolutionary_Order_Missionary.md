# Evolutionary Order Missionary — Kibo Arena

JP 進化教団宣教師 · id `500555` · element Dark · tier 0 · race Special Lifeforms · role 

[← Evolutionary Order Missionary](../kibo/Evolutionary_Order_Missionary.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Bubble Attack — Skill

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

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 4 s

## Water Shot Blast — Skill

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

**Cooldown in the Kibo Arena:** 7.5 s · starts on cooldown for 2.5 s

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

## 阿比-大招 — Arena Special Skill

id `50026401` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 8 s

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
