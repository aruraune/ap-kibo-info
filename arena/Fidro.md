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

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Fire Rock Shield Slam Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 522% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500211009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#52200\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020212` · JP 特性 · internal 援护

When using a Special Skill, increases DEF of allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> When using a Special Skill, increases DEF of allied Kibo on the field by 20% for 5s. While waiting to deploy, restores 25 own Energy per second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Fire Rock Guard - Defense Increase — 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 5 s | 20% |

  <details><summary>raw data</summary>

  element `510202121` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
