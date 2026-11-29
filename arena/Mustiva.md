# Mustiva — Kibo Arena

JP マスティーバ · id `500263` · element Water Attribute · tier 5 · race Unique, Beast · role One Hit

[← Mustiva](../kibo/Mustiva.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Water Ball - Damage — 20% - Water element - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `502001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Water Attribute) - Damage — 160% - Water Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `502002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Surging Wave Strike — Arena Special Skill

id `50026305` · JP 怒濤の一撃 · internal 大师狸击 · element Water Attribute

Deals Water DMG to enemies multiple times.

> Attacks enemies ahead repeatedly, dealing up to 620% of ATK as Water DMG.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Billiver - Exclusive 2 - Torrent Combo - first two hits — 84%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 88% of current ATK of self |

  <details><summary>raw data</summary>

  element `500263026` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#8800\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Waver - Exclusive 1 - Torrent Combo - freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500263014` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Waver - Exclusive 2 screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500263015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Waver - Exclusive 1 - Torrent Combo - freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500263018` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Waver - Exclusive 2 screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500263017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Billiver - Exclusive 2 - Torrent Combo - ground slam damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 205% of current ATK of self |

  <details><summary>raw data</summary>

  element `500263027` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#20500\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Waver - Exclusive 1 - Torrent Combo - freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500263019` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Waver - Exclusive 2 screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500263016` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Billiver - Exclusive 2 - Torrent Combo final hit damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 239% of current ATK of self |

  <details><summary>raw data</summary>

  element `500263028` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#23900\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Beaver Master - Knockback*

  | Lv | duration |
  |---|---|
  | 1 | 0.25 s |

  <details><summary>raw data</summary>

  element `500263042` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

  </details>

## Trait — Arena Trait

id `51020263` · JP 特性 · internal 涟漪

When dealing DMG while "Soaked" is active, consumes "Soaked" and creates 1 ring of water at its location, dealing Water DMG to enemies and healing allied Kibo. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

> When dealing DMG while "Soaked", consumes "Soaked" to create 1 expanding ring of water at its location. It deals Water DMG equal to 120% of ATK to enemies hit and restores HP to allied Kibo equal to 60% of this Kibo's ATK. Healing is 2 times as effective on itself. This effect can trigger up to 1 time every 4s. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Master Waver - trigger — After dealing damage to units with Wet buff, trigger a water ring*
  - condition 7 with param 500004036
  - then applies element `510200984`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202631` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Water Rock Guard - consume Wet state*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |

  <details><summary>raw data</summary>

  element `510200984` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wet state*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `500004036` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Billiver - Ripple Water Ring - heal — 39% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 60% of current ATK of self |

  <details><summary>raw data</summary>

  element `510202633` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Billiver - Ripple Water Ring - damage — 216% damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 120% of current ATK of self |

  <details><summary>raw data</summary>

  element `510202632` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Waver - Ripple secondary water ring - damage — 10% damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of current ATK of self |

  <details><summary>raw data</summary>

  element `510202635` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Master Waver - Ripple secondary water ring - healing — Restore HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 11% of current ATK of self |

  <details><summary>raw data</summary>

  element `510202636` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>
