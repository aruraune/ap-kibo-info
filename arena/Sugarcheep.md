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

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sugarcheep exclusive summon damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 165% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500748032` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#16500\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102748` · JP 特性 · internal 蜜糖之力

Increases DMG dealt to enemies each time it deals DMG. Can stack.

> Each time it deals DMG, increases DMG dealt to enemies by 3% (lasts 10s, max 10 stacks).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Sugarcheep - damage dealt stacks +5% damage, max 10 stacks, lasts 10s;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 300 |

  <details><summary>raw data</summary>

  element `510274802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>
