# Weakness

[← factors](README.md)

JP 脱力 · id `531069` · rarity 1 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Weakness

id `531069` · JP 脱力 · internal 脱力

After using a Kibo Special Skill, reduces CRIT Rate by 1.7% for 8s.

> After using a Kibo Special Skill, reduces CRIT Rate by 1.7% for 8s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Factor trigger - ultimate - crit rate — Crimson*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `53106902`: **CRI flat +** · re-apply: coexist (共存) — *Developer note (machine-translated): Factor effect - ultimate - crit rate - X — Crimson*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `53106901` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Factor effect - ultimate - crit rate - X — Crimson*

  duration: 8 s · amount: -170

  <details><summary>raw data</summary>

  element `53106902` (ConfigTChangePropertyElementParams) · time 8000, combineType Coexist, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-170\|2#0\|7#10000`

  </details>

