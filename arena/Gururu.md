# Gururu — Kibo Arena

JP グルル · id `500213` · element Dark · tier 1 · race Fantasy, Sylvan · role Support

[← Gururu](../kibo/Gururu.md) · [arena index](README.md)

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

## Shadow Might — Skill

<img src="../img/skill/tex_icon_petskill_509002_9.png" width="48" alt="">

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame bullet (Dark attribute) - damage — 160%-Dark attribute-Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `509002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Grrrr... — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500213_01_9.png" width="48" alt="">

id `50021305` · JP グルルルル · internal 菇噜噜噜 · element Dark

Deals Dark DMG to nearby enemies and Taunts them, then increases this Kibo's DEF. The effect can stack.

> Releases gas around self, dealing Dark DMG equal to 162% of ATK and Taunting enemies hit for 6s. Also increases own DEF by 10% (lasts 16s, max 3 stacks).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Control** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Gururu - Taunt, lasting 5s — 5s*

  duration: 6 s

  <details><summary>raw data</summary>

  element `500213009` (ConfigTControlElementParams) · combineType Overlying, combineNumber -1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Pet Gururu Gurgle Gas Damage — 95%*

  duration: none · damage: 162% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500213012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#16200\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Gururu-Self Defense Increase — 10%*

  duration: 16 s · amount: 10%

  <details><summary>raw data</summary>

  element `500213011` (ConfigTChangePropertyElementParams) · time 16000, combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `510200213` · JP 特性 · internal 菇噜菇噜

When taking DMG, has a chance to inflict "Corrosion" on nearby enemies. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second. Can stack.

> When taking DMG, has a 30% chance to inflict 1 stack of "Corrosion" on nearby enemies. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] - Gururu - Hit-triggered 1 — When attacked, 30% chance to inject [Corrosion] into the attacker*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>7000,1,0)` = **29.99%** chance
  - then applies element `500360317`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): [Arena] Corrosion — Within 10s, deals 0.4% max HP damage per second, 20% of which is true damage*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202131` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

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
