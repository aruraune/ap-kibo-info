# Luporime — Kibo Arena

JP フィンヴォルフ · id `500022` · element Ice · tier 4 · race Unique, Beast · role Attack

[← Luporime](../kibo/Luporime.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

<img src="../img/skill/tex_icon_petskill_503004_5.png" width="48" alt="">

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ice Spike - Damage — 20% - Ice Attribute - Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `503001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Ice Spear — Skill

<img src="../img/skill/tex_icon_petskill_503007_5.png" width="48" alt="">

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Ice Attribute) - Damage — 160% - Ice Attribute - Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50300311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Frost Blade — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500021_02_5.png" width="48" alt="">

id `50002208` · JP フロストブレード · internal 冰霜刃 · element Ice

Sweeps the area ahead, dealing Ice DMG to enemies.

> Sweeps the area ahead, dealing up to 657% of ATK as Ice DMG to enemies.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Luporime-exclusive 1-Frost Blade Sweep damage — 35%*

  duration: none · damage: 657% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500022070` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#65700\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`500022068` FreezeFrame, `500022069` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `5102022` · JP 特性 · internal 霜咬

Inflicts "Chill" when dealing DMG to an enemy. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Dealing DMG to an enemy inflicts 3 stacks of "Chill" (cooldown: 0.2s). "Chill": At 10 stacks, becomes "Freeze". "Freeze": The target cannot act.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ice Speed Wolf - Attack triggers Freeze trigger*
  - then applies element `50300007`: **Layer Control** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Final] Ice Attribute Generic - Inject 3 stacks of Freeze ailment accumulation*
  - then applies element `50300002`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Final] Ice Attribute Generic - Trigger on detecting Freeze ailment accumulation stacks*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202202` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Inject 3 stacks of Freeze ailment accumulation*

  duration: none

  <details><summary>raw data</summary>

  element `50300007` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze ailment accumulation*

  duration: 10 s

  <details><summary>raw data</summary>

  element `50300001` (ConfigTBuffElementParams) · maxCount -1, time 10000, combineType Overlying, combineNumber 10, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Trigger on detecting Freeze ailment accumulation stacks*
  - condition 7 with param 50300001
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[50300001]>9,10000,0)`
  - then applies element `50300003`: **Buff** · re-apply: mutually exclusive (互斥) — *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze buff - 3s - has floating text — Encapsulate buff icon, Freeze ailment cleanse, Freeze control effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `50300002` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze buff - 3s - has floating text — Encapsulate buff icon, Freeze ailment cleanse, Freeze control effect*

  duration: 3 s

  <details><summary>raw data</summary>

  element `50300003` (ConfigTBuffElementParams) · maxCount -1, time 3000, combineType MutuallyExclusive, combineNumber 1, elementType BuffElement

  </details>

- **Control** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze effect - 3s (has floating text)*

  duration: 3 s

  <details><summary>raw data</summary>

  element `50300012` (ConfigTControlElementParams) · combineType Block, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Cleanse all + immunity to Freeze ailment accumulation*

  duration: 4 s

  <details><summary>raw data</summary>

  element `50300004` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>
