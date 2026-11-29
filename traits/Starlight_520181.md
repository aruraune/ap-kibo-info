# Starlight

[← traits](README.md)

## Starlight

id `520181` · JP 星灯り · internal 星光

Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

> Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Encapsulation — Contains 5 buffs*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 1 — Apply Charge 2 to self 20s after entering combat*
  - then applies element `520181003`
  - then applies element `520181004`
  - then applies element `520181008`
  - then applies element `520181009`
  - then applies element `500753055`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181002` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Attach trail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181003` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `520181004` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach trail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181005` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181006` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181007` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181008` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181009` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500753055` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 2 — Apply Charge 3 to self 40s after entering combat*
  - then applies element `520181011`
  - then applies element `520181012`
  - then applies element `520181013`
  - then applies element `520181014`
  - then applies element `500753056`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181010` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Attach trail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181011` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `520181012` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181013` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520181014` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500753056` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

## Kibo with this trait

- [Starmy of the Perishing Light](../kibo/Starmy_of_the_Perishing_Light.md) — fixed trait
