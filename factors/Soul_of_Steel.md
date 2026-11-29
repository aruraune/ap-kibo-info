# Soul of Steel

[← factors](README.md)

JP 鋼の魂 · id `536028` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Soul of Steel

id `536028` · JP 鋼の魂 · internal 顽强斗志

While this Kibo is below 50% HP, increases its ATK by 28.5%.

> While this Kibo is below 50% HP, increases its ATK by 28.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536028002` **ChangeProperty** — 生命低于50%时，攻击提高28.5% · maxCount 1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 1.2 s | `2850/10000` | `1#2850\|2#0` |

## Kibo that list it

- [Airo](../kibo/Airo.md) — innate factor pool
- [Giganshaula](../kibo/Giganshaula.md) — innate factor pool
- [Trimanda](../kibo/Trimanda.md) — innate factor pool
