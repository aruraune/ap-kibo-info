# Salamand — Kibo Arena

JP サラマンド · id `500058` · element Fire Attribute · tier 4 · race Unique, Feather · role Attack

[← Salamand](../kibo/Salamand.md) · [arena index](README.md)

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

## Flamefeather Arrow — Arena Special Skill

id `500058004` · JP 焔羽の鋭矢 · internal 焰翎利箭 · element Fire Attribute

Increases own Fire DMG dealt. Then fires a spread of flame feathers, dealing Fire DMG to enemies. After using the Special Skill, increases own Energy recovery rate. Can stack.

> Increases own Fire DMG by 20% for 8s. Then fires 7 flame feathers in a spread, dealing Fire DMG equal to 70% of ATK per 1 feather to enemies. After using a Kibo Special Skill, increases own Energy Recovery Efficiency by 20%. Max 3 stacks.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Salamand - Exclusive 1 - Fire Feather Arrow — 54%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500058009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#7000\|2#0\|7#10000`

  </details>

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Add Energy Regen Effect — Energy Regen Efficiency increased by 40%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `500058011` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fire Element Damage Bonus increased by 2 — Fire Element Damage increased by [18%], lasts 8s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 2000 |

  <details><summary>raw data</summary>

  element `500058012` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020058` · JP 特性 · internal 焰翎

Reduces this Kibo's DEF and increases DMG dealt by its Kibo Special Skill.

> Reduces own DEF by 10% and increases DMG dealt by own Kibo Special Skill by 20%.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Salamand - Passive — Defense reduced by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -10% |

  <details><summary>raw data</summary>

  element `510200582` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Salamand - Passive — Skill Damage Increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `510200583` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
