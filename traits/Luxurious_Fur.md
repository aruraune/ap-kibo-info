# Luxurious Fur

[← traits](README.md)

## Luxurious Fur

id `5101111` · JP 豪奢な毛皮 · internal 华贵皮毛

Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

> Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit Damage increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 650 |

  <details><summary>raw data</summary>

  element `510111102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 650 |

  <details><summary>raw data</summary>

  element `510111103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

## Kibo with this trait

- [Flattail](../kibo/Flattail.md) — fixed trait
- [Kronek](../kibo/Kronek.md) — fixed trait
- [Leafo](../kibo/Leafo.md) — fixed trait
- [Reidos](../kibo/Reidos.md) — fixed trait
