# Larati — Kibo Arena

JP ララティ · id `500819` · element Lightning · tier 3 · race Fantasy, Spirit · role Support

[← Larati](../kibo/Larati.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Larati's Seed — Arena Special Skill

id `50081905` · JP ララティの種 · internal 静电种子 · element Lightning

Deals continuous Lightning DMG to enemies and inflicts "Shock". "Shock": Taking a Lightning critical hit triggers 1 lightning bolt that deals Lightning DMG to the target.

> Fires a crackling seed that sticks to the enemy. It deals Lightning DMG equal to 94% of ATK 1 time every 5s, up to 4 times. Also inflicts "Shock" for 6s. "Shock": When the target takes Lightning CRIT DMG, calls down 1 lightning bolt that deals Lightning DMG equal to 3% of its Max HP to the target.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500819006` **Damage** — 【擂台】专属-间歇雷劈伤害 (15%) · combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(9400*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#9400\|2#0\|7#10000` |

## Trait — Arena Trait

id `5102820` · JP 特性 · internal 静电

While on-field, increases Lightning DMG Taken by all enemies on the field.

> While on-field, increases the Lightning DMG taken by all enemies on the field by 20%.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510282002` **ChangeProperty** — 降低敌人雷属性抗性 · maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-2000` | `1#-2000\|2#0\|7#10000` |
