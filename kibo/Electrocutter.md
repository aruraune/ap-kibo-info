# Electrocutter

<img src="../img/kibo/500070.png" width="256" alt="Electrocutter">

JP エレキカッター · id `500070` · element Lightning, Light · tier 6 · race Unique, Molt · role Attack

> Electrocutter is encased in rigid, cold exoskeletal armor. Its forelegs have evolved into plasma-wielding chainsaws, an intimidating sight at a glance. Someone once asked, "When Electrocutter catches a Bio Cicada, does it notice the Mecha Siskin stalking it from behind?" In fact, organic food holds little interest for Electrocutter. Aside from self-defense, its formidable electrified forelegs are mainly for cutting energy-rich minerals out of rock.

[← index](../README.md) · [Kibo Arena version](../arena/Electrocutter.md)

## Evolution

| <img src="../img/kibo/500069.png" width="96" alt=""><br>[Electrily](../kibo/Electrily.md) | → Lv60 | <img src="../img/kibo/500070.png" width="96" alt=""><br>**Electrocutter** |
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

  <img src="../img/spawn/500070_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Thunderstorm Whirlwind — Special Skill

<img src="../img/skill/tex_icon_petskill_500070_01_7.png" width="48" alt="">

id `50007001` · JP 雷嵐の旋風 · internal 雷暴旋风 · element Lightning

Deals Lightning DMG to enemies and increases its Lightning partner's EX CRIT Rate. Also grants all allies 1 Lightning Mark.

> Slashes repeatedly ahead, dealing up to {0} of ATK as Lightning DMG to enemies. Increases the Lightning partner's base EX CRIT Rate by {1}, plus {2} for every 100 EX Power this Kibo has, up to {3}, for 16s. Grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1830.1% | 1.5% | 0.5% | 9% |
| 2 | 2196.1% | 1.5% | 0.6% | 10.8% |
| 3 | 2745.1% | 1.5% | 0.8% | 13.5% |
| 4 | 3294.5% | 1.5% | 1% | 16.2% |
| 5 | 3660.5% | 1.5% | 1.1% | 18% |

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
  *Developer note (machine-translated): [Final] Spinning Slash Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122% of current ATK[0] of self |
  | 2 | none | 146.4% of current ATK[0] of self |
  | 3 | none | 183% of current ATK[0] of self |
  | 4 | none | 219.6% of current ATK[0] of self |
  | 5 | none | 244% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500070001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12200\|2#0\|7#10000`

  Lv2: valueParam `1#14640\|2#0\|7#10000`

  Lv3: valueParam `1#18300\|2#0\|7#10000`

  Lv4: valueParam `1#21960\|2#0\|7#10000`

  Lv5: valueParam `1#24400\|2#0\|7#10000`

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
  | 1 | none | 183% of current ATK[0] of self |
  | 2 | none | 219.6% of current ATK[0] of self |
  | 3 | none | 274.5% of current ATK[0] of self |
  | 4 | none | 329.5% of current ATK[0] of self |
  | 5 | none | 366.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500070002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#18300\|2#0\|7#10000`

  Lv2: valueParam `1#21960\|2#0\|7#10000`

  Lv3: valueParam `1#27450\|2#0\|7#10000`

  Lv4: valueParam `1#32950\|2#0\|7#10000`

  Lv5: valueParam `1#36610\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spinning Slash Damage Final Hit — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 366.1% of current ATK[0] of self |
  | 2 | none | 439.3% of current ATK[0] of self |
  | 3 | none | 549.1% of current ATK[0] of self |
  | 4 | none | 658.9% of current ATK[0] of self |
  | 5 | none | 732.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500070003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#36610\|2#0\|7#10000`

  Lv2: valueParam `1#43930\|2#0\|7#10000`

  Lv3: valueParam `1#54910\|2#0\|7#10000`

  Lv4: valueParam `1#65890\|2#0\|7#10000`

  Lv5: valueParam `1#73210\|2#0\|7#10000`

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Increase Lightning-attribute character overlimit crit rate - trigger*
  - condition 10 with param 128
  - then applies element `500070013`

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `500070012` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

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

  element `500070013` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#5000\|2#900\|7#10000\|8#150`

  Lv2: valueParam `1#6200\|2#1080\|7#10000\|8#150`

  Lv3: valueParam `1#8000\|2#1350\|7#10000\|8#150`

  Lv4: valueParam `1#9800\|2#1620\|7#10000\|8#150`

  Lv5: valueParam `1#11000\|2#1800\|7#10000\|8#150`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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

  element `500070007` (ConfigTChangePropertyElementParams) · combineType Cover, frequency 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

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

