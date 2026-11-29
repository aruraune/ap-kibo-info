# Pamora — Kibo Arena

JP パモーラ · id `500296` · element Lightning, Wind · tier 4 · race Unique, Feather · role One Hit

[← Pamora](../kibo/Pamora.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Thunder Dash — Arena Special Skill

id `50029620` · JP 雷霆の疾走 · internal 雷霆穿梭 · element Lightning

Increases this Kibo's CRIT Rate and rushes forward, dealing Lightning DMG to enemies and inflicting "Shock". "Shock": Taking a Lightning critical hit triggers 1 lightning bolt that deals Lightning DMG to the target.

> Increases own CRIT Rate by 20% and rushes forward across the battlefield, dealing Lightning DMG equal to 567% of ATK to enemies and inflicting "Shock" for 6s. "Shock": When the bearer takes Lightning CRIT DMG, calls down 1 lightning bolt that deals Lightning DMG equal to 3% of the bearer's Max HP.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Charge damage — 160%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 567% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500296104` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#56700\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Pamora - Exclusive - Crit Rate Up — Crit rate increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `500296106` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020296` · JP 特性 · internal 雷羽

Dealing DMG to an enemy increases the Lightning DMG that enemy takes. Continuously restores this Kibo's Energy while off-field.

> Dealing DMG to an enemy increases the Lightning DMG it takes by 15% for 12s. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Pamora - Lightning Element Resistance Down — 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 12 s | -1500 |

  <details><summary>raw data</summary>

  element `510202962` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0\|7#10000`

  </details>
