# Thick Fur

[← traits](README.md)

## Thick Fur

id `5101105` · JP 厚い毛皮 · internal 厚实毛发

This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

> This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510110501` **ChangeProperty** — 火属性受伤增加30% (火属性受伤增加30%) · maxCount -1, combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-600` | `1#-600\|2#0` |

- `510110502` **ChangeProperty** — 雷属性受伤增加30% · maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-600` | `1#-600\|2#0` |

- `510110503` **ChangeProperty** — 其他伤害减免增加20%-风 · maxCount -1, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0` |

## Kibo with this trait

- [Camereus](../kibo/Camereus.md) — fixed trait
- [Gadori](../kibo/Gadori.md) — fixed trait
- [Gayak](../kibo/Gayak.md) — fixed trait
- [Kikugi](../kibo/Kikugi.md) — fixed trait
