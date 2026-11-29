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

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 2 Flame Rolling Ball - Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 446% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500084044` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#44600\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Exclusive 2 Rolling Ball Meteor - Taunt — 4s*

  | Lv | duration |  |
  |---|---|
  | 1 | 6 s |  |

  <details><summary>raw data</summary>

  element `500085047` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020085` · JP 特性 · internal 熔岩护甲

Increases DEF each time it takes DMG. Can stack.

> Each time it takes DMG, increases DEF by 12% (lasts 6s, max 3 stacks).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Lava Armadillo - Tenacity - Defense Up — 7%, max 3 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 6 s | 12% |

  <details><summary>raw data</summary>

  element `510200852` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1200\|2#0\|7#10000`

  </details>
