# Whoappo — Kibo Arena

JP ホワッポ · id `500358` · element Wind, Wood Attribute · tier 4 · race Fantasy, Spirit · role Healing

[← Whoappo](../kibo/Whoappo.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Downy Ward — Arena Special Skill

id `50035805` · JP わた毛の守り · internal 风绒守护 · element Wind

Grants allied Kibo on the field effects that continuously restore HP and Energy. Both effects stack.

> Grants allied Kibo on the field continuous healing for 12s, restoring 0.3% of their respective Max HP 1 time per second. Max 3 stacks. Also grants allied Kibo continuous Energy recovery for 12s, restoring 6 Energy 1 time per second. Max 3 stacks.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Popoty Guard buff - recovery*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.3% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `500358007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber 99999, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#30\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Popoty Guard buff - energy regen*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `500358014` (ConfigTSpElementParams) · combineType Coexist, combineNumber 999999, elementType SpElement

  Lv1: valueParam `1#6\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020358` · JP 特性 · internal 播种

Increases the ATK of allied Kibo on the field.

> Increases ATK of allied Kibo on the field by 12%.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fluffcloud - passive attack boost — Attack +20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 12% |

  <details><summary>raw data</summary>

  element `510203582` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1200\|2#0\|7#10000`

  </details>
