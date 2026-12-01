# Rending Claws

[← traits](README.md)

## Rending Claws

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101204` · JP 引き裂きの爪 · internal 撕裂之爪

When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

> When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rending Claw — 20% chance on hit to deal additional 10% ATK non-elemental damage*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8000,1,0)` = **19.99%** chance
  - then applies element `510120402`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): 20% chance to deal additional 10% ATK non-elemental damage*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510120401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 20% chance to deal additional 10% ATK non-elemental damage*

  duration: none · damage: 46% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510120402` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4600\|2#0`

  </details>

## Kibo with this trait

- [Azaley](../kibo/Azaley.md) — fixed trait
- [Maefon](../kibo/Maefon.md) — fixed trait
- [Maewolf](../kibo/Maewolf.md) — fixed trait
- [Nyahoo](../kibo/Nyahoo.md) — fixed trait
- [Owlnighter](../kibo/Owlnighter.md) — fixed trait
- [Shwoof](../kibo/Shwoof.md) — fixed trait
