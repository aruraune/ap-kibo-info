# Starlight

[← traits](README.md)

## Starlight

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520181` · JP 星灯り · internal 星光

Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

> Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Encapsulation — Contains 5 buffs*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181001` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 1 — Apply Charge 2 to self 20s after entering combat*
  - then applies element `520181003`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Attach trail effect*
  - then applies element `520181004`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*
  - then applies element `520181008`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*
  - then applies element `520181009`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*
  - then applies element `500753055`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181002` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Attach trail effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181003` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `520181004` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach trail effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181005` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Hang bell effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181006` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach tail effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181007` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181008` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181009` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `500753055` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 2 — Apply Charge 3 to self 40s after entering combat*
  - then applies element `520181011`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Attach trail effect*
  - then applies element `520181012`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*
  - then applies element `520181013`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*
  - then applies element `520181014`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*
  - then applies element `500753056`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181010` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Attach trail effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181011` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `520181012` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181013` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520181014` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `500753056` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

## Kibo with this trait

- [Starmy of the Perishing Light](../kibo/Starmy_of_the_Perishing_Light.md) — fixed trait
