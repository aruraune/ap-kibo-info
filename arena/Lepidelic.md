# Lepidelic — Kibo Arena

JP ハルシヨン · id `500045` · element Wind, Light · tier 5 · race Fantasy, Spirit · role Attack

[← Lepidelic](../kibo/Lepidelic.md) · [arena index](README.md)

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

## Light Orb Follow-Up — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508011_8.png" width="48" alt="">

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Big Light Orb-Damage — 160%-Light Attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `508005101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Lepidelic's Wing Dust — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500045_01_2.png" width="48" alt="">

id `500045109` · JP ハルシヨンの燐粉 · internal 幻蝶磷粉 · element Wind

Releases pollen, dealing Wind DMG and removing all "Corrosion" stacks from nearby Kibo. Based on the number of stacks removed, deals Wind DMG to enemy Kibo and heals allied Kibo. "Corrosion": Deals Non-elemental DMG and True DMG to the bearer every second. Stacks.

> Releases pollen, dealing Wind DMG equal to 204% of ATK and removing all "Corrosion" stacks from nearby Kibo. Per 1 stack removed, deals Wind DMG equal to 24% of ATK to enemy Kibo and restores HP to allied Kibo equal to 12% of ATK. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the bearer's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Phantom Butterfly Base Damage — 35%*

  duration: none · damage: 204% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500045040` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Phantom Butterfly-Damage based on enemy [Corrosion] stacks*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2400/10000`

  <details><summary>raw data</summary>

  element `500045039` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2400\|2#0\|7#10000\|8#500360317\|9#2400`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Halcy - Clear Corrosion*

  duration: 0.1 s

  <details><summary>raw data</summary>

  element `500045041` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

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
  *Developer note (machine-translated): [Arena] Phantom Butterfly-Healing based on ally [Corrosion] stacks*

  duration: none · damage: `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*1200/10000`

  <details><summary>raw data</summary>

  element `500045042` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#1200\|2#0\|7#10000\|8#500360317\|9#1200`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 1-Dream Phosphor Powder: add crit — 17%*

  duration: 10 s · amount: 2400

  <details><summary>raw data</summary>

  element `500045034` (ConfigTChangePropertyElementParams) · time 10000, combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  Lv1: valueParam `1#2400\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020185` · JP 特性 · internal 蝶舞

Each time "Corrosion" is removed, increases this Kibo's ATK. Can stack. While off-field, continuously restores this Kibo's Energy. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Each 1 time "Corrosion" is removed, increases this Kibo's ATK by 2% (max 20 stacks). While off-field, restores 25 Energy to this Kibo per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is True DMG (max 20 stacks, lasts 10s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger ATK boost after clearing Corrosion with damage*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - condition 12 with param 500360317
  - then applies element `510201854`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Forest Spirit Butterfly-Attack Stacking*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510201853` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Forest Spirit Butterfly-Attack Stacking*

  duration: -1 (as stored) · amount: 2%

  <details><summary>raw data</summary>

  element `510201854` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#200\|2#0\|7#10000`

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger ATK boost after clearing Corrosion with healing*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - condition 12 with param 500360317
  - then applies element `510201854`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Forest Spirit Butterfly-Attack Stacking*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510201855` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Forest Spirit Butterfly-HP Reduction*

  duration: -1 (as stored) · amount: -15%

  <details><summary>raw data</summary>

  element `510201851` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1500\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Forest Spirit Butterfly-Attack Increase*

  duration: -1 (as stored) · amount: 30%

  <details><summary>raw data</summary>

  element `510201852` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>