### Multiplying Lightning Shot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_507014_7.png" width="48" alt="">

id `507014` · JP 増殖雷弾 · internal 增殖雷弹 · element Lightning

Fires 1 large Thunder Ball that continuously releases small Thunder Balls in flight. Both sizes deal Lightning DMG on hit, then explode after a short time, dealing Lightning DMG to enemies in range.

> Fires 1 large Lightning Orb that releases 8 small Lightning Orbs around it in flight. The large orb deals {0} of ATK as Lightning DMG to enemies every 0.2s, and the small orbs deal {1} of ATK as Lightning DMG every 0.5s. After a delay, both sizes explode at once. The large orb deals {2} of ATK as Lightning DMG per 1 explosion to enemies in the area, and the small orbs deal {3} of ATK as Lightning DMG per 1 explosion.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 7% | 7% | 9.2% | 9.2% |
| 2 | 8.4% | 8.4% | 11% | 11% |
| 3 | 10.5% | 10.5% | 13.8% | 13.8% |
| 4 | 12.6% | 12.6% | 16.5% | 16.5% |
| 5 | 14% | 14% | 18.4% | 18.4% |

**Cooldown in battle:** 26 s · starts on cooldown for 13 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] BFG - Main Ball - Collision Damage — 5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7% of current ATK[0] of self |
  | 2 | none | 8.4% of current ATK[0] of self |
  | 3 | none | 10.5% of current ATK[0] of self |
  | 4 | none | 12.6% of current ATK[0] of self |
  | 5 | none | 14% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701404` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#840\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1260\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1400\|2#0\|3#0\|7#10000`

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
  *Developer note (machine-translated): [Final] BFG - Main Ball - Collision Damage — 4.9%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.9% of current ATK[0] of self |
  | 2 | none | 4.9% of current ATK[0] of self |
  | 3 | none | 4.9% of current ATK[0] of self |
  | 4 | none | 4.9% of current ATK[0] of self |
  | 5 | none | 4.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `30701401` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] BFG - Explosion Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 9.2% of current ATK[0] of self |
  | 2 | none | 11% of current ATK[0] of self |
  | 3 | none | 13.8% of current ATK[0] of self |
  | 4 | none | 16.5% of current ATK[0] of self |
  | 5 | none | 18.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701405` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#920\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1380\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1650\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1840\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Electrocutter's Impact — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50007003` · JP エレキカッターの衝撃 · internal 电锯冲击 · element Lightning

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
  *Developer note (machine-translated): [Final] Pet Blue Signa combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500070000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50007002`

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

### Quick Charge — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101620` · JP クイックチャージ · internal 快速充电

When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

> When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fast Charge - main buff*
  - condition 13 with param 250
  - then applies element `510162002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510162003` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Crit rate increased by 10%, lasts 20s, stacks up to 3 times.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 20 s | 240 |

  <details><summary>raw data</summary>

  element `510162002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 3, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- `510162001`: no config asset
[other Kibo with this trait](../traits/Quick_Charge.md)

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
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
- Recommended: [Competitive I](../factors/Competitive_I.md) (`533010`)
- Recommended: [Competitive II](../factors/Competitive_II.md) (`533011`)
- Recommended: [Competitive III](../factors/Competitive_III.md) (`533012`)
- Recommended: [Formidable I](../factors/Formidable_I.md) (`533034`)
- Recommended: [Formidable II](../factors/Formidable_II.md) (`533035`)
- Recommended: [Formidable III](../factors/Formidable_III.md) (`533036`)
- Recommended: [Gentle I](../factors/Gentle_I_533082.md) (`533082`)
- Recommended: [Gentle II](../factors/Gentle_II_533083.md) (`533083`)
- Recommended: [Gentle III](../factors/Gentle_III_533084.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
