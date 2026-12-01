# Interwoven Bonds

[← traits](README.md)

## Interwoven Bonds

id `520189` · JP 繋がる縁 · internal 缘聚

Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

> Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Trigger — After casting ultimate or normal skill, stack 1 layer of [Bond]*
  - condition 11 with param 13
  - condition 11 with param 15
  - then applies element `520174004`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff*
  - then applies element `520174004`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174004` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 9, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] Effect - Fire Attribute Damage Increase — 0.3% + (0.18% per 100 own Tuning Strength), up to 3%*

  duration: -1 (as stored) · amount: min(300, 30 + 18% of base MASTERY[4] of source)

  <details><summary>raw data</summary>

  element `520174002` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>0,10000,0)`
  - then applies element `520174009`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*
  - then applies element `520174006`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174005` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174009` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>3,10000,0)`
  - then applies element `520174010`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*
  - then applies element `520174007`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174006` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174010` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (1-3 stacks)*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `520174015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*
  - condition 13 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>6,10000,0)`
  - then applies element `520174011`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*
  - then applies element `520174008`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174007` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174011` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (4-6 stacks)*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `520174016` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>8,10000,0)`
  - then applies element `520174012`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] buff*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174008` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] buff*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174012` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed!] Effect - Fire Attribute Damage Increase — 5%*

  duration: -1 (as stored) · amount: 500

  <details><summary>raw data</summary>

  element `520174003` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Trigger (Visual) — After casting ultimate or normal skill, add trigger depending on situation*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174013` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - bond-formed tail visual trigger - Qihua Spirit Fox*
  - condition 7 with param 520174012
  - then applies element `520174022`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] tail visual - Qihua Spirit Fox*
  - then applies element `520174026`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - bond-formed switch ultimate sub-skill - Qihua Spirit Fox — Switch to enhanced form*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174019` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] tail visual - Qihua Spirit Fox*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174022` (ConfigTBuffElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - bond-formed switch ultimate sub-skill - Qihua Spirit Fox — Switch to enhanced form*

  duration: 16 s

  <details><summary>raw data</summary>

  element `520174026` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

## Kibo with this trait

- [Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) — fixed trait
