# Warrior's Honor

[← factors](README.md)

JP 武人の誉れ · id `536015` · rarity 5 · type Special Effects

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Warrior's Honor

id `536015` · JP 武人の誉れ · internal 武德

Increases this Kibo's Skill Cooldown Efficiency and CRIT Rate by 7.5%.

> Increases this Kibo's Skill Cooldown Efficiency and CRIT Rate by 7.5%.

**Stat bonus**

- **CRI +750** (暴击率) — `skillsub_attrup` `7#750`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **CD_SKILL +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Agile Colossus — Cooldown reduction and crit rate increased by 25%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -7.5% |

  <details><summary>raw data</summary>

  element `536015001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CD_SKILL, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

