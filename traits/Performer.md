# Performer

[← traits](README.md)

## Performer

id `5101313` · JP 演奏家 · internal 演奏家

After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

> After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131302` **ChangeProperty** — 友方单位附加攻击力上升10% · maxCount -1, combineType Coexist, combineNumber 2, attributeID ATK, calculateType Percentage, checkType Away, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 24 s | `200/10000` | `1#200\|2#0` |

- `510131303`: no config asset
## Kibo with this trait

- [Frogremi](../kibo/Frogremi.md) — fixed trait
- [Frogure](../kibo/Frogure.md) — fixed trait
- [Piad](../kibo/Piad.md) — fixed trait
