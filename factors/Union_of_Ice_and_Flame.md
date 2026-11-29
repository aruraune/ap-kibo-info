# Union of Ice and Flame

[← factors](README.md)

JP 氷炎の融合 · id `536021` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Union of Ice and Flame

id `536021` · JP 氷炎の融合 · internal 冰火交融

While holding a Fire Mark, increases this Kibo's CRIT Rate by 7%. While holding an Ice Mark, increases this Kibo's ATK by 7%.

> While holding a Fire Mark, increases this Kibo's CRIT Rate by 7%. While holding an Ice Mark, increases this Kibo's ATK by 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536021001` **ChangeProperty** — 冰火双雄 (拥有火调谐时，暴击增加5%) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0` |

- `536021002` **ChangeProperty** — 冰火双雄 (拥有冰调谐时攻击力提高5%) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500/10000` | `1#500\|2#0` |

