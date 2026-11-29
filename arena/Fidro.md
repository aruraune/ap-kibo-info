# Fidro — Kibo Arena

JP フィドロ · id `500211` · element Fire Attribute · tier 5 · race Fantasy, Elemental · role Support

[← Fidro](../kibo/Fidro.md) · [arena index](README.md)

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

## Flaming Rock Ward — Arena Special Skill

id `50021105` · JP 火岩の守護 · internal 火岩护盾 · element Fire Attribute

Slams the ground, dealing Fire DMG to enemies and creating a shield that counterattacks.

> Slams the ground, dealing Fire DMG equal to 522% of ATK to nearby enemies and deploying 1 shield that absorbs damage for 5s. When an enemy touches it, the shield explodes in retaliation, dealing Fire DMG equal to 655% of this Kibo's ATK to enemies in range.

**Cooldown in the Kibo Arena:** 9.15 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500211009` **Damage** — 【擂台】专属1-火岩护盾砸地伤害 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(52200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#52200\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020212` · JP 特性 · internal 援护

When using a Special Skill, increases DEF of allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> When using a Special Skill, increases DEF of allied Kibo on the field by 20% for 5s. While waiting to deploy, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510202121` **ChangeProperty** — 【擂台】火岩卫-防御力上升 (30%) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `2000/10000` | `1#2000\|2#0\|7#10000` |
