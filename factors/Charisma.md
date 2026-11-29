# Charisma

[← factors](README.md)

JP カリスマ · id `533808` · rarity 6 · type Damage Boost

## Charisma

id `533808` · JP カリスマ · internal 领袖风范

Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

> Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533808001` **ChangeProperty** — 全队奇波攻击力+1.4% · maxCount -1, combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `140/10000` | `1#140\|2#0` |

- `533808002` **ChangeProperty** — 全队奇波伤害增幅+2.0% · maxCount -1, combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `200` | `1#200\|2#0` |

