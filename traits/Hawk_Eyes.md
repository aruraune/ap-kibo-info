# Hawk Eyes

[← traits](README.md)

## Hawk Eyes

id `5101220` · JP 鷹の眼 · internal 鹰眼

Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

> Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510122001` **ChangeProperty** — 鹰眼 (自身暴击率提升25%，破韧效率提高25%) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `550` | `1#550\|2#0` |

- `510122002` **ChangeProperty** — 鹰眼 (自身暴击率提升25%，破韧效率提高25%) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1300` | `1#1300\|2#0` |

## Kibo with this trait

- [Flammy](../kibo/Flammy.md) — fixed trait
- [Hawkle](../kibo/Hawkle.md) — fixed trait
- [Melppo](../kibo/Melppo.md) — fixed trait
- [Pamora](../kibo/Pamora.md) — fixed trait
- [Peachy](../kibo/Peachy.md) — fixed trait
- [Scarleck](../kibo/Scarleck.md) — fixed trait
- [Shurak](../kibo/Shurak.md) — fixed trait
- [Skyhawk](../kibo/Skyhawk.md) — fixed trait
