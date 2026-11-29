# Almaro — Kibo Arena

JP アルマロ · id `500084` · element Fire Attribute, Earth · tier 4 · race Unique, Beast · role Support

[← Almaro](../kibo/Almaro.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Blazing Leap — Arena Special Skill

id `50008405` · JP 烈火の躍撃 · internal 炎火跃击 · element Fire Attribute

Pounces on enemies for Fire DMG and Taunts enemies in range.

> Curls up and rolls into enemies, dealing Fire DMG equal to 149% of ATK 3 times and Taunting enemies in the area for 6s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500084044` **Damage** — 【擂台】专属2火焰滚球-伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*44600)/10000` | `1#44600\|2#0\|7#10000` |

- `500085047` **Control** — 【擂台】专属2滚球陨星-嘲讽 (4s) · combineType Cover, elementType ControlElement
  - duration ms: formula 5 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | 6 s |  | `1#6000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020085` · JP 特性 · internal 熔岩护甲

Increases DEF each time it takes DMG. Can stack.

> Each time it takes DMG, increases DEF by 12% (lasts 6s, max 3 stacks).

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200852` **ChangeProperty** — 【擂台】熔岩犰-坚韧-防御上升 (7%，最多3层) · combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 6 s | `1200/10000` | `1#1200\|2#0\|7#10000` |
