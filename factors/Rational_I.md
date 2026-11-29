# Rational I

[← factors](README.md)

JP 理性・普通 · id `532089` · rarity 3 · type Survivability

Mutates into: [Rational II](Rational_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Rational I

id `532089` · JP 理性・普通 · internal 理性·普通

When this Kibo's HP falls below 50%, heals all allies for 3.3% of their respective Max HP (up to 1 time per battle).

> When this Kibo's HP falls below 50%, heals all allies for 3.3% of their respective Max HP (up to 1 time per battle).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532089002` **Damage** — 全队恢复3.3%最大生命 · maxCount 1, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*330)/10000` | `1#330\|2#0` |

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
