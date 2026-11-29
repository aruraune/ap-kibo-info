# Composure

[← factors](README.md)

JP 冷静沈着 · id `533814` · rarity 6 · type Damage Boost

## Composure

id `533814` · JP 冷静沈着 · internal 沉稳扎实

Reduces this Kibo's Kibo Special Skill DMG by 7.5% and increases Break Efficiency by 250%.

> Reduces this Kibo's Kibo Special Skill DMG by 7.5% and increases Break Efficiency by 250%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533814001` **ChangeProperty** — 特技伤害-5% · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-500` | `1#-500\|2#0` |

- `533814002` **ChangeProperty** — 破韧效率+10% · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000` | `1#1000\|2#0` |

