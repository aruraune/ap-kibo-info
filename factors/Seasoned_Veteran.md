# Seasoned Veteran

[← factors](README.md)

JP 百戦錬磨 · id `533820` · rarity 6 · type Damage Boost

## Seasoned Veteran

id `533820` · JP 百戦錬磨 · internal 越战越勇

When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

> When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Character crit damage +1.2%, lasts 10s, stacks up to 5 times — Flash*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 120 |

  <details><summary>raw data</summary>

  element `533820002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#120\|2#0`

  </details>

