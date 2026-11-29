# Flattail — Kibo Arena

JP フラテール · id `500259` · element Wood Attribute · tier 5 · race Unique, Beast · role Support

[← Flattail](../kibo/Flattail.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Breath of Young Leaves — Arena Special Skill

id `50025905` · JP 若葉の息吹 · internal 蓬尾之息 · element Wood Attribute

Creates a beam of Wood energy at the target location, dealing Wood DMG to nearby enemies. Each of the first 2 times a Kibo Special Skill is used, increases this skill's DMG, area, and number of hits.

> Creates a beam of Wood energy at the target location, dealing Wood DMG equal to 260% of ATK to nearby enemies. After each of the first 2 uses of a Kibo Special Skill, this skill deals 25% more DMG, covers a wider area, and hits more times.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500259012` **Damage** — 【正式】芊萝冠语-专属1-花语坠星 (391%-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(26000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#26000\|2#0\|7#10000` |

- `500259016` **ChangeProperty** — 特技伤害提升30% · combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2500` | `1#2500\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020260` · JP 特性 · internal 萝冠

Increases nearby allied Kibo's ATK. Allied Wood Kibo also gain Healing Received.

> Increases nearby allied Kibo's ATK by 10%. Allied Wood Kibo also gain 15% Healing Received.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510202603` **ChangeProperty** — 团结-加攻效果 (攻击力提升10%) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `510202605` **ChangeProperty** — 团结-加受治疗效果 (受治疗效果提升14%) · combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1500/10000` | `1#1500\|2#0\|7#10000` |
