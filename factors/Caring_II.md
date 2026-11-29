# Caring II

[← factors](README.md)

JP 慈愛・優良 · id `532087` · rarity 4 · type Survivability

Mutates into: [Caring III](Caring_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Caring II

id `532087` · JP 慈愛・優良 · internal 温柔·优良

When this Kibo heals with its Kibo Special Skill, increases its Healing Bonus by 15%.

> When this Kibo heals with its Kibo Special Skill, increases its Healing Bonus by 15%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532087001` **ChangeProperty** — 愈-溢疗Ⅱ (特技造成治疗时，额外造成1.15倍%治疗效果；) · maxCount -1, combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `1500` | `1#1500\|2#0` |

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
