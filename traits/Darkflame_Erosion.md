# Darkflame Erosion

[← traits](README.md)

## Darkflame Erosion

id `5101609` · JP 闇炎の侵蝕 · internal 暗焰侵蚀

Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

> Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510160902` **ChangeProperty** — 攻击增加1%，叠加10层 · maxCount -1, combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `50/10000` | `1#50\|2#0` |

- `510160903` **ChangeProperty** — 暗抗降低1%，叠加10层 · maxCount -1, combineType Overlying, combineNumber 10, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `-40` | `1#-40\|2#0` |

- `510160904` **ChangeProperty** — 火抗降低1%，叠加10层 · maxCount -1, combineType Overlying, combineNumber 10, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `-40` | `1#-40\|2#0` |

## Kibo with this trait

- [Grinmask](../kibo/Grinmask.md) — fixed trait
- [Hellmask](../kibo/Hellmask.md) — fixed trait
- [Wrathmask](../kibo/Wrathmask.md) — fixed trait
