# Conductive Body

[← traits](README.md)

## Conductive Body

id `5101303` · JP 導電体 · internal 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130301` **ChangeProperty** — 导电体 (队伍中所有雷属性角色和奇波的雷属性伤害增加13%。) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1400` | `1#1400\|2#0` |

## Kibo with this trait

- [Electrily](../kibo/Electrily.md) — fixed trait
- [Electrocutter](../kibo/Electrocutter.md) — fixed trait
