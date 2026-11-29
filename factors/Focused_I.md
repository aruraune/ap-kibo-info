# Focused I

[← factors](README.md)

JP 集中・普通 · id `532053` · rarity 3 · type Damage Boost

Mutates into: [Focused II](Focused_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Focused I

id `532053` · JP 集中・普通 · internal 专注·普通

After gaining a Mark, increases this Kibo's EX DMG by 15.6% for 15s. Does not stack.

> After gaining a Mark, increases this Kibo's EX DMG by 15.6% for 15s. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532053002` **ChangeProperty** — 超限增伤提升30%，持续15秒 · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `1560/10000` | `1#1560\|2#0` |

## Kibo that list it

- [Fearclaw](../kibo/Fearclaw.md) — innate factor pool
- [Harcha](../kibo/Harcha.md) — innate factor pool
- [Kirami](../kibo/Kirami.md) — innate factor pool
- [Nightmit](../kibo/Nightmit.md) — innate factor pool
- [Starmy](../kibo/Starmy.md) — innate factor pool
