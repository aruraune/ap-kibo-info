# Berserk Cabbird

JP 狂化キャバード · id `500538` · element Dark · tier 0 · race Unique, Feather · role 

> Cabbird, completely eroded by Sunya. Its appearance retains some pre-erosion traits, including some past habits, personalities, and memories, but its nature has completely transformed. It exhibits nearly identical characteristics to native beasts in every aspect.

[← index](../README.md) · [Kibo Arena version](../arena/Berserk_Cabbird.md)

## Special Skill

### Leafwing Flurry — Special Skill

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

**Cooldown in battle:** 18 s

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

## Skills

### Spiritwood Shot — Skill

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

**Cooldown in battle:** 3 s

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

### Dancing Leaves — Skill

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

**Cooldown in battle:** 8 s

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

### Entangling Ground Spikes — slot 3

id `505003` · JP 絡みつく地棘 · internal 缠绕地刺 · element Wood Attribute

Extends thorny vines forward, dealing Wood DMG to enemies at the target location.

> Sends thorny vines ahead. They burst out at the target location, dealing {0} of ATK as Wood DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87% | 0% | 0% |
| 2 | 104.4% | 0% | 0% |
| 3 | 130.5% | 0% | 0% |
| 4 | 156.6% | 0% | 0% |
| 5 | 174% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- `50701393`: no config asset
### Spiritwood Cluster — slot 4

id `505004` · JP 霊木の連株 · internal 株连灵木 · element Wood Attribute

Fires multiple Spiritwood Shots in a cone ahead, dealing Wood DMG.

> Fires 12 Spiritwood Shots in a cone ahead, dealing {0} of ATK as Wood DMG per 1 shot to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 175% | 0% | 0% |
| 2 | 210% | 0% | 0% |
| 3 | 262.5% | 0% | 0% |
| 4 | 315% | 0% | 0% |
| 5 | 350% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (long duration)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600016` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Entangling Spirit Wood - Damage — 7% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 14.6% of current ATK of self |
  | 2 | none | 17.5% of current ATK of self |
  | 3 | none | 21.9% of current ATK of self |
  | 4 | none | 26.2% of current ATK of self |
  | 5 | none | 29.1% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701337` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1460\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2910\|2#0\|3#0\|7#10000`

  </details>

### Verdant Surge — slot 5

id `505005` · JP 緑の波濤 · internal 林涛蔓涌 · element Wood Attribute

Rams forward, dealing Wood DMG to enemies in range.

> Rams forward, dealing {0} of ATK as Wood DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39% | 0% | 0% |
| 2 | 46.8% | 0% | 0% |
| 3 | 58.5% | 0% | 0% |
| 4 | 70.2% | 0% | 0% |
| 5 | 78% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Surging Forest Waves - Damage — 35% - Wood attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK of self |
  | 2 | none | 47.2% of current ATK of self |
  | 3 | none | 59% of current ATK of self |
  | 4 | none | 70.8% of current ATK of self |
  | 5 | none | 78.7% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701338` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

### Spiritwood Stardust — slot 6

id `505006` · JP 霊木の星屑 · internal 灵木繁星 · element Wood Attribute

Fires multiple Spiritwood Shots at the target, dealing Wood DMG.

> Rapidly fires 10 Spiritwood Shots at the target, dealing {0} of ATK as Wood DMG per 1 shot that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 175% | 0% | 0% |
| 2 | 210% | 0% | 0% |
| 3 | 262.5% | 0% | 0% |
| 4 | 315% | 0% | 0% |
| 5 | 350% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spirit Wood Starfall - Damage — 7% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK of self |
  | 2 | none | 21% of current ATK of self |
  | 3 | none | 26.2% of current ATK of self |
  | 4 | none | 31.5% of current ATK of self |
  | 5 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701339` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spirit Wood Stars - trigger — Chance to trigger*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `50500611` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Spiritwood Starlight - buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `50500612` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Spiritwood Starlight - stat change — Reduce Wood resistance*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -500 |
  | 2 | -1 (as stored) | -500 |
  | 3 | -1 (as stored) | -500 |
  | 4 | -1 (as stored) | -500 |
  | 5 | -1 (as stored) | -500 |

  <details><summary>raw data</summary>

  element `50500613` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spirit Wood Starfall - Damage — 7% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7% of current ATK of self |
  | 2 | none | 7% of current ATK of self |
  | 3 | none | 7% of current ATK of self |
  | 4 | none | 7% of current ATK of self |
  | 5 | none | 7% of current ATK of self |

  <details><summary>raw data</summary>

  element `50500614` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

