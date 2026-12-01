# Healing Glimmer

[← traits](README.md)

## Healing Glimmer

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101403` · JP 癒しの微光 · internal 治愈微光

After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

> After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Spreading Nectar — After casting a special skill, restore HP to the whole team equal to 20% of own ATK.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510140302`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Restore HP to all allies equal to 20% of own Attack*
  - then applies element `510140302`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Restore HP to all allies equal to 20% of own Attack*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510140301` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Restore HP to all allies equal to 20% of own Attack*

  duration: none · damage: 27% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510140302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2700\|2#0`

  </details>

## Kibo with this trait

- [Fiar](../kibo/Fiar.md) — fixed trait
- [Picarin](../kibo/Picarin.md) — fixed trait
- [Speekle](../kibo/Speekle.md) — fixed trait
