# Selfless I

[← factors](README.md)

JP 無私・普通 · id `532065` · rarity 3 · type Damage Boost

Mutates into: [Selfless II](Selfless_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Selfless I

id `532065` · JP 無私・普通 · internal 无私·普通

Reduces this Kibo's CRIT Rate and EX CRIT Rate by 2% and increases all allies' Break Efficiency by 3%.

> Reduces this Kibo's CRIT Rate and EX CRIT Rate by 2% and increases all allies' Break Efficiency by 3%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532065001` **ChangeProperty** — 暴击率下降5% · maxCount -1, combineType Cover, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-200` | `1#-200\|2#0` |

- `532065002` **ChangeProperty** — 超限会心下降5% · maxCount -1, combineType Cover, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-200` | `1#-200\|2#0` |

- `532065003` **ChangeProperty** — 全队break效率提高5% · maxCount -1, combineType Coexist, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `300` | `1#300\|2#0` |

## Kibo that list it

- [Bluda](../kibo/Bluda.md) — innate factor pool
- [Blue Signa](../kibo/Blue_Signa.md) — innate factor pool
- [Chofuko](../kibo/Chofuko.md) — innate factor pool
- [Chonoko](../kibo/Chonoko.md) — innate factor pool
- [Fireraga](../kibo/Fireraga.md) — innate factor pool
- [Flame Raga](../kibo/Flame_Raga.md) — innate factor pool
- [Garlicbird](../kibo/Garlicbird.md) — innate factor pool
- [Garlicfluff](../kibo/Garlicfluff.md) — innate factor pool
- [Yellow Albi](../kibo/Yellow_Albi.md) — innate factor pool
- [Yellowda](../kibo/Yellowda.md) — innate factor pool
