# Sugarcheep — Kibo Arena

JP 糖啾 · id `500748` · element Fire Attribute · tier 2 · race Unique, Feather · role Attack

[← Sugarcheep](../kibo/Sugarcheep.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Honey Barrage — Arena Special Skill

id `50074812` · JP ハチミツ連射 · internal 蜜糖连射 · element Fire Attribute

Attacks enemies for Fire DMG.

> Fires 5 Fireballs ahead in succession, dealing Fire DMG equal to 165% of ATK per 1 Fireball that hits.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500748032` **Damage** — 【擂台】糖鸟专属 召唤伤害 · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(16500*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#16500\|2#0\|7#10000` |

## Trait — Arena Trait

id `5102748` · JP 特性 · internal 蜜糖之力

Increases DMG dealt to enemies each time it deals DMG. Can stack.

> Each time it deals DMG, increases DMG dealt to enemies by 3% (lasts 10s, max 10 stacks).

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510274802` **ChangeProperty** — 【擂台】糖鸟-造成伤害叠加增伤5%，最多10层，持续10秒； · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `300` | `1#300\|2#0\|7#10000` |
