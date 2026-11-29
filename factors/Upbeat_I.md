# Upbeat I

[← factors](README.md)

JP 明朗・普通 · id `532080` · rarity 3 · type Damage Boost

Mutates into: [Upbeat II](Upbeat_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Upbeat I

id `532080` · JP 明朗・普通 · internal 开朗·普通

Increases all allies' ATK by 1%, CRIT Rate by 1%, and CRIT DMG by 1.5%.

> Increases all allies' ATK by 1%, CRIT Rate by 1%, and CRIT DMG by 1.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532080001` **ChangeProperty** — 辅-追破Ⅰ (全队攻击+1%) · maxCount -1, combineType Coexist, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `100/10000` | `1#100\|2#0` |

- `532080002` **ChangeProperty** — 辅-追破Ⅰ (全队攻暴击+2%) · maxCount -1, combineType Coexist, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `100` | `1#100\|2#0` |

- `532080003` **ChangeProperty** — 辅-追破Ⅰ (全队暴伤+1.5%) · maxCount -1, combineType Coexist, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `150` | `1#150\|2#0` |

## Kibo that list it

- [Browdy](../kibo/Browdy.md) — innate factor pool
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
