# Waver — Kibo Arena

JP ウェイバー · id `500262` · element Water Attribute · tier 5 · race Unique, Beast · role Burst

[← Waver](../kibo/Waver.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

<img src="../img/skill/tex_icon_petskill_502015_6.png" width="48" alt="">

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Water Ball - Damage — 20% - Water element - Magic*

  duration: none · damage: 20% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `502001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Water Bomb — Skill

<img src="../img/skill/tex_icon_petskill_502003_6.png" width="48" alt="">

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Water Attribute) - Damage — 160% - Water Attribute - Magic*

  duration: none · damage: 160% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `502002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Wave Strike — Arena Special Skill

<img src="../img/skill/tex_icon_petskill_500263_02_6.png" width="48" alt="">

id `50026205` · JP 波の一撃 · internal 波波狸击 · element Water Attribute

Deals Water DMG to enemies multiple times.

> Attacks enemies ahead repeatedly, dealing up to 583% of ATK as Water DMG.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hits 1 & 2*

  duration: none · damage: 144% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500262025` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#14400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hit 3*

  duration: none · damage: 90% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500262026` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#9000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hit 4*

  duration: none · damage: 98% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500262027` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#9800\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hit 5*

  duration: none · damage: 107% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `500262028` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#10700\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`600014` Fx, `500262030` Fx, `500262029` FreezeFrame

</details>

## Trait — Arena Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020263` · JP 特性 · internal 涟漪

When dealing DMG while "Soaked" is active, consumes "Soaked" and creates 1 ring of water at its location, dealing Water DMG to enemies and healing allied Kibo. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

> When dealing DMG while "Soaked", consumes "Soaked" to create 1 expanding ring of water at its location. It deals Water DMG equal to 120% of ATK to enemies hit and restores HP to allied Kibo equal to 60% of this Kibo's ATK. Healing is 2 times as effective on itself. This effect can trigger up to 1 time every 4s. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Master Waver - trigger — After dealing damage to units with Wet buff, trigger a water ring*
  - condition 7 with param 500004036
  - then applies element `510200984`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Arena] Water Rock Guard - consume Wet state*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510202631` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Water Rock Guard - consume Wet state*

  duration: 0.1 s

  <details><summary>raw data</summary>

  element `510200984` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wet state*

  duration: 16 s

  <details><summary>raw data</summary>

  element `500004036` (ConfigTBuffElementParams) · time 16000, combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Billiver - Ripple Water Ring - heal — 39% ATK*

  duration: none · damage: 60% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510202633` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Billiver - Ripple Water Ring - damage — 216% damage*

  duration: none · damage: 120% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510202632` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Waver - Ripple secondary water ring - damage — 10% damage*

  duration: none · damage: 25% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510202635` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Waver - Ripple secondary water ring - healing — Restore HP*

  duration: none · damage: 11% of current ATK[0] of self

  <details><summary>raw data</summary>

  element `510202636` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>
