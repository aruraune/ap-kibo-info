# Firel — Kibo Arena

JP ファイエル · id `500006` · element Fire Attribute · tier 1 · race Fantasy, Elemental · role Support

[← Firel](../kibo/Firel.md) · [arena index](README.md)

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

## Fire Spirit's Flame Ring — Arena Special Skill

id `50000605` · JP 火霊の炎環 · internal 灵偶火环 · element Fire Attribute

Creates a ring of fire around self to deal Fire DMG to enemies, then changes the weather to "Scorching Sun". "Scorching Sun": All on-field Fire Kibo deal more Fire DMG. Kibo of other elements take continuous Fire DMG.

> Creates a ring of flame, dealing Fire DMG equal to 100% of ATK to nearby enemies. Then resonates with a Star Vessel to change the weather to "Scorching Sun" for 30s. "Scorching Sun": All Fire Kibo on the field deal 30% more Fire DMG. All other Kibo on the field take Fire DMG equal to 1% of their own Max HP every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Fire Spirit Idol - Exclusive 2 - Passionate as Fire damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | ATK[0] of self |

  <details><summary>raw data</summary>

  element `500006076` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020007` · JP 特性 · internal 爆炎

While on-field, increases allied Fire Kibo's Energy Recovery Efficiency. When near death, restores Energy to allied Fire Kibo. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Fire Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Fire Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Flame Spirit Idol - Energy Fullness - energy recovery effect increase — Energy regen efficiency increased 43%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 2 s | 2000 |

  <details><summary>raw data</summary>

  element `510200072` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Flame Spirit Idol - Energy Fullness - death energy recovery — Immediately gain 232 energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510200075` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>
