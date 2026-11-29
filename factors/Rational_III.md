# Rational III

[← factors](README.md)

JP 理性・卓越 · id `532091` · rarity 5 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Rational III

id `532091` · JP 理性・卓越 · internal 理性·卓越

When this Kibo's HP drops below 50%, restores 6.6% of each ally's Max HP to that ally. Once per battle (1 time).

> When this Kibo's HP drops below 50%, restores 6.6% of each ally's Max HP to that ally. Once per battle (1 time).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532091002` **Damage** — 全队恢复6.6%最大生命 · maxCount 1, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*660)/10000` | `1#660\|2#0` |

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