### Withering Branches — slot 7

id `505007` · JP 枯れ落つ枝葉 · internal 枯落枝叶 · element Wood Attribute

Uses "Withering Branches" on the target enemy, reducing Physical DEF and Magic DEF.

> Uses "Withering Branches" on the target enemy, reducing Physical DEF and Magic DEF by {0} for 10s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 170% | 0% | 0% |
| 2 | 204% | 0% | 0% |
| 3 | 255% | 0% | 0% |
| 4 | 306% | 0% | 0% |
| 5 | 340% | 0% | 0% |

**Cooldown in battle:** 12 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **DEF +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Withered Branches and Leaves - Decrease Physical DEF — DEF reduction effect*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -1.7% |
  | 2 | 10 s | -2% |
  | 3 | 10 s | -2.3% |
  | 4 | 10 s | -2.6% |
  | 5 | 10 s | -2.9% |

  <details><summary>raw data</summary>

  element `50701340` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-170\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#-200\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#-230\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#-260\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#-290\|2#0\|3#0\|7#10000`

  </details>

- **MDEF +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Withered Branches and Leaves - Decrease Magic DEF — DEF reduction effect*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -1.7% |
  | 2 | 10 s | -2% |
  | 3 | 10 s | -2.3% |
  | 4 | 10 s | -2.6% |
  | 5 | 10 s | -2.9% |

  <details><summary>raw data</summary>

  element `51000102` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 1, attributeID MDEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-170\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#-200\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#-230\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#-260\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#-290\|2#0\|3#0\|7#10000`

  </details>

### Blessed Pollen — slot 8

id `505008` · JP 祝福の花粉 · internal 祝福花粉 · element Wood Attribute

Scatters pollen on allies on the field, increasing their ATK. Wood allies gain an additional increase. Can stack.

> Scatters pollen on on-field allies, increasing ATK by {0}. Wood characters gain an additional {1} ATK (max 5 stacks, lasts 15s).

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 11% | 0.1% | 0% |
| 2 | 13.2% | 0.1% | 0% |
| 3 | 16.5% | 0.1% | 0% |
| 4 | 19.8% | 0.1% | 0% |
| 5 | 22% | 0.2% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Blessing Pollen - Increase ATK — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 0.5% |
  | 2 | 15 s | 0.6% |
  | 3 | 15 s | 0.7% |
  | 4 | 15 s | 0.8% |
  | 5 | 15 s | 0.9% |

  <details><summary>raw data</summary>

  element `50701341` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#50\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#60\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#70\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#80\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#90\|2#0\|3#0\|7#10000`

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Blessing Pollen - Additional ATK increase — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 0.1% |
  | 2 | 15 s | 0.1% |
  | 3 | 15 s | 0.1% |
  | 4 | 15 s | 0.1% |
  | 5 | 15 s | 0.2% |

  <details><summary>raw data</summary>

  element `51000104` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#10\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#10\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#10\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#10\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#20\|2#0\|3#0\|7#10000`

  </details>

### Wood Buildup — slot 9

id `505009` · JP 木の蓄積 · internal 木之蕴蓄 · element Wood Attribute

Deals Wood DMG to the target enemy.

> Deals {0} of ATK as Wood DMG to the target enemy.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 175% | 0% | 0% |
| 2 | 210% | 0% | 0% |
| 3 | 262.5% | 0% | 0% |
| 4 | 315% | 0% | 0% |
| 5 | 350% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Pet] Cabbird - Ultimate instant - Horizontal Slash — 14%*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `510002002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  Lv1: valueParam `1#17480\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#20980\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#26220\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#31470\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#34960\|2#0\|3#0\|7#10000`

  </details>

