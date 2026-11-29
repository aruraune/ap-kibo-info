# Inspiring Grain

[← traits](README.md)

## Inspiring Grain

id `5101405` · JP 鼓舞の穀粒 · internal 振奋谷粒

When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

> When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510140502` **ChangeProperty** — 并获得暴击提升10%，持续5秒； · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `400` | `1#400\|2#0` |

- `510140503` **Damage** — 搭档及自身恢复25%最大生命值 · maxCount -1, combineType Coexist, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*1500)/10000` | `1#1500\|2#0` |

## Kibo with this trait

- [Graintarg](../kibo/Graintarg.md) — fixed trait
- [Grainy](../kibo/Grainy.md) — fixed trait
- [Grenard](../kibo/Grenard.md) — fixed trait
