# Radiva — Kibo Arena

JP ラディーバ · id `500168` · element Lightning · tier 5 · race Unique, Beast · role Support

[← Radiva](../kibo/Radiva.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

<img src="../img/skill/tex_icon_petskill_507001_7.png" width="48" alt="">

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Lightning Orb - damage — 20%-Lightning element-Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `507002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Explosive Lightning Shot — Skill

<img src="../img/skill/tex_icon_petskill_507004_7.png" width="48" alt="">

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Lightning element) - damage — 160%-Lightning element-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `507001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Flash of Thunder — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500168_01_7.png" width="48" alt="">

id `50016804` · JP 雷霆の閃撃 · internal 雷霆闪击 · element Lightning

Dashes forward and calls down lightning, dealing Lightning DMG.

> Charges forward 3 times, dealing Lightning DMG equal to 144% of ATK per 1 charge. Then channels lightning to attack enemies ahead, dealing up to 537% of ATK as Lightning DMG.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Special** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Untargetable State*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `500168005` (ConfigTSpecialElementParams) · time -1, combineType Cover, elementType SpecialElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive — Radiva dash — 20%*

  duration: none · damage: 144% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500168011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Azaley Thunder First Strike — 20%*

  duration: none · damage: 537% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500168013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#53700\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Radiva - Knockback*

  duration: 0.25 s

  <details><summary>raw data</summary>

  element `500168015` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Lightning resistance down 2 — Lightning resistance down [1.82%], lasts 16s*

  duration: 16 s · amount: 14000

  <details><summary>raw data</summary>

  element `500168012` (ConfigTChangePropertyElementParams) · time 16000, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#14000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Azaley Thunder multi-hit — 20%*

  duration: none · damage: 70% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500168014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7000\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600015` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `5102168` · JP 特性 · internal 霆羽

On first deployment, increases this Kibo's CRIT Rate and CRIT DMG.

> On first deployment, increases this Kibo's CRIT Rate by 10% and CRIT DMG by 20% for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Thunderfeather Beast trait trigger*
  - then applies element `510216802`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Crit increase 15%*
  - then applies element `510216803`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Crit damage increase 50%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510216804` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Crit increase 15%*

  duration: 15 s · amount: 1000

  <details><summary>raw data</summary>

  element `510216802` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Crit damage increase 50%*

  duration: 15 s · amount: 2000

  <details><summary>raw data</summary>

  element `510216803` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
