# Caring I

[← factors](README.md)

JP 慈愛・普通 · id `532086` · rarity 3 · type Survivability

Mutates into: [Caring II](Caring_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Caring I

id `532086` · JP 慈愛・普通 · internal 温柔·普通

Increases this Kibo's Healing Bonus by 10% when healing with a Kibo Special Skill.

> Increases this Kibo's Healing Bonus by 10% when healing with a Kibo Special Skill.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532086001` **ChangeProperty** — 愈-溢疗Ⅰ (【职业因子】造成治疗时，额外造成1.1倍%治疗效果；) · maxCount -1, combineType Cover, combineNumber 6, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `1000` | `1#1000\|2#0` |

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
