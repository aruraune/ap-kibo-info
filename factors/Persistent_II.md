# Persistent II

[← factors](README.md)

JP 粘り強い・優良 · id `532093` · rarity 4 · type Survivability

Mutates into: [Persistent III](Persistent_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Persistent II

id `532093` · JP 粘り強い・優良 · internal 坚韧·优良

Increases all allies' Healing Received by 2.5%.

> Increases all allies' Healing Received by 2.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532093003` **Damage** — 恢复2%最大生命 · maxCount 1, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*250)/10000` | `1#250\|2#0` |

## Kibo that list it

- [Camereus](../kibo/Camereus.md) — innate factor pool
- [Graintarg](../kibo/Graintarg.md) — innate factor pool
- [Grainy](../kibo/Grainy.md) — innate factor pool
- [Grenard](../kibo/Grenard.md) — innate factor pool
- [Homiro](../kibo/Homiro.md) — innate factor pool
- [Kikugi](../kibo/Kikugi.md) — innate factor pool
- [Rainel](../kibo/Rainel.md) — innate factor pool
- [Rainy](../kibo/Rainy.md) — innate factor pool
- [Tidalest](../kibo/Tidalest.md) — innate factor pool
- [Tsulief](../kibo/Tsulief.md) — innate factor pool
- [Tsumo](../kibo/Tsumo.md) — innate factor pool
- [Tsurnefi](../kibo/Tsurnefi.md) — innate factor pool
- [Tweech](../kibo/Tweech.md) — innate factor pool
- [Vindest](../kibo/Vindest.md) — innate factor pool
- [Woodel](../kibo/Woodel.md) — innate factor pool
- [Woody](../kibo/Woody.md) — innate factor pool
