# Searock — Kibo Arena

JP シーロック · id `500098` · element Water Attribute · tier 5 · race Fantasy, Elemental · role Support

[← Searock](../kibo/Searock.md) · [arena index](README.md)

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

## Stream Attack — Arena Special Skill

id `50009805` · JP ストリームアタック · internal 水波奔涌 · element Water Attribute

Attacks enemies for Water DMG and inflicts Taunt.

> Charges forward, dealing up to 267% of ATK as Water DMG to enemies hit. Taunts enemies in the area for 6s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Rockflow Cyclone - Damage — 103.33%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 267% of current ATK of self |

  <details><summary>raw data</summary>

  element `500098009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#26700\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Searock Taunt — 6s*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |

  <details><summary>raw data</summary>

  element `500098010` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020098` · JP 特性 · internal 水岩

When dealing DMG while "Soaked", consumes "Soaked" to shield allied Kibo on the field. When taking DMG, applies "Soaked" to nearby allied Kibo. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

> When dealing DMG while "Soaked" is active, consumes "Soaked" to grant on-field allied Kibo a shield equal to 10% of this Kibo's Max HP for 10s. Can trigger up to 1 time every 5s. When taking DMG, grants "Soaked" to nearby allied Kibo. Can trigger up to 1 time every 8s. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Searock - attack trigger — Attack consumes Wet to apply shield*
  - condition 7 with param 500004036
  - then applies element `510200985`
  - then applies element `510200984`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200981` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Shield — 5% shield*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 10% of current Max HP of self |

  <details><summary>raw data</summary>

  element `510200985` (ConfigTShieldElementParams) · combineType Coexist, combineNumber 1, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#1000\|2#10000\|7#10000`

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Searock - hit trigger — Apply Wet to nearby enemies*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200982` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>
