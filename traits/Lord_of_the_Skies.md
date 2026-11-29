# Lord of the Skies

[← traits](README.md)

## Lord of the Skies

id `5101617` · JP 天空の領主 · internal 天空领主

When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

> When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sky Lord — When using a skill, increase own defense penetration by 30%, lasting 16s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510161701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- `510161704`: no config asset
## Kibo with this trait

- [Griffa](../kibo/Griffa.md) — fixed trait
- [Griffon](../kibo/Griffon.md) — fixed trait
- [Wingriff](../kibo/Wingriff.md) — fixed trait
