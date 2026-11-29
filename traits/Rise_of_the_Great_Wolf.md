# Rise of the Great Wolf

[← traits](README.md)

## Rise of the Great Wolf

id `5101639` · JP 大狼降臨 · internal 狼神降临

Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

> Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510163902` **ChangeProperty** — 狼神降临-触发器效果-攻击提高1%，持续40秒，最多累计6层 · maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 40 s | `100/10000` | `1#100\|2#0` |

- `510163903` **ChangeProperty** — 狼神降临-常态效果 (防御穿透提升30%) · combineType Cover, combineNumber 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0` |

## Kibo with this trait

- [Great Wolf Ur](../kibo/Great_Wolf_Ur.md) — fixed trait
- [Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) — fixed trait
