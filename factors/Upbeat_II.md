# Upbeat II

[← factors](README.md)

JP 明朗・優良 · id `532081` · rarity 4 · type Damage Boost

Mutates into: [Upbeat III](Upbeat_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Upbeat II

id `532081` · JP 明朗・優良 · internal 开朗·优良

Increases all allies' ATK by 2%, CRIT Rate by 1.5%, and CRIT DMG by 2%.

> Increases all allies' ATK by 2%, CRIT Rate by 1.5%, and CRIT DMG by 2%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532081001` **ChangeProperty** — 辅-追破Ⅱ (全队攻击+2%) · maxCount -1, combineType Coexist, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `200/10000` | `1#200\|2#0` |

- `532081002` **ChangeProperty** — 辅-追破Ⅱ (全队攻暴击+1.5%) · maxCount -1, combineType Coexist, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `150` | `1#150\|2#0` |

- `532081003` **ChangeProperty** — 辅-追破Ⅱ (全队暴伤+2%) · maxCount -1, combineType Coexist, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `200` | `1#200\|2#0` |

## Kibo that list it

- [Browdy](../kibo/Browdy.md) — innate factor pool
- [Bunbun](../kibo/Bunbun.md) — innate factor pool
- [Cobaltag](../kibo/Cobaltag.md) — innate factor pool
- [Fidro](../kibo/Fidro.md) — innate factor pool
- [Firock](../kibo/Firock.md) — innate factor pool
- [Flattail](../kibo/Flattail.md) — innate factor pool
- [Foundy](../kibo/Foundy.md) — innate factor pool
- [Fulief](../kibo/Fulief.md) — innate factor pool
- [Fumo](../kibo/Fumo.md) — innate factor pool
- [Furnefi](../kibo/Furnefi.md) — innate factor pool
- [Gadori](../kibo/Gadori.md) — innate factor pool
- [Gayak](../kibo/Gayak.md) — innate factor pool
- [Heidi](../kibo/Heidi.md) — innate factor pool
- [Kinoka](../kibo/Kinoka.md) — innate factor pool
- [Kronek](../kibo/Kronek.md) — innate factor pool
- [Larappo](../kibo/Larappo.md) — innate factor pool
- [Larati](../kibo/Larati.md) — innate factor pool
- [Leafo](../kibo/Leafo.md) — innate factor pool
- [Melomey](../kibo/Melomey.md) — innate factor pool
- [Radiva](../kibo/Radiva.md) — innate factor pool
- [Rafau](../kibo/Rafau.md) — innate factor pool
- [Reemo](../kibo/Reemo.md) — innate factor pool
- [Rulief](../kibo/Rulief.md) — innate factor pool
- [Rulnefi](../kibo/Rulnefi.md) — innate factor pool
- [Sapitz](../kibo/Sapitz.md) — innate factor pool
- [Sapphiras](../kibo/Sapphiras.md) — innate factor pool
