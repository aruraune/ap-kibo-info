# First Strike Fang

[← traits](README.md)

## First Strike Fang

id `5101306` · JP 先制の牙 · internal 先制之牙

After entering combat, increases DEF Penetration by 40% for 16s.

> After entering combat, increases DEF Penetration by 40% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130601` **ChangeProperty** — 先制之牙 (对生命值高于70%的目标，防御穿透增加30%) · maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `4000` | `1#4000\|2#0` |

## Kibo with this trait

- [Luporime](../kibo/Luporime.md) — fixed trait
- [Mohunga](../kibo/Mohunga.md) — fixed trait
- [Salamand](../kibo/Salamand.md) — fixed trait
- [Ysgar](../kibo/Ysgar.md) — fixed trait
