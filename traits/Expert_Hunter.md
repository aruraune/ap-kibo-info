# Expert Hunter

[← traits](README.md)

## Expert Hunter

id `5101305` · JP 熟練ハンター · internal 资深猎手

Increases this Kibo's ATK by 15% when attacking a Broken enemy.

> Increases this Kibo's ATK by 15% when attacking a Broken enemy.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130501` **ChangeProperty** — 暴脾气 (攻击Break的敌人时，攻击增加30%。) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1500/10000` | `1#1500\|2#0` |

## Kibo with this trait

- [Airo](../kibo/Airo.md) — fixed trait
- [Giganshaula](../kibo/Giganshaula.md) — fixed trait
- [Trimanda](../kibo/Trimanda.md) — fixed trait
