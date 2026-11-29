# Speekle — Kibo Arena

JP スピークル · id `500367` · element Light · tier 3 · race Fantasy, Spirit · role Healing

[← Speekle](../kibo/Speekle.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Light Missile - Damage — 20%-Light Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `501001103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Big Light Orb-Damage — 160%-Light Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `508005101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Speekle's Dance — Arena Special Skill

id `50036704` · JP スピークルの舞 · internal 晶萤之舞 · element Light

Continuously restores HP to allied Kibo in the area. When the effect ends, restores additional HP to the nearest allied Kibo.

> For 4s, heals allied Kibo in range for 28% of this Kibo's ATK every second. Afterwards, heals the nearest allied Kibo for an additional 166% of this Kibo's ATK.

**Cooldown in the Kibo Arena:** 6.3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Recovery — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 28% of current ATK of self |

  <details><summary>raw data</summary>

  element `500367003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2800\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Lowest HP ally recovery trigger*
  - then applies element `500367004`

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500367005` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Final Recovery — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 166% of current ATK of self |

  <details><summary>raw data</summary>

  element `500367004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16600\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020367` · JP 特性 · internal 愈合

After an allied Kibo uses a Special Skill, restores HP to that Kibo. Continuously restores this Kibo's Energy while off-field.

> After an allied Kibo uses a Special Skill, restores HP to that Kibo equal to 15% of this Kibo's ATK. While waiting to be deployed, restores 25 Energy to self every second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Jingjingying - Add trigger on entry*
  - then applies element `510203676`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510203674` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Jingjingying - HP recovery trigger*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510203675`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510203676` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sparklefly - Passive HP Regen*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of current ATK of self |

  <details><summary>raw data</summary>

  element `510203675` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Jingjingying - Remove trigger on exit*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510203677` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sparklefly - Healing - The lower the HP, the higher the healing received*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 0.001 s | `F_MIN(5000,(target.MAXHP[0]-target.CURRENT_HEALTH)/target.MAXHP[0]*6667)` |

  <details><summary>raw data</summary>

  element `510203672` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID SUFFER_HEALUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 241 `F_MIN(B,(target.MAXHP[0]-target.CURRENT_HEALTH)/target.MAXHP[0]*A)`

  Lv1: valueParam `1#6667\|2#5000\|7#10000`

  </details>
