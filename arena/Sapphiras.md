# Sapphiras — Kibo Arena

JP サピーラス · id `500714` · element Ice, Earth · tier 4 · race Unique, Beast · role Support

[← Sapphiras](../kibo/Sapphiras.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## A rotation of Sapphiras — Arena Special Skill

id `50071404` · JP サピーラスの回旋 · internal 蓝角旋转 · element Ice

Attacks enemies, dealing Ice DMG and inflicting "Freeze". "Freeze": The target cannot act.

> Spins and attacks ahead, firing icicles and dealing up to 387% of ATK as Ice DMG on hit. Each 1 icicle stays on the ground for 5s. On hit, deals Ice DMG equal to 130% of ATK and inflicts "Freeze" for 3s. "Freeze": The target cannot act.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500714007` **Damage** — 【擂台】蓝角刺冲撞-伤害 · combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*16500)/10000` | `1#16500\|2#0\|7#10000` |

- `500714008` **Damage** — 【擂台】蓝角刺尖刺发射-伤害 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(13000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#13000\|2#0\|7#10000` |

- `500714009` **ChangeProperty** — 【擂台】降低目标攻击力debuff · maxCount -1, combineType Cover, combineNumber 3, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-500/10000` | `1#-500\|2#0\|7#10000` |

- `500714011` **Damage** — 【擂台】蓝角刺冲撞-爆伤害 · combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*22200)/10000` | `1#22200\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020715` · JP 特性 · internal 冰刺护甲

When taking DMG, deals Ice DMG to nearby enemies and inflicts "Frostbite". "Frostbite": Reduces the target's Healing Received. Stacks.

> When taking DMG, deals Ice DMG equal to 50% of ATK to nearby enemies and inflicts 5 stacks of "Frostbite". Can trigger up to 1 time every 5s. "Frostbite": Reduces the bearer's Healing Received by 1.6% per 1 stack. Lasts 12s, max 50 stacks.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510203563` **ChangeProperty** — 【擂台】寒冷-受治疗效果降低 (1%) · maxCount -1, combineType Overlying, combineNumber 50, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 12 s | `-160` | `1#-160\|2#0\|7#10000` |

- `510207152` **Shield** — 【擂台】蓝晶刺-共鸣之盾-加护盾 (5%生命上限护盾) · combineType Cover, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(target.MAXHP[0]*600)/10000` | `1#600\|2#10000\|7#10000` |

- `510207154` **Damage** — 【擂台】蓝晶刺-特性冰刺爆炸伤害 (50%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*5000)/10000` | `1#5000\|2#0\|7#10000` |
