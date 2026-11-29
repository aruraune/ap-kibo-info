# Tushan Xiaoyu — Kibo Arena

JP 塗山小玉 · id `500640` · element Wind, Light · tier 0 · race Unique, Beast · role Support

[← Tushan Xiaoyu](../kibo/Tushan_Xiaoyu.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## 连续风刃 — Skill

id `5040051` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.8% | 0% | 0% |
| 2 | 24.9% | 0% | 0% |
| 3 | 32% | 0% | 0% |
| 4 | 39.1% | 0% | 0% |
| 5 | 46.2% | 0% | 0% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind bullet - damage — 20%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |
  | 2 | none | 20% of current ATK of self |
  | 3 | none | 20% of current ATK of self |
  | 4 | none | 20% of current ATK of self |
  | 5 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `50400511` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Final] Fireball-Damage — 20% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |
  | 2 | none | 20% of current ATK of self |
  | 3 | none | 20% of current ATK of self |
  | 4 | none | 20% of current ATK of self |
  | 5 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `501001102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2000\|2#0\|3#0\|7#10000`

  </details>

## 5080051 — Skill

id `5080051` · element Light

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Big Light Orb-Damage — 160%-Light Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |
  | 2 | none | 160% of current ATK of self |
  | 3 | none | 160% of current ATK of self |
  | 4 | none | 160% of current ATK of self |
  | 5 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `508005101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#16000\|2#0\|3#0\|7#10000`

  </details>

## Breath of Young Leaves — Arena Special Skill

id `50025901` · JP 若葉の息吹 · internal 蓬尾之息 · element Wood Attribute

Deals Wood DMG to enemies ahead and increases all allies' CRIT Rate. Also grants all allies 1 Wood Mark.

> Fires a beam of Wood energy in a cone, dealing up to {0} of ATK as Wood DMG. Also increases all allies' CRIT Rate by {1} for 16s. The bonus increases by {2} per 10% of this Kibo's base CRIT Rate, up to {3}. Grants all allies 1 Wood Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 20.2% | 0.9% | 0.5% | 4.5% |
| 2 | 24.2% | 0.9% | 0.6% | 5.4% |
| 3 | 30.4% | 0.9% | 0.8% | 6.8% |
| 4 | 36.4% | 0.9% | 1% | 8.1% |
| 5 | 40.4% | 0.9% | 1.2% | 9% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood-attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `550` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **MASTERY_INC flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood ball sustained overlimit crit increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `554` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Flattail - Crit rate boost Buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500259020` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Flattail - Crit rate increased — 6%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(450, 90 + 5.14% of base Crit Rate of source) |
  | 2 | 16 s | min(540, 90 + 6.43% of base Crit Rate of source) |
  | 3 | 16 s | min(680, 90 + 8.43% of base Crit Rate of source) |
  | 4 | 16 s | min(810, 90 + 10.29% of base Crit Rate of source) |
  | 5 | 16 s | min(900, 90 + 11.57% of base Crit Rate of source) |

  <details><summary>raw data</summary>

  element `500259021` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2064 `F_MIN(B,(source.CRI[4]*A)/10000+H)`

  Lv1: valueParam `1#514\|2#450\|7#10000\|8#90`

  Lv2: valueParam `1#643\|2#540\|7#10000\|8#90`

  Lv3: valueParam `1#843\|2#680\|7#10000\|8#90`

  Lv4: valueParam `1#1029\|2#810\|7#10000\|8#90`

  Lv5: valueParam `1#1157\|2#900\|7#10000\|8#90`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flattail - Exclusive 1 - Flower Word Falling Star — 35% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.1% of current ATK of self |
  | 2 | none | 12.1% of current ATK of self |
  | 3 | none | 15.2% of current ATK of self |
  | 4 | none | 18.2% of current ATK of self |
  | 5 | none | 20.2% of current ATK of self |

  <details><summary>raw data</summary>

  element `500259004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1010\|2#0\|7#10000`

  Lv2: valueParam `1#1210\|2#0\|7#10000`

  Lv3: valueParam `1#1520\|2#0\|7#10000`

  Lv4: valueParam `1#1820\|2#0\|7#10000`

  Lv5: valueParam `1#2020\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020259` · JP 特性 · internal 萝冠Ⅱ

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Attack buff effect — Attack increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10% |

  <details><summary>raw data</summary>

  element `510202603` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **MATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Attack buff effect — Attack increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1.5 s | 10% |

  <details><summary>raw data</summary>

  element `510202604` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID MATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Healing received buff effect — Healing received increased by 14%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.14 |

  <details><summary>raw data</summary>

  element `510202605` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>
