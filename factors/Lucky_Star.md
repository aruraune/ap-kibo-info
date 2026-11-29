# Lucky Star

[← factors](README.md)

JP ラッキースター · id `533813` · rarity 6 · type Damage Boost

## Lucky Star

id `533813` · JP ラッキースター · internal 幸运星

When this Kibo uses its Kibo Special Skill, has a 100% chance to increase its EX Power by 59 for 10s.

> When this Kibo uses its Kibo Special Skill, has a 100% chance to increase its EX Power by 59 for 10s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533813002` **ChangeProperty** — 增加10%调谐强度，持续10秒 · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `1000/10000` | `1#1000\|2#0` |

