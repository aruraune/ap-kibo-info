# Goldleaf Oni — Kibo Arena

JP 薄金鬼 · id `500639` · element Dark, Fire · tier 5 · race Fantasy, Spirit · role Support

[← Goldleaf Oni](../kibo/Goldleaf_Oni.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

<img src="../img/skill/tex_icon_petskill_509001_9.png" width="48" alt="">

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Fireball (Dark) - damage — 20% - Dark - Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `509001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Explosive Fireball — Skill

<img src="../img/skill/tex_icon_petskill_501016_1.png" width="48" alt="">

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flame Bomb - damage — 160%-Fire attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50100311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Barrage - Damage — 35% - fire attribute - magic*

  duration: none · damage: 35% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `50701316` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Hellfire Slash Combo — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500639_01_9.png" width="48" alt="">

id `50063905` · JP 獄炎連斬 · internal 【擂台】狱火一闪 · element Dark

Releases a burst of energy that strikes nearby enemies and inflicts "Bind". Then slashes enemies, dealing Dark DMG and increasing the Dark DMG they take. Deals heavy additional Dark DMG to enemies with at least 10 stacks of "Corrosion". "Bind": The target cannot move. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> Releases energy around self, inflicting "Bind" on enemies for 5s. Slashes enemies for up to 257% of ATK as Dark DMG and increases their Dark DMG Taken by 20% for 16s. Finishes by releasing a blade of energy that deals up to 121% of ATK as Dark DMG. On hit, if the enemy has at least 10 stacks of "Corrosion", removes all "Corrosion" stacks and deals DMG equal to 25% of the enemy's Max HP. "Bind": The target cannot move. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is True DMG (max 20 stacks, lasts 10s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Goldleaf Oni exclusive: Bind — Briefly bind*

  duration: 5 s

  <details><summary>raw data</summary>

  element `500639001` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Goldleaf Oni: Fire Ring damage — 35%*

  duration: none · damage: 121% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500639009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12100\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE set to** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Goldleaf Oni: Reduces target's Dark resistance*

  duration: 16 s · amount: -0.2

  <details><summary>raw data</summary>

  element `500639023` (ConfigTChangePropertyElementParams) · maxCount 9999, time 16000, combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Goldleaf Oni: Slash damage — 56%*

  duration: none · damage: 68% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500639011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6800\|2#0\|7#10000`

  </details>

- **Trigger**
  *Developer note (machine-translated): [Arena] Goldleaf Oni: Detonate max-stack Corrosion — Attacks consume Corrosion to add damage*
  - chance roll: formula 1001 `IF(target.ELEMENT_LAYERS[F]>E,G,0)` → `IF(target.ELEMENT_LAYERS[500360317]>9,10000,0)`
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `500639016`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Goldleaf Oni: Consume [Corrosion]*
  - then applies element `500639017`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Goldleaf Oni detonation damage — 200% of target's max HP*

  duration: 2 s

  <details><summary>raw data</summary>

  element `500639015` (ConfigTTriggerElementParams) · combineNumber 1, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Goldleaf Oni: Consume [Corrosion]*

  duration: 0.001 s

  <details><summary>raw data</summary>

  element `500639016` (ConfigTImmuneElementParams) · combineType Cover, combineNumber 1, elementType ImmuneElement

  duration: formula 1 `G/10000` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion — Within 10s, deals 0.4% max HP damage per second, 20% of which is true damage*

  duration: 10 s

  <details><summary>raw data</summary>

  element `500360317` (ConfigTBuffElementParams) · time 10000, combineType Overlying, combineNumber 20, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion base trigger — Triggers once every 1s*
  - then applies element `500360321`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Corrosion damage - non-true damage — Damage of 0.32% max HP*
  - then applies element `500360322`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Corrosion damage - true damage — True damage of 0.08% max HP*

  duration: 114.514 s

  <details><summary>raw data</summary>

  element `500360320` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - non-true damage — Damage of 0.32% max HP*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*32/10000`

  <details><summary>raw data</summary>

  element `500360321` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - true damage — True damage of 0.08% max HP*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*8/10000`

  <details><summary>raw data</summary>

  element `500360322` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Goldleaf Oni detonation damage — 200% of target's max HP*

  duration: none · damage: 25% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500639017` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#2500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Goldleaf Oni: Final finishing slash damage — 105%*

  duration: none · damage: 121% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500639012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12100\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600024` FreezeFrame, `500639006` FreezeFrame

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `510200639` · JP 特性 · internal 薄金鬼特性

When an attack hits an enemy, has a chance to inflict "Corrosion". Continuously restores this Kibo's Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> On hit, has a 30% chance to inflict 1 stack of "Corrosion" on enemies. While off-field, restores 25 Energy to this Kibo per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is True DMG (lasts 10s, max 20 stacks).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] - chance to apply Corrosion on attack — On attack hit, 30% chance to inject Corrosion into the target*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>7000,1,0)` = **29.99%** chance
  - condition 4 with param 1
  - then applies element `500360317`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Corrosion — Within 10s, deals 0.4% max HP damage per second, 20% of which is true damage*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510206391` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion — Within 10s, deals 0.4% max HP damage per second, 20% of which is true damage*

  duration: 10 s

  <details><summary>raw data</summary>

  element `500360317` (ConfigTBuffElementParams) · time 10000, combineType Overlying, combineNumber 20, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion base trigger — Triggers once every 1s*
  - then applies element `500360321`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Corrosion damage - non-true damage — Damage of 0.32% max HP*
  - then applies element `500360322`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Arena] Corrosion damage - true damage — True damage of 0.08% max HP*

  duration: 114.514 s

  <details><summary>raw data</summary>

  element `500360320` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - non-true damage — Damage of 0.32% max HP*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*32/10000`

  <details><summary>raw data</summary>

  element `500360321` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - true damage — True damage of 0.08% max HP*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*8/10000`

  <details><summary>raw data</summary>

  element `500360322` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

  </details>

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
