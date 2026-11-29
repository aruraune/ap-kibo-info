# Acidic Fluids

[← traits](README.md)

## Acidic Fluids

id `5101319` · JP 強酸の体液 · internal 强酸体液

Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

> Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **BREAK_VALUE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Reduce target's toughness by 100% of own toughness-break value per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -10000 |

  <details><summary>raw data</summary>

  element `510131902` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency 1, attributeID BREAK_VALUE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-10000\|2#0`

  </details>

## Kibo with this trait

- [Cheeky](../kibo/Cheeky.md) — fixed trait
- [Cheshabat](../kibo/Cheshabat.md) — fixed trait
- [Drogeco](../kibo/Drogeco.md) — fixed trait
- [Followg](../kibo/Followg.md) — fixed trait
- [Titterbat](../kibo/Titterbat.md) — fixed trait
