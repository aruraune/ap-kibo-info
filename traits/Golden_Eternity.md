# Golden Eternity

[← traits](README.md)

## Golden Eternity

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520184` · JP 黄金の永遠 · internal 黄金永恒

When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

> When its partner is downed, revives them and restores HP equal to 30% of this Kibo's base Max HP (up to 1 time per battle).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main buff*
  - then applies element `520184002`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main control character BUFF*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520184001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main control character BUFF*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520184002` (ConfigTBuffElementParams) · time -1, combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - main control character damage taken trigger*
  - chance roll: formula 274 `IF(self.CURRENT_HEALTH<Z,1,0)` → `IF(self.CURRENT_HEALTH<11,1,0)`
  - condition 8 with param 22
  - then applies element `520184005`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*
  - then applies element `520184011`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520184003` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*

  duration: 1 s

  <details><summary>raw data</summary>

  element `520184005` (ConfigTBuffElementParams) · time 1000, combineType Cover, frequency -1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - continuous heal trigger*
  - then applies element `520184008`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - Healing effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520184007` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - Healing effect*

  duration: none · damage: 30% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `520184008` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#3000\|2#0`

  </details>

- **Lock Hp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - HP lock effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520184006` (ConfigTLockHpElementParams) · combineType Cover, elementType LockHpElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - add again after main control character cooldown ends*
  - chance roll: formula 209 `IF(target.CURRENT_HEALTH/target.MAXHP[0]<Z/10000,1,0)` → `IF(target.CURRENT_HEALTH/target.MAXHP[0]<0/10000,1,0)`

  duration: 600 s

  <details><summary>raw data</summary>

  element `520184004` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: 60 s

  <details><summary>raw data</summary>

  element `520184011` (ConfigTImmuneElementParams) · combineType Cover, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - main control character BUFF*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510162502` (ConfigTBuffElementParams) · time -1, combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - main control character damage taken trigger*
  - chance roll: formula 211 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<25/10000,1,0)`
  - then applies element `510162505`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*
  - then applies element `510162504`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - add again after main control character cooldown ends*
  - then applies element `510162507`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510162503` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive trait - Golden Abundant Grain - recovery BUFF*

  duration: 5 s

  <details><summary>raw data</summary>

  element `510162505` (ConfigTBuffElementParams) · time 5000, combineType Cover, frequency -1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - add again after main control character cooldown ends*
  - chance roll: formula 209 `IF(target.CURRENT_HEALTH/target.MAXHP[0]<Z/10000,1,0)` → `IF(target.CURRENT_HEALTH/target.MAXHP[0]<0/10000,1,0)`

  duration: 600 s

  <details><summary>raw data</summary>

  element `510162504` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - remove main control character total BUFF*

  duration: 550 s

  <details><summary>raw data</summary>

  element `510162507` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Lock Hp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - early HP lock effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510162506` (ConfigTLockHpElementParams) · combineType Cover, elementType LockHpElement

  </details>

- **Lock Hp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive - Golden Abundant Grain - early HP lock effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520184009` (ConfigTLockHpElementParams) · combineType Cover, elementType LockHpElement

  </details>

## Kibo with this trait

- [Krisha](../kibo/Krisha.md) — fixed trait
