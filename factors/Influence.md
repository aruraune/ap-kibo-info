# Influence

[← factors](README.md)

JP 影響力 · id `533805` · rarity 6 · type Damage Boost

## Influence

id `533805` · JP 影響力 · internal 影响力

Increases allied Kibo Skill Cooldown Efficiency by 10% and Kibo Special Skill DMG by 20%. Does not stack.

> Increases allied Kibo Skill Cooldown Efficiency by 10% and Kibo Special Skill DMG by 20%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533805001` **ChangeProperty** — 全队奇波冷却缩减+4.0% · maxCount -1, combineType Cover, attributeID CD_SKILL, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-400/10000` | `1#-400\|2#0` |

- `533805002` **ChangeProperty** — 全队奇波特技伤害+3.0% · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `300` | `1#300\|2#0` |

