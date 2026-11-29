# Wild

[← factors](README.md)

JP ワイルド · id `533812` · rarity 6 · type Damage Boost

## Wild

id `533812` · JP ワイルド · internal 狂野心性

Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

> Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533812002` **Damage** — 消耗4%当前生命值 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*-400)/10000` | `1#-400\|2#0` |

- `533812003` **ChangeProperty** — 特技伤害提高15% · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1500` | `1#1500\|2#0` |

