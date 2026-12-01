# Electrily

<img src="../img/kibo/500069.png" width="256" alt="Electrily">

JP エレキリー · id `500069` · element Lightning, Light · tier 6 · race Unique, Molt · role Attack

> An unusual Kibo resembling a praying mantis, though its body is built more like a machine. So little was known about it that it was once thought to be a relic of the Dragonkin civilization. Later research showed that it simply uses inorganic metal in place of the structures other Kibo use for mimicry. Why it evolved this way remains a mystery.

[← index](../README.md) · [Kibo Arena version](../arena/Electrily.md)

## Evolution

| <img src="../img/kibo/500069.png" width="96" alt=""><br>**Electrily** | → Lv60 | <img src="../img/kibo/500070.png" width="96" alt=""><br>[Electrocutter](../kibo/Electrocutter.md) |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Element | 10–70 |
| Logging | 10–70 |

Home talents: Logging Pioneer I–III, Elemental Pioneer I–III, Innate Element Crafter I–III, Lightning Element Master I–III, Light Element Master I–III, Reliable Light Eater I–III, Logging Intuition I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 1 point

  <img src="../img/spawn/500069_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Playful Spin — Special Skill

<img src="../img/skill/tex_icon_petskill_500070_01_7.png" width="48" alt="">

id `50006901` · JP 無邪気な回旋 · internal 稚气回旋 · element Lightning

Deals Lightning DMG to enemies and increases its Lightning partner's EX CRIT Rate.

