# Conductive Body

[← traits](README.md)

## Conductive Body

id `5101303` · JP 導電体 · internal 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Conductor — All Lightning-attribute characters and Kibo in the team gain 13% increased Lightning damage.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1400 |

  <details><summary>raw data</summary>

  element `510130301` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

## Kibo with this trait

- [Electrily](../kibo/Electrily.md) — fixed trait
- [Electrocutter](../kibo/Electrocutter.md) — fixed trait
