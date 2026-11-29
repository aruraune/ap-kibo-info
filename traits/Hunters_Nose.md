# Hunter's Nose

[← traits](README.md)

## Hunter's Nose

id `5101209` · JP ハンターの嗅覚 · internal 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510120901` **ChangeProperty** — 猎手嗅觉 (目标有负面状态时，伤害提升15%;) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1400` | `1#1400\|2#0` |

## Kibo with this trait

- [Schnelf](../kibo/Schnelf.md) — fixed trait
- [Sweega](../kibo/Sweega.md) — fixed trait
- [Ur](../kibo/Ur.md) — fixed trait
- [Ur](../kibo/Ur_501017.md) — fixed trait