### Life-Giving Stump — slot 10

id `505010` · JP 創生の霊株 · internal 造生巧株 · element Wood Attribute

Uses "Life-Giving Stump" on the target enemy, dealing continuous Wood DMG. Also restores HP to all allies on the field.

> Uses "Life-Giving Stump" on the selected enemy. Every 2s, deals {0} of ATK as Wood DMG and restores HP to all allies on the field equal to {1} of ATK. Lasts 10s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 115% | 2.4% | 0% |
| 2 | 138% | 2.8% | 0% |
| 3 | 172.5% | 3.2% | 0% |
| 4 | 207% | 3.6% | 0% |
| 5 | 230% | 4% | 0% |

**Cooldown in battle:** 12 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- `50701344`: no config asset
- `50701345`: no config asset
### Forest Ward — slot 11

id `505011` · JP 森の守護 · internal 森之守护 · element Wood Attribute

Protects allies on the field by reducing their DMG Taken.

> Protects allies on the field, granting DMG reduction ({0}) for 10s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 57% | 0% | 0% |
| 2 | 68.4% | 0% | 0% |
| 3 | 85.5% | 0% | 0% |
| 4 | 102.6% | 0% | 0% |
| 5 | 114% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Forest Guardian - Damage reduction — Damage reduction*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 1200 |
  | 2 | 10 s | 1440 |
  | 3 | 10 s | 1800 |
  | 4 | 10 s | 2160 |
  | 5 | 10 s | 2400 |

  <details><summary>raw data</summary>

  element `50701346` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1200\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1440\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1800\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2160\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2400\|2#0\|3#0\|7#10000`

  </details>

### Shadow Barrage — slot 12

id `509001` · JP 暗影連射 · internal 暗影连射 · element Dark

Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK of self |
  | 2 | none | 8.7% of current ATK of self |
  | 3 | none | 10.9% of current ATK of self |
  | 4 | none | 13.1% of current ATK of self |
  | 5 | none | 14.6% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701353` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

### Shadow Might — slot 13

id `509002` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow Burst Formation - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK of self |
  | 2 | none | 62.9% of current ATK of self |
  | 3 | none | 78.7% of current ATK of self |
  | 4 | none | 94.4% of current ATK of self |
  | 5 | none | 104.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701354` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

### Night Bite — slot 14

id `509004` · JP 闇夜の咬撃 · internal 恶夜撕咬 · element Dark

Bites ahead, dealing Dark DMG to enemies in range.

> Bites ahead, dealing {0} of ATK as Dark DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39% | 0% | 0% |
| 2 | 46.8% | 0% | 0% |
| 3 | 58.5% | 0% | 0% |
| 4 | 70.2% | 0% | 0% |
| 5 | 78% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wicked Night Bite - Damage — 35% - Dark attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK of self |
  | 2 | none | 47.2% of current ATK of self |
  | 3 | none | 59% of current ATK of self |
  | 4 | none | 70.8% of current ATK of self |
  | 5 | none | 78.7% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701356` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Hit flash white — Character universal Lv1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `1000` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

### Eye in the Mist — slot 15

id `509007` · JP 霧中の眼 · internal 迷雾之眼 · element Dark

Summons Eye in the Mist at the enemy's location. It continuously draws in nearby enemies and deals Dark DMG. When it expires, it explodes, dealing Dark DMG over a wide area.

> Summons an eye in the mist at the enemy's location, continuously drawing enemies in and dealing {0} of ATK as Dark DMG. The eye explodes when the effect ends, dealing {1} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 489% | 89.6% | 0% |
| 2 | 586.8% | 125.4% | 0% |
| 3 | 733.5% | 161.3% | 0% |
| 4 | 880.2% | 197.1% | 0% |
| 5 | 978% | 233% | 0% |

**Cooldown in battle:** 16 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Mist Eye - damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |
  | 2 | none | 35% of current ATK of self |
  | 3 | none | 35% of current ATK of self |
  | 4 | none | 35% of current ATK of self |
  | 5 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `50900906` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- `500024025`: no config asset
- `500900906`: no config asset
### Radiant Orb — slot 16

id `508001` · JP 輝きの光球 · internal 辉光球 · element Light

Launches a radiant orb at the target, dealing Light DMG.

> Fires 2 radiant orbs at the target, dealing {0} of ATK as Light DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Radiant Orb - Damage — 35% - Light attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK of self |
  | 2 | none | 15.7% of current ATK of self |
  | 3 | none | 19.7% of current ATK of self |
  | 4 | none | 23.6% of current ATK of self |
  | 5 | none | 26.2% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701348` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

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

