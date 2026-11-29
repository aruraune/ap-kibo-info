# Ur — Kibo Arena

JP ウル · id `500072` · element Ice · tier 4 · race Unique, Beast · role Attack

[← Ur](../kibo/Ur.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Frost Dash — Arena Special Skill

id `50007210` · JP フロストダッシュ · internal 极寒冲刺 · element Ice

Roars and charges forward, dealing Ice DMG to enemies and inflicting "Freeze". "Freeze": The target cannot act.

> Roars and charges forward, dealing Ice DMG equal to 514% of ATK to enemies and inflicting "Freeze" for 3s. "Freeze": The bearer cannot act.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ur Charge-Roar Damage — 34.28%-Ice Attribute-Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 190% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500072012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#19000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ur Charge-Damage — 34.28%-Ice Attribute-Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 324% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500072013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#32400\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ur-Freeze Effect — 3s*

  | Lv | duration |  |
  |---|---|
  | 1 | 3 s |  |

  <details><summary>raw data</summary>

  element `500072014` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020072` · JP 特性 · internal 霜爪

Increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field.

> Increases own ATK by 10%. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ur-Attack Increase — 22%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510200721` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>
