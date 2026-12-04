# Trango — Kibo Arena

JP トランゴ · id `500206` · element Light · tier 3 · race Unique, Scale · role Support

[← Trango](../kibo/Trango.md) · [arena index](README.md)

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

## Earthquake Reverberation — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500206_01_8.png" width="48" alt="">

id `50020605` · JP 地揺れの残響 · internal 震地回响 · element Light

Deals Light DMG to nearby enemies and shields allied Kibo on the field. Allied Kibo with this shield deal more Light DMG.

> Stomps the ground for Light DMG equal to 172% of ATK to nearby enemies. Also grants on-field allied Kibo a shield equal to 8% of their individual Max HP for 10s. While shielded, they deal 20% more Light DMG.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Taurick Echo buff*

  duration: 10 s

  <details><summary>raw data</summary>

  element `500206006` (ConfigTBuffElementParams) · time 10000, combineType Cover, elementType BuffElement

  </details>

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Echoing Trample - shield effect*

  duration: 10 s · shield: 8% of current Max HP[0] of self

  <details><summary>raw data</summary>

  element `500206007` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#800\|2#10000\|7#10000`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Echoing Trample - damage boost effect*

  duration: 10 s · amount: 2000

  <details><summary>raw data</summary>

  element `500206008` (ConfigTChangePropertyElementParams) · time 10000, combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Echoing Trample damage — Single trigger, deals [type] damage to the target*

  duration: none · damage: 172% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500206009` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17200\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`500206010` Fx

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020206` · JP 特性 · internal 光肤

Reduces this Kibo's ATK and increases allied Kibo's DEF and Light DMG.

> Reduces this Kibo's ATK by 10%, increases allied Kibo DEF by 20%, and increases their Light DMG dealt by 10%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trango - ATK reduction*

  duration: -1 (as stored) · amount: -10%

  <details><summary>raw data</summary>

  element `510202061` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, frequency 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trango - Light element damage increase*

  duration: -1 (as stored) · amount: 1000

  <details><summary>raw data</summary>

  element `510202063` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, frequency 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trango - DEF increase*

  duration: -1 (as stored) · amount: 20%

  <details><summary>raw data</summary>

  element `510202062` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, frequency 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
