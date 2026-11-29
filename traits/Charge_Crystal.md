# Charge Crystal

[← traits](README.md)

## Charge Crystal

id `5101304` · JP チャージ結晶 · internal 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130402` **ChangeProperty** — 提高2.5%超限会心强度，最多提高25% · maxCount -1, combineType Overlying, combineNumber 10, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 30 s | `130/10000` | `1#130\|2#0` |

## Kibo with this trait

- [Cobaltag](../kibo/Cobaltag.md) — fixed trait
- [Crimzol](../kibo/Crimzol.md) — fixed trait
- [Rubeetle](../kibo/Rubeetle.md) — fixed trait
- [Rubitz](../kibo/Rubitz.md) — fixed trait
- [Sapitz](../kibo/Sapitz.md) — fixed trait
- [Sapphiras](../kibo/Sapphiras.md) — fixed trait