> Spins, dealing up to {0} of ATK as Lightning DMG to nearby enemies. Also increases the Lightning partner's base EX CRIT Rate by {1} for 16s. The bonus rises by {2} per 100 of this Kibo's EX Power, up to {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1830.3% | 1.5% | 0.5% | 9% |
| 2 | 2196.5% | 1.5% | 0.6% | 10.8% |
| 3 | 2745.7% | 1.5% | 0.8% | 13.5% |
| 4 | 3294.8% | 1.5% | 1% | 16.2% |
| 5 | 3660.6% | 1.5% | 1.1% | 18% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spinning Slash Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 320.3% of current ATK[0] of self |
  | 2 | none | 384.4% of current ATK[0] of self |
  | 3 | none | 480.5% of current ATK[0] of self |
  | 4 | none | 576.6% of current ATK[0] of self |
  | 5 | none | 640.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500069001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#32030\|2#0\|7#10000`

  Lv2: valueParam `1#38440\|2#0\|7#10000`

  Lv3: valueParam `1#48050\|2#0\|7#10000`

  Lv4: valueParam `1#57660\|2#0\|7#10000`

  Lv5: valueParam `1#64060\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spinning Slash Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 549.1% of current ATK[0] of self |
  | 2 | none | 658.9% of current ATK[0] of self |
  | 3 | none | 823.7% of current ATK[0] of self |
  | 4 | none | 988.4% of current ATK[0] of self |
  | 5 | none | 1098.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500069005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#54910\|2#0\|7#10000`

  Lv2: valueParam `1#65890\|2#0\|7#10000`

  Lv3: valueParam `1#82370\|2#0\|7#10000`

  Lv4: valueParam `1#98840\|2#0\|7#10000`

  Lv5: valueParam `1#109820\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600026` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Increase Lightning-attribute character overlimit crit rate - trigger*
  - condition 10 with param 128
  - then applies element `500069012`

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `500069013` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Increase Lightning-attribute characters' Overlimit Crit Rate - Attribute Change*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(900, 150 + 50% of base MASTERY[4] of source) |
  | 2 | 16 s | min(1080, 150 + 62% of base MASTERY[4] of source) |
  | 3 | 16 s | min(1350, 150 + 80% of base MASTERY[4] of source) |
  | 4 | 16 s | min(1620, 150 + 98% of base MASTERY[4] of source) |
  | 5 | 16 s | min(1800, 150 + 110% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `500069012` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#5000\|2#900\|7#10000\|8#150`

  Lv2: valueParam `1#6200\|2#1080\|7#10000\|8#150`

  Lv3: valueParam `1#8000\|2#1350\|7#10000\|8#150`

  Lv4: valueParam `1#9800\|2#1620\|7#10000\|8#150`

  Lv5: valueParam `1#11000\|2#1800\|7#10000\|8#150`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Attack Boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 6% |
  | 2 | 16 s | 6% |
  | 3 | 16 s | 6% |
  | 4 | 16 s | 6% |
  | 5 | 16 s | 6% |

  <details><summary>raw data</summary>

  element `500069006` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#600\|2#0\|7#10000`

  Lv2: valueParam `1#600\|2#0\|7#10000`

  Lv3: valueParam `1#600\|2#0\|7#10000`

  Lv4: valueParam `1#600\|2#0\|7#10000`

  Lv5: valueParam `1#600\|2#0\|7#10000`

  </details>

## Skills

### Lightning Spear — Skill

<img src="../img/skill/tex_icon_PetSkillPool_507051_7.png" width="48" alt="">

id `507051` · JP 雷槍 · internal 雷矛 · element Lightning

Throws 1 lightning spear at the enemy, dealing Lightning DMG on hit and sticking in the ground. The spear explodes, dealing Lightning DMG to enemies in the area and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's actions.

> Throws 1 lightning spear at the enemy, dealing up to {0} of ATK as Lightning DMG on hit. The spear embeds in the ground, then explodes after a delay, dealing {1} of ATK as Lightning DMG to enemies in the area and inflicting 3 stacks of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 13.2% | 8.7% |
| 2 | 15.8% | 10.5% |
| 3 | 19.6% | 13.2% |
| 4 | 23.6% | 15.6% |
| 5 | 26.2% | 17.4% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning Spear - Spear Drop Damage — 5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.6% of current ATK[0] of self |
  | 2 | none | 7.9% of current ATK[0] of self |
  | 3 | none | 9.8% of current ATK[0] of self |
  | 4 | none | 11.8% of current ATK[0] of self |
  | 5 | none | 13.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50705101` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#980\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1180\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1310\|2#0\|3#0\|7#10000`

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning Spear - Explosion Damage — 6%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.9% of current ATK[0] of self |
  | 2 | none | 3.5% of current ATK[0] of self |
  | 3 | none | 4.4% of current ATK[0] of self |
  | 4 | none | 5.2% of current ATK[0] of self |
  | 5 | none | 5.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50705102` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#290\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#350\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#580\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600012` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis - stack count listener*
  - condition 7 with param 600073
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[600073]>9,10000,0)`
  - then applies element `600075`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `600072` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis buff*

  | Lv | duration |
  |---|---|
  | 1 | 9.5 s |
  | 2 | 9.5 s |
  | 3 | 9.5 s |
  | 4 | 9.5 s |
  | 5 | 9.5 s |

  <details><summary>raw data</summary>

  element `600075` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 10, exitBattleClear True, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis buff - trigger*
  - then applies element `600071`

  | Lv | duration |
  |---|---|
  | 1 | 9.5 s |
  | 2 | 9.5 s |
  | 3 | 9.5 s |
  | 4 | 9.5 s |
  | 5 | 9.5 s |

  <details><summary>raw data</summary>

  element `600070` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, exitBattleClear True, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis - clear stacked layers after trigger*

  | Lv | duration |
  |---|---|
  | 1 | 11 s |
  | 2 | 11 s |
  | 3 | 11 s |
  | 4 | 11 s |
  | 5 | 11 s |

  <details><summary>raw data</summary>

  element `600074` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis - for stacking*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |
  | 2 | 30 s |
  | 3 | 30 s |
  | 4 | 30 s |
  | 5 | 30 s |

  <details><summary>raw data</summary>

  element `600073` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 10, exitBattleClear True, elementType BuffElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lightning element - universal paralysis buff - interrupt effect*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8% of current ATK[0] of self |
  | 2 | none | 8% of current ATK[0] of self |
  | 3 | none | 8% of current ATK[0] of self |
  | 4 | none | 8% of current ATK[0] of self |
  | 5 | none | 8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `600071` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

### Explosive Lightning Shot — Skill

<img src="../img/skill/tex_icon_petskill_507004_7.png" width="48" alt="">

id `507012` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Thunder Ball. It explodes on hitting an enemy, dealing Lightning DMG to enemies within the blast.

> Fires 1 Lightning Orb. It explodes on hit, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 63% | 0% | 0% |
| 3 | 78.6% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.8% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Lightning Bomb - Damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 26.2% of current ATK[0] of self |
  | 2 | none | 31.5% of current ATK[0] of self |
  | 3 | none | 39.3% of current ATK[0] of self |
  | 4 | none | 47.2% of current ATK[0] of self |
  | 5 | none | 52.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701202` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5240\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600012` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Co-op Attack

### Electrily's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50006903` · JP エレキリーの突撃 · internal 导电冲击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Combined Skill (Break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500069000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700305`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 光-解密技能 — slot 507

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light Attribute Decryption — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-光 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700108`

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

id `50006902`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Conductive Body — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101303` · JP 導電体 · internal 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Conductor — All Lightning-attribute characters and Kibo in the team gain 13% increased Lightning damage.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510130301` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Conductive_Body.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Herald of Thunder](../factors/Herald_of_Thunder.md) (`536016`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
