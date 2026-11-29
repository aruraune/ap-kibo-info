# Tushan Xiaoyu — Kibo Arena

JP 塗山小玉 · id `500640` · element Wind, Light · tier 0 · race Unique, Beast · role Support

[← Tushan Xiaoyu](../kibo/Tushan_Xiaoyu.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## 连续风刃 — Skill

id `5040051` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.8% | 0% | 0% |
| 2 | 24.9% | 0% | 0% |
| 3 | 32% | 0% | 0% |
| 4 | 39.1% | 0% | 0% |
| 5 | 46.2% | 0% | 0% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `501001102` **Damage** — 【擂台正式】火球-伤害 (20%-火属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*2000)/10000` | `1#2000\|2#0\|3#0\|7#10000` |

## 5080051 — Skill

id `5080051` · element Light

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `508005101` **Damage** — 【擂台】大光球-伤害 (160%-光属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*16000)/10000` | `1#16000\|2#0\|3#0\|7#10000` |

## Breath of Young Leaves — Arena Special Skill

id `50025901` · JP 若葉の息吹 · internal 蓬尾之息 · element Wood Attribute

Deals Wood DMG to enemies ahead and increases all allies' CRIT Rate. Also grants all allies 1 Wood Mark.

> Fires a beam of Wood energy in a cone, dealing up to {0} of ATK as Wood DMG. Also increases all allies' CRIT Rate by {1} for 16s. The bonus increases by {2} per 10% of this Kibo's base CRIT Rate, up to {3}. Grants all allies 1 Wood Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 20.2% | 0.9% | 0.5% | 4.5% |
| 2 | 24.2% | 0.9% | 0.6% | 5.4% |
| 3 | 30.4% | 0.9% | 0.8% | 6.8% |
| 4 | 36.4% | 0.9% | 1% | 8.1% |
| 5 | 40.4% | 0.9% | 1.2% | 9% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 8 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500259004` **Damage** — 【正式】芊萝冠语-专属1-花语坠星 (35%-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(1010*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1010\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(1210*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1210\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(1520*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1520\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1820*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1820\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(2020*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2020\|2#0\|7#10000` |

- `500259021` **ChangeProperty** — 【正式】蓬尾狐-暴击率提升 (6%) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2064 `F_MIN(B,(source.CRI[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `F_MIN(450,(source.CRI[4]*514)/10000+90)` | `1#514\|2#450\|7#10000\|8#90` |
  | 2 | 16 s | `F_MIN(540,(source.CRI[4]*643)/10000+90)` | `1#643\|2#540\|7#10000\|8#90` |
  | 3 | 16 s | `F_MIN(680,(source.CRI[4]*843)/10000+90)` | `1#843\|2#680\|7#10000\|8#90` |
  | 4 | 16 s | `F_MIN(810,(source.CRI[4]*1029)/10000+90)` | `1#1029\|2#810\|7#10000\|8#90` |
  | 5 | 16 s | `F_MIN(900,(source.CRI[4]*1157)/10000+90)` | `1#1157\|2#900\|7#10000\|8#90` |

## Trait — Arena Trait

id `51020259` · JP 特性 · internal 萝冠Ⅱ
