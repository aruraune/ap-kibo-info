# Rational II

[← factors](README.md)

JP 理性・優良 · id `532090` · rarity 4 · type Survivability

Mutates into: [Rational III](Rational_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Rational II

id `532090` · JP 理性・優良 · internal 理性·优良

When this Kibo's HP drops below 50%, restores 4.9% of each ally's Max HP to that ally. Once per battle (1 time).

> When this Kibo's HP drops below 50%, restores 4.9% of each ally's Max HP to that ally. Once per battle (1 time).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532090002` **Damage** — 全队恢复4.9%最大生命 · maxCount 1, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*490)/10000` | `1#490\|2#0` |

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
