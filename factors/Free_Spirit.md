# Free Spirit

[← factors](README.md)

JP 自由奔放 · id `536017` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Free Spirit

id `536017` · JP 自由奔放 · internal 无拘无束

Increases the Wind DMG of this Kibo and its partner by 20%.

> Increases the Wind DMG of this Kibo and its partner by 20%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536017001` **ChangeProperty** — 风灵急速 (自身及搭档风属性伤害+10%) · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 3.2 s | `2000` | `1#2000\|2#0` |

- `536017002` **ChangeProperty** — 风灵急速 (自身及搭档移动速度+10%) · maxCount -1, combineType Cover, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 3.2 s | `0` | `1#0\|2#0` |

## Kibo that list it

- [Griffa](../kibo/Griffa.md) — innate factor pool
- [Griffon](../kibo/Griffon.md) — innate factor pool
- [Wingriff](../kibo/Wingriff.md) — innate factor pool
