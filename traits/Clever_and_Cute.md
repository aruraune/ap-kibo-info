# Clever and Cute

[← traits](README.md)

## Clever and Cute

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510151401` **ChangeProperty** — 幻灵 (登场时，攻击提升30%，持续5秒。) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `1400/10000` | `1#1400\|2#0` |

- `510151402` **ChangeProperty** — 幻灵 (登场时，破韧提升30%，持续5秒。) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `1400` | `1#1400\|2#0` |

## Kibo with this trait

- [Foley](../kibo/Foley.md) — fixed trait
- [Lindy](../kibo/Lindy.md) — fixed trait
- [Phantomfly](../kibo/Phantomfly.md) — fixed trait
- [Sharbit](../kibo/Sharbit.md) — fixed trait
- [Snowbow](../kibo/Snowbow.md) — fixed trait
- [Snowmy](../kibo/Snowmy.md) — fixed trait
- [Sugarcheep](../kibo/Sugarcheep.md) — fixed trait
- [Udda](../kibo/Udda.md) — fixed trait
