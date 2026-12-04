# Pamora — Kibo Arena

JP パモーラ · id `500296` · element Lightning, Wind · tier 4 · race Unique, Feather · role Burst

[← Pamora](../kibo/Pamora.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

<img src="../img/skill/tex_icon_petskill_504018_2.png" width="48" alt="">

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind bullet - damage — 20%-Wind attribute-Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50400511` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

## Thunder Dash — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500296_01_7.png" width="48" alt="">

id `50029620` · JP 雷霆の疾走 · internal 雷霆穿梭 · element Lightning

Increases this Kibo's CRIT Rate and rushes forward, dealing Lightning DMG to enemies and inflicting "Shock". "Shock": Taking a Lightning critical hit triggers 1 lightning bolt that deals Lightning DMG to the target.

> Increases this Kibo's CRIT Rate by 20% and rushes forward across the battlefield, dealing Lightning DMG equal to 567% of ATK to enemies and inflicting "Shock" for 6s. "Shock": When the bearer takes Lightning CRIT DMG, calls down 1 lightning bolt that deals Lightning DMG equal to 3% of the bearer's Max HP.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Electric-attribute generic - electrified state*

  duration: 6 s

  <details><summary>raw data</summary>

  element `500175024` (ConfigTBuffElementParams) · time 6000, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Electric-attribute generic - triggered when taking an Electric-attribute crit while electrified — Trigger lightning*
  - condition 8 with param 37
  - then applies element `500175026`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Electric-attribute generic - electrified triggers lightning damage — 3% max HP*

  duration: 6 s

  <details><summary>raw data</summary>

  element `500175025` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Electric-attribute generic - electrified triggers lightning damage — 3% max HP*

  duration: none · damage: 3% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `500175026` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Charge damage — 160%*

  duration: none · damage: 567% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500296104` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#56700\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Pamora - Exclusive - Crit Rate Up — Crit rate increased by 10%*

  duration: -1 (as stored) · amount: 2000

  <details><summary>raw data</summary>

  element `500296106` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020296` · JP 特性 · internal 雷羽

Dealing DMG to an enemy increases the Lightning DMG that enemy takes. Continuously restores this Kibo's Energy while off-field.

> Dealing DMG to an enemy increases the Lightning DMG it takes by 15% for 12s. While off-field, restores 25 Energy to this Kibo every second.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Immune to Charge*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  duration: -1 (as stored) · amount: 25

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`: **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  duration: 1 s

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Pamora - Attack Target Trigger — Apply Lightning Resistance Down to target*
  - then applies element `510202962`: **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Pamora - Lightning Element Resistance Down — 15%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202961` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Pamora - Lightning Element Resistance Down — 15%*

  duration: 12 s · amount: -1500

  <details><summary>raw data</summary>

  element `510202962` (ConfigTChangePropertyElementParams) · time 12000, combineType Cover, combineNumber 1, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|2#0\|7#10000`

  </details>
