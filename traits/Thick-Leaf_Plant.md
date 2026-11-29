# Thick-Leaf Plant

[← traits](README.md)

## Thick-Leaf Plant

id `5101219` · JP 厚葉の植物 · internal 大叶植物

After using a Kibo Special Skill, recovers 14% of this Kibo's Max HP and increases ATK by 20% for 6s.

> After using a Kibo Special Skill, recovers 14% of this Kibo's Max HP and increases ATK by 20% for 6s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510121902` **ChangeProperty** — 攻击提高20%，持续6秒； · maxCount -1, combineType Cover, frequency 999999, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 6 s | `2000/10000` | `1#2000\|2#0` |

- `510121903` **Damage** — 恢复20%最大生命值 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*1400)/10000` | `1#1400\|2#0` |

## Kibo with this trait

- [Birdling](../kibo/Birdling.md) — fixed trait
- [Birdling](../kibo/Birdling_500297.md) — fixed trait
- [Cabbird](../kibo/Cabbird.md) — fixed trait
- [Cabbird](../kibo/Cabbird_500298.md) — fixed trait
