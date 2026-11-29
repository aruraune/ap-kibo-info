# Great Fortune

[← factors](README.md)

JP 強運 · id `536006` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Great Fortune

id `536006` · JP 強運 · internal 好运常在

Increases all allies' CRIT DMG by 30%. Does not stack.

> Increases all allies' CRIT DMG by 30%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536006002` **ChangeProperty** — 在场单位，暴击伤害提升30% · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `3000` | `1#3000\|2#0` |

