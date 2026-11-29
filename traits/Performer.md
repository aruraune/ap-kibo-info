# Performer

[← traits](README.md)

## Performer

id `5101313` · JP 演奏家 · internal 演奏家

After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

> After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Allied units gain ATK increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 2% |

  <details><summary>raw data</summary>

  element `510131302` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Coexist, combineNumber 2, attributeID ATK, calculateType Percentage, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#200\|2#0`

  </details>

- `510131303`: no config asset
## Kibo with this trait

- [Frogremi](../kibo/Frogremi.md) — fixed trait
- [Frogure](../kibo/Frogure.md) — fixed trait
- [Piad](../kibo/Piad.md) — fixed trait
