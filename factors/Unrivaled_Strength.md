# Unrivaled Strength

[← factors](README.md)

JP 剛力無双 · id `536027` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Unrivaled Strength

id `536027` · JP 剛力無双 · internal 无坚不摧

Each time this Kibo deals DMG, increases its Break Efficiency by an additional 3% for 10s. Max 5 stacks.

> Each time this Kibo deals DMG, increases its Break Efficiency by an additional 3% for 10s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536027002` **ChangeProperty** — 每造成1次伤害叠加3%破韧；最多叠加5层； · maxCount -1, combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `300` | `1#300\|2#0` |

## Kibo that list it

- [Sharbit](../kibo/Sharbit.md) — innate factor pool
- [Snowbow](../kibo/Snowbow.md) — innate factor pool
- [Snowmy](../kibo/Snowmy.md) — innate factor pool
