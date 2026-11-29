# Seasoned Veteran

[← factors](README.md)

JP 百戦錬磨 · id `533820` · rarity 6 · type Damage Boost

## Seasoned Veteran

id `533820` · JP 百戦錬磨 · internal 越战越勇

When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

> When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533820002` **ChangeProperty** — 角色暴击伤害+1.2%，持续10秒，最多叠加5层 (闪光) · maxCount -1, combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `120` | `1#120\|2#0` |

