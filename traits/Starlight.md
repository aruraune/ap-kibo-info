# Starlight

[← traits](README.md)

## Starlight

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520180` · JP 星灯り · internal 星光

Gains 1 stack of "Starlight" every 20s, up to 2 stacks. Each 1 stack of "Starlight" adds 3 starlight projectiles when using a Kibo Special Skill. After using the Kibo Special Skill, removes all "Starlight".

> Gains 1 stack of "Starlight" every 20s, up to 2 stacks. Each 1 stack of "Starlight" adds 3 starlight projectiles when using a Kibo Special Skill. After using the Kibo Special Skill, removes all "Starlight".

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight (small) - encapsulation — Contains 3 buffs*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520180001` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Hang bell effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520180002` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 1 — Apply Charge 2 to self 20s after entering combat*
  - then applies element `520180003`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*
  - then applies element `520180006`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*
  - then applies element `500117007`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520180009` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520180003` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `520180006` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `500117007` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 2 — Apply Charge 3 to self 40s after entering combat*
  - then applies element `520180004`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*
  - then applies element `520180007`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*
  - then applies element `500117008`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520180008` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520180004` (ConfigTBuffElementParams) · time -1, combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*

  duration: 0.3 s

  <details><summary>raw data</summary>

  element `520180007` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `500117008` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

## Kibo with this trait

- [Kirami](../kibo/Kirami.md) — fixed trait
