# Berserk Cabbird — Kibo Arena

JP 狂化キャバード · id `500538` · element Dark · tier 0 · race Unique, Feather · role 

[← Berserk Cabbird](../kibo/Berserk_Cabbird.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Spiritwood Shot — Skill

id `505001` · JP 霊木弾 · internal 灵木弹 · element Wood Attribute

Fires a Spiritwood Shot at the target, dealing Wood DMG.

> Fires 3 Spiritwood Shots at the target, dealing {0} of ATK as Wood DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 26% | 0% | 0% |
| 2 | 31.2% | 0% | 0% |
| 3 | 39% | 0% | 0% |
| 4 | 46.8% | 0% | 0% |
| 5 | 52% | 0% | 0% |

**Cooldown in the Kibo Arena:** 4.5 s · starts on cooldown for 1.5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spirit Wood Bullet - Damage — 35% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.7% of current ATK of self |
  | 2 | none | 10.5% of current ATK of self |
  | 3 | none | 13.1% of current ATK of self |
  | 4 | none | 15.7% of current ATK of self |
  | 5 | none | 17.5% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701335` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1750\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Dancing Leaves — Skill

id `505002` · JP 舞い散る葉 · internal 飘叶散射 · element Wood Attribute

Continuously fires leaves into a rectangular area ahead, dealing Wood DMG.

> Continuously fires leaves into a rectangular area ahead, dealing total {0} of ATK as Wood DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 140% | 0% | 0% |
| 2 | 168% | 0% | 0% |
| 3 | 210% | 0% | 0% |
| 4 | 252% | 0% | 0% |
| 5 | 280% | 0% | 0% |

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 4 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Drifting Leaf Scatter - Damage — 7% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15.5% of current ATK of self |
  | 2 | none | 18.6% of current ATK of self |
  | 3 | none | 23.3% of current ATK of self |
  | 4 | none | 28% of current ATK of self |
  | 5 | none | 31.1% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701336` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1550\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1860\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2330\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2800\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3110\|2#0\|3#0\|7#10000`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Drifting Leaf Scatter - reduces Wood elemental resistance — Wood elemental resistance decreases by 5% for 3s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 3 s | -5 |
  | 2 | 3 s | -5 |
  | 3 | 3 s | -5 |
  | 4 | 3 s | -5 |
  | 5 | 3 s | -5 |

  <details><summary>raw data</summary>

  element `51000127` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Drifting Leaf Scatter - Damage — - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |
  | 2 | none | 35% of current ATK of self |
  | 3 | none | 35% of current ATK of self |
  | 4 | none | 35% of current ATK of self |
  | 5 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `50500211` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Leafwing Flurry — Arena Special Skill

id `50002404` · JP 葉ばたき乱舞 · internal 鸡飞叶跳 · element Wood Attribute

Attacks enemies for Wood DMG and grants all allies 1 Wood Mark.

> Drops from the air and rams enemies, dealing up to {0} of ATK as Wood DMG. Also grants all allies 1 Wood Mark.

| Lv | {0} |
|---|---|
| 1 | 364.8% |
| 2 | 437.7% |
| 3 | 547.2% |
| 4 | 656.4% |
| 5 | 729.3% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 6 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Damage element — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 121.6% of current ATK of self |
  | 2 | none | 145.9% of current ATK of self |
  | 3 | none | 182.4% of current ATK of self |
  | 4 | none | 218.8% of current ATK of self |
  | 5 | none | 243.1% of current ATK of self |

  <details><summary>raw data</summary>

  element `500024008` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12160\|2#0\|7#10000`

  Lv2: valueParam `1#14590\|2#0\|7#10000`

  Lv3: valueParam `1#18240\|2#0\|7#10000`

  Lv4: valueParam `1#21880\|2#0\|7#10000`

  Lv5: valueParam `1#24310\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - Chick Flies, Leaves Leap screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500024113` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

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
