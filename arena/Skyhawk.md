# Skyhawk — Kibo Arena

JP スカイホーク · id `500065` · element Wind · tier 4 · race Unique, Feather · role One Hit

[← Skyhawk](../kibo/Skyhawk.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Gale Wingblade — Arena Special Skill

id `50006506` · JP 烈風の翼刃 · internal 风锐翼展 · element Wind

Charges forward quickly, dealing Wind DMG to enemies hit.

> Rushes forward across the battlefield, dealing Wind DMG equal to 638% of ATK to enemies.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500065007` **Damage** — 【擂台】冲锋伤害 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(63800*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#63800\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020065` · JP 特性 · internal 风羽

After an allied Kibo uses a Special Skill, increases this Kibo's next Special Skill DMG. Continuously restores this Kibo's Energy while off-field.

> After an allied Kibo uses a Special Skill, increases this Kibo's next Special Skill DMG by 15%. Stacks up to 3 times and resets after this Kibo uses a Special Skill. While off-field, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200651` **ChangeProperty** — 生命值下降 · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-800/10000` | `1#-800\|2#0\|7#10000` |

- `510200652` **ChangeProperty** — 攻击力上升 · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `3000/10000` | `1#3000\|2#0\|7#10000` |

- `510200656` **ChangeProperty** — 【擂台】风剪鹰-特技伤害提升 · combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1500` | `1#1500\|2#0\|7#10000` |
