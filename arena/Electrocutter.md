# Electrocutter — Kibo Arena

JP エレキカッター · id `500070` · element Lightning, Light · tier 6 · race Unique, Molt · role Attack

[← Electrocutter](../kibo/Electrocutter.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Lightning Orb - damage — 20%-Lightning element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `507002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Lightning element) - damage — 160%-Lightning element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `507001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Thunderstorm Whirlwind — Arena Special Skill

id `50007004` · JP 雷嵐の旋風 · internal 雷暴旋风 · element Lightning

Increases this Kibo's CRIT Rate, then slashes ahead repeatedly, dealing Lightning DMG to enemies.

> Increases own CRIT Rate by 20% for 4s. Then slashes repeatedly ahead, ignoring 25% of enemy DEF and dealing up to 582% of ATK as Lightning DMG.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Spinning Slash Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135% of current ATK of self |

  <details><summary>raw data</summary>

  element `500070004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#13500\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Spinning Slash Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 146% of current ATK of self |

  <details><summary>raw data</summary>

  element `500070005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#14600\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Spinning Slash Damage Final Hit — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 166% of current ATK of self |

  <details><summary>raw data</summary>

  element `500070006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16600\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (long)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600026` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Chainsaw Mantis - Crit Rate Boost During Exclusive — 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 4 s | 2000 |

  <details><summary>raw data</summary>

  element `500070011` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020070` · JP 特性 · internal 电能护盾

This Kibo gains a shield when it lands a critical hit.

> Scoring a critical hit grants self a shield equal to 8% of Max HP for 10s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Chainsaw Mantis - crit trigger — Apply shield to self;*
  - then applies element `510200702`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200701` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Chainsaw Mantis - Trait Shield — 2% Max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 8% of current Max HP of self |

  <details><summary>raw data</summary>

  element `510200702` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#800\|2#10000\|7#10000`

  </details>
