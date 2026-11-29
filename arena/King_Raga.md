# King Raga — Kibo Arena

JP キングラーガ · id `500231` · element Lightning, Earth · tier 5 · race Unique, Beast · role Support

[← King Raga](../kibo/King_Raga.md) · [arena index](README.md)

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

## Boar King's Rush — Arena Special Skill

id `50023105` · JP 猪王の猛進撃 · internal 霸主奔袭 · element Lightning

Grants this Kibo a shield, then cloaks itself in lightning and charges forward, dealing Lightning DMG to enemies. It explodes at the end of the charge, dealing Lightning DMG to nearby enemies. Also summons several slow-moving Lightning Orbs that deal Lightning DMG on hit.

> Gains a shield equal to 5% of Max HP for 10s. Then charges forward wreathed in lightning, dealing Lightning DMG equal to 157% of ATK. Explodes at the end, dealing Lightning DMG equal to 157% of ATK to nearby enemies. Also summons several slow-moving Thunder Balls for 5s, dealing Lightning DMG equal to 52% of ATK per 1 ball that hits.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] King Raga - charge collision damage — 150*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 157% of current ATK of self |

  <details><summary>raw data</summary>

  element `500231009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#15700\|2#0\|7#10000`

  </details>

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] King Raga exclusive - self shield — 10% max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 5% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500231016` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#500\|2#10000\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (very strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600019` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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
  *Developer note (machine-translated): [Arena] Exclusive-Residual lightning orb bullet damage — 9%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52% of current ATK of self |

  <details><summary>raw data</summary>

  element `500231014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#5200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Boaraga - Wild Charge explosion damage — 150*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 140% of current ATK of self |

  <details><summary>raw data</summary>

  element `500025028` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#14000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020231` · JP 特性 · internal 静电表皮

Increases this Kibo's CRIT Rate. The first time HP drops below 50%, gains a shield, increases this Kibo's CRIT Rate further, and reduces DMG taken. Continuously restores this Kibo's Energy while off-field.

> Increases own CRIT Rate by 5%. The first time own HP drops below 50%, gains a shield equal to 10% of Max HP for 10s. Also gains another 5% CRIT Rate and takes 5% less DMG. While off-field, restores 25 own Energy per second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ironmane Overlord - Wild Burst - triggers when HP below 50% — Gain a shield, extra crit rate increase, and damage reduction increase*
  - chance roll: formula 211 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<5000/10000,1,0)`
  - then applies element `510202313`
  - then applies element `510202314`
  - then applies element `510202315`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202312` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ironmane Overlord-Triggers shield when HP below 50% — 10% shield*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 10% of current Max HP of self |

  <details><summary>raw data</summary>

  element `510202313` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#1000\|2#10000\|7#10000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ironmane Overlord-Extra crit when HP below 50% — 5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `510202314` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ironmane Overlord-Extra damage reduction when HP below 50% — 5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `510202315` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ironmane Overlord-Wild Burst-Base crit increase — Crit rate increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `510202311` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 25 |

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>
