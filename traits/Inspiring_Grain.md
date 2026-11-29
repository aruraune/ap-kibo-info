# Inspiring Grain

[← traits](README.md)

## Inspiring Grain

id `5101405` · JP 鼓舞の穀粒 · internal 振奋谷粒

When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

> When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): and gain +10% Crit Rate for 5s;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 5 s | 400 |

  <details><summary>raw data</summary>

  element `510140502` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#400\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Partner and self restore 25% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `510140503` (ConfigTDamageElementParams) · maxCount -1, combineType Coexist, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

## Kibo with this trait

- [Graintarg](../kibo/Graintarg.md) — fixed trait
- [Grainy](../kibo/Grainy.md) — fixed trait
- [Grenard](../kibo/Grenard.md) — fixed trait
