# Clairvoyance

[← factors](README.md)

JP 千里眼 · id `533806` · rarity 6 · type Damage Boost

## Clairvoyance

id `533806` · JP 千里眼 · internal 慧眼无双

Increases allied Kibo's CRIT Rate by 8% and CRIT DMG by 20%. Does not stack.

> Increases allied Kibo's CRIT Rate by 8% and CRIT DMG by 20%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533806001` **Buff** — 全队奇波暴击率+3.6%，暴击伤害+7.2%，不可叠加 · combineType Cover, combineNumber -1, elementType BuffElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | -0.001 s |  | `1#360\|2#0` |

- `533806002` **ChangeProperty** — 暴击率+3.6% (闪光) · combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `720` | `1#720\|2#0` |

