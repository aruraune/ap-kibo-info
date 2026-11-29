# Lucky Star

[← factors](README.md)

JP ラッキースター · id `533813` · rarity 6 · type Damage Boost

## Lucky Star

id `533813` · JP ラッキースター · internal 幸运星

When this Kibo uses its Kibo Special Skill, has a 100% chance to increase its EX Power by 59 for 10s.

> When this Kibo uses its Kibo Special Skill, has a 100% chance to increase its EX Power by 59 for 10s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Increase tuning intensity by 10% for 10s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 10% |

  <details><summary>raw data</summary>

  element `533813002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0`

  </details>

