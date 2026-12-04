# Royle — Kibo Arena

JP ロイレー · id `500309` · element Light · tier 5 · race Unique, Beast · role Attack

[← Royle](../kibo/Royle.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508022_8.png" width="48" alt="">

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Light Missile - Damage — 20%-Light Attribute-Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `501001103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

## Radiant Combo — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500309_01_8.png" width="48" alt="">

id `50030906` · JP 光耀連撃 · internal 光耀连袭 · element Light

Rains beams down on enemies, dealing Light DMG and increasing their Light DMG Taken.

> Fires multiple piercing beams at the target area in succession, dealing up to 486% of ATK as Light DMG. Increases enemy Light DMG Taken by 20% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar light resistance reduction — Reduce light resistance*

  duration: 16 s · amount: -2000

  <details><summary>raw data</summary>

  element `500309054` (ConfigTChangePropertyElementParams) · time 16000, combineType Cover, combineNumber 1, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - integrated beam damage — 10%*

  duration: none · damage: 82% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500309055` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - 3-hit smash damage — 30%*

  duration: none · damage: 70% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500309058` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar damage — 10%*

  duration: none · damage: 36% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500309061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3600\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar damage — 10%*

  duration: none · damage: 10% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500309000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar light resistance reduction — Reduce light resistance*

  duration: 7 s · amount: -300

  <details><summary>raw data</summary>

  element `500309004` (ConfigTChangePropertyElementParams) · time 7000, combineType Cover, combineNumber 1, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Falling Light Feathers light pillar Light attribute damage bonus — Increase Light attribute damage bonus*

  duration: 7 s · amount: 500

  <details><summary>raw data</summary>

  element `500309003` (ConfigTChangePropertyElementParams) · time 7000, combineType Cover, combineNumber 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall large light pillar damage — 30%*

  duration: none · damage: 10% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500309007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (5)</summary>

`500309006` FreezeFrame, `500309059` Fx, `500309005` Fx, `600015` Fx, `600024` FreezeFrame

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020309` · JP 特性 · internal 耀光

Deals more DMG to enemies under crowd control. Reduces this Kibo's Max HP and increases DMG dealt by its Kibo Special Skill.

> Deals 30% more DMG to enemies under crowd control. Reduces this Kibo's Max HP by 10% and increases Kibo Special Skill DMG by 20%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Royle - suppression — Damage dealt to enemies in a controlled state increases by 38%*

  duration: -1 (as stored) · amount: 3000

  <details><summary>raw data</summary>

  element `510309001` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Royle - HP decreased by 10%*

  duration: -1 (as stored) · amount: -10%

  <details><summary>raw data</summary>

  element `510309005` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Royle - skill damage increased by 46%*

  duration: -1 (as stored) · amount: 2000

  <details><summary>raw data</summary>

  element `510309006` (ConfigTChangePropertyElementParams) · time -1, combineType Block, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
