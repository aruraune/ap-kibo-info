# Gururu — Kibo Arena

JP グルル · id `500213` · element Dark · tier 1 · race Fantasy, Sylvan · role Support

[← Gururu](../kibo/Gururu.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Grrrr... — Arena Special Skill

id `50021305` · JP グルルルル · internal 菇噜噜噜 · element Dark

Deals Dark DMG to nearby enemies and Taunts them, then increases this Kibo's DEF. The effect can stack.

> Releases gas around self, dealing Dark DMG equal to 162% of ATK and Taunting enemies hit for 6s. Also increases own DEF by 10% (lasts 16s, max 3 stacks).

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500213011` **ChangeProperty** — 【擂台】菇噜噜-自身防御力上升 (10%) · combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `500213012` **Damage** — 【擂台】宠物菇噜噜 咕噜气体 伤害 (95%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(16200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#16200\|2#0\|7#10000` |

## Trait — Arena Trait

id `510200213` · JP 特性 · internal 菇噜菇噜

When taking DMG, has a chance to inflict "Corrosion" on nearby enemies. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second. Can stack.

> When taking DMG, has a 30% chance to inflict 1 stack of "Corrosion" on nearby enemies. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).
