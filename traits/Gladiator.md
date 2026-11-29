# Gladiator

[← traits](README.md)

## Gladiator

id `5101614` · JP 剣闘士 · internal 角斗者

Increases this Kibo's ATK by 10% when dealing DMG to a boss.

> Increases this Kibo's ATK by 10% when dealing DMG to a boss.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510161401` **ChangeProperty** — 对首领敌人，造成伤害时攻击提高10% · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000/10000` | `1#1000\|2#0` |

## Kibo with this trait

- [Giganshaula](../kibo/Giganshaula.md) — fixed trait
