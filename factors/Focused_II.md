# Focused II

[← factors](README.md)

JP 集中・優良 · id `532054` · rarity 4 · type Damage Boost

Mutates into: [Focused III](Focused_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Focused II

id `532054` · JP 集中・優良 · internal 专注·优良

After gaining a Mark, increases this Kibo's EX DMG by 23.4% for 15s. Does not stack.

> After gaining a Mark, increases this Kibo's EX DMG by 23.4% for 15s. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532054002` **ChangeProperty** — 532054-超限强度提高 · combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `2340/10000` | `1#2340\|2#0` |

## Kibo that list it

- [Fearclaw](../kibo/Fearclaw.md) — innate factor pool
- [Harcha](../kibo/Harcha.md) — innate factor pool
- [Kirami](../kibo/Kirami.md) — innate factor pool
- [Nightmit](../kibo/Nightmit.md) — innate factor pool
- [Starmy](../kibo/Starmy.md) — innate factor pool
