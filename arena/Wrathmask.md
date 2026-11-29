# Wrathmask — Kibo Arena

JP 憤怨坊 · id `500320` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role Attack

[← Wrathmask](../kibo/Wrathmask.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Hellfire Burst — Arena Special Skill

id `50032004` · JP 獄炎爆発 · internal 【擂台】专属1 · element Dark

Releases a burst of power that deals Dark DMG to nearby enemies and increases the Dark DMG they take.

> Detonates energy around self and breathes flames ahead, dealing up to 445% of ATK as Dark DMG. Enemies hit take 20% more Dark DMG for 16s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wrathmask Fire Ring First Burst - Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 121% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500320008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12100\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wrathmask Fire - Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 80% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500320009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wrathmask Fire Ring - Damage Over Time — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 78% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500320010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7800\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wrathmask reduces Dark Attribute Resistance by 10% debuff*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -0.2 |

  <details><summary>raw data</summary>

  element `500320012` (ConfigTChangePropertyElementParams) · maxCount 9999, combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `510200639` · JP 特性 · internal 薄金鬼特性

When an attack hits an enemy, has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> On hit, has a 30% chance to inflict 1 stack of "Corrosion" on enemies. While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).
