# Altruistic II

[← factors](README.md)

JP 博愛・優良 · id `532102` · rarity 4 · type Survivability

Mutates into: [Altruistic III](Altruistic_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Altruistic II

id `532102` · JP 博愛・優良 · internal 博爱·优良

When this Kibo uses its Kibo Special Skill, restores 1.5% of all allies' respective Max HP.

> When this Kibo uses its Kibo Special Skill, restores 1.5% of all allies' respective Max HP.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 2% Max HP to all allies*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1.5% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `532102002` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#150\|2#0`

  </details>

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
