# Flammable Body

[← traits](README.md)

## Flammable Body

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101226` · JP 引火体質 · internal 引火体质

Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

> Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ignite — Special skill damage has a 30% chance to apply Burn.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>9000,1,0)` = **9.99%** chance
  - then applies element `14002`: **Dot Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Dot damage generic burn*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510122601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Dot Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dot damage generic burn*

  duration: 16 s · damage per tick: 4% of current ATK[0] of self
  ticks every 1 s

  <details><summary>raw data</summary>

  element `14002` (ConfigTDotDamageElementParams) · maxCount -1, dotTimeType LoopTimeEvent, timeInterval 1000, time 16000, combineType Cover, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage per tick: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## Kibo with this trait

- [Chofuko](../kibo/Chofuko.md) — fixed trait
- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — fixed trait
- [Fireraga](../kibo/Fireraga.md) — fixed trait
- [Flame Raga](../kibo/Flame_Raga.md) — fixed trait
- [Leoburn](../kibo/Leoburn.md) — fixed trait
- [Melareed](../kibo/Melareed.md) — fixed trait
- [Monya](../kibo/Monya.md) — fixed trait