### Brilliant Radiance — slot 17

id `508002` · JP 光輝燦然 · internal 辉光熠熠 · element Light

Fires a continuous beam forward, dealing Light DMG.

> Fires a continuous beam forward for 1.5s, dealing {0} of ATK as Light DMG to enemies in the area every 1s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 262% | 0% | 0% |
| 2 | 314.4% | 0% | 0% |
| 3 | 393% | 0% | 0% |
| 4 | 471.6% | 0% | 0% |
| 5 | 524% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Radiant Shine - Damage — 7% - Light attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK of self |
  | 2 | none | 21% of current ATK of self |
  | 3 | none | 26.2% of current ATK of self |
  | 4 | none | 31.5% of current ATK of self |
  | 5 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701349` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

### Radiant Salvo — slot 18

id `508003` · JP 輝光乱射 · internal 辉光四射 · element Light

Fires a series of homing light orbs at the target, dealing Light DMG.

> Fires 7 homing radiant orbs at the target in succession, dealing {0} of ATK as Light DMG per 1 orb that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 25% | 0% | 0% |
| 2 | 30% | 0% | 0% |
| 3 | 37.5% | 0% | 0% |
| 4 | 44.9% | 0% | 0% |
| 5 | 49.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Radiant Orb - Damage — 35% - Light attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of current ATK of self |
  | 2 | none | 30% of current ATK of self |
  | 3 | none | 37.5% of current ATK of self |
  | 4 | none | 44.9% of current ATK of self |
  | 5 | none | 49.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701350` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2500\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3750\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4490\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4990\|2#0\|3#0\|7#10000`

  </details>

### Rain of Light — slot 19

id `508004` · JP 降り注ぐ光 · internal 辉光倾至 · element Light

Charges forward, dealing Light DMG to enemies ahead.

> Charges forward, dealing {0} of ATK as Light DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39% | 0% | 0% |
| 2 | 46.8% | 0% | 0% |
| 3 | 58.5% | 0% | 0% |
| 4 | 70.2% | 0% | 0% |
| 5 | 78% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Radiant Descent - Damage — 35% - Light attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK of self |
  | 2 | none | 47.2% of current ATK of self |
  | 3 | none | 59% of current ATK of self |
  | 4 | none | 70.8% of current ATK of self |
  | 5 | none | 78.7% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701351` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

### Radiant Slash — slot 20

id `508005` · JP 輝光斬り · internal 辉光斩 · element Light

Slashes ahead, dealing Light DMG to enemies in range.

> Slashes ahead, dealing {0} of ATK as Light DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39% | 0% | 0% |
| 2 | 46.8% | 0% | 0% |
| 3 | 58.5% | 0% | 0% |
| 4 | 70.2% | 0% | 0% |
| 5 | 78% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Radiant Slash - Damage — 35% - Light attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK of self |
  | 2 | none | 47.2% of current ATK of self |
  | 3 | none | 59% of current ATK of self |
  | 4 | none | 70.8% of current ATK of self |
  | 5 | none | 78.7% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701352` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Co-op Attack

### Cabbird's Charge — Co-op Attack

id `50002415` · JP キャバードの突撃 · internal 菜菜冲击 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Leaps up and strikes enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauges.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK of self |
  | 2 | none | 351.6% of current ATK of self |
  | 3 | none | 452% of current ATK of self |
  | 4 | none | 552.5% of current ATK of self |
  | 5 | none | 652.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `500024010` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 暗-解密技能 — world skill: Attack

id `509101` · element Dark

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-暗 — world skill: Mining

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

id `700309`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50002303`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### 520058 — Trait

id `520058`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/520058.md)
