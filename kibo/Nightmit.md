# Nightmit

<img src="../img/kibo/500816.png" width="256" alt="Nightmit">

JP ニートミット · id `500816` · element Dark, Earth · tier 4 · race Fantasy, Automaton · role Attack

> Nightmit searches for a territory it deems worthy and stakes its claim by driving a giant, sharp scythe into the ground. As a youngster it could only "guard in fear." Now it "stands watch, unshaken." Nightmit lets small Dark creatures make their homes on its body. It is always gentle and quiet with them. Perhaps it has never truly left its lonely youth behind.

[← index](../README.md) · [Kibo Arena version](../arena/Nightmit.md)

## Evolution

| <img src="../img/kibo/500815.png" width="96" alt=""><br>[Fearclaw](../kibo/Fearclaw.md) | → Lv60 | <img src="../img/kibo/500816.png" width="96" alt=""><br>**Nightmit** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 25–45 |
| Smithing | 25–45 |
| Element | 25–45 |

Home talents: Innate Spinner I–III, Innate Miller I–III, Innate Tanner I–III, Earth Element Master I–III, Innate Element Crafter I–III, Elemental Pioneer I–III, Spinning Pioneer I–III, Tanning Pioneer I–III, Milling Pioneer I–III, Forging Pioneer I–III, Reliable Light Eater I–III, Dark Element Master I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 11 points

  <img src="../img/spawn/500816_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Shadow Scythe — Special Skill

<img src="../img/skill/tex_icon_petskill_500816_01_9.png" width="48" alt="">

id `50081601` · JP 暗影の鎌 · internal 暗影收割 · element Dark, Earth

Attacks repeatedly, dealing Dark DMG to enemies. The final hit deals additional DMG based on the enemy's missing HP. Can spend 1 Dark Mark to deal EX DMG 1 time.

> Spins and repeatedly charges at enemies, dealing up to {0} of ATK as Dark DMG. Then leaps and slashes 3 times. The first 2 slashes each deal up to {1} of ATK as Dark DMG. The last 1 deals up to {2} of ATK as Dark DMG. The final hit also deals {3} of the enemy's missing HP as Dark DMG, capped at {4} of ATK. Can consume 1 Dark Mark to deal EX DMG 1 time.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 513.8% | 266.3% | 307% | 16% | 244.3% |
| 2 | 616.5% | 319.5% | 368.4% | 20% | 293.2% |
| 3 | 770.7% | 399.4% | 460.5% | 24% | 366.5% |
| 4 | 924.8% | 479.3% | 552.6% | 28% | 439.8% |
| 5 | 1027.5% | 532.5% | 614% | 32% | 488.6% |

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
  *Developer note (machine-translated): Exclusive 1 - Combo - 1/4 - Base Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 62.7% of current ATK[0] of self |
  | 2 | none | 75.2% of current ATK[0] of self |
  | 3 | none | 94% of current ATK[0] of self |
  | 4 | none | 112.8% of current ATK[0] of self |
  | 5 | none | 125.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500816000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6270\|2#0`

  Lv2: valueParam `1#7520\|2#0`

  Lv3: valueParam `1#9400\|2#0`

  Lv4: valueParam `1#11280\|2#0`

  Lv5: valueParam `1#12530\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Combo - 1_1/4 - Base Damage - R — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 81.4% of current ATK[0] of self |
  | 2 | none | 97.7% of current ATK[0] of self |
  | 3 | none | 122.2% of current ATK[0] of self |
  | 4 | none | 146.6% of current ATK[0] of self |
  | 5 | none | 162.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500816005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#8140\|2#0`

  Lv2: valueParam `1#9770\|2#0`

  Lv3: valueParam `1#12220\|2#0`

  Lv4: valueParam `1#14660\|2#0`

  Lv5: valueParam `1#16290\|2#0`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Combo Small Finisher - 2/4 - Base Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK[0] of self |
  | 2 | none | 195.5% of current ATK[0] of self |
  | 3 | none | 244.3% of current ATK[0] of self |
  | 4 | none | 293.2% of current ATK[0] of self |
  | 5 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500816001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0`

  Lv2: valueParam `1#19550\|2#0`

  Lv3: valueParam `1#24430\|2#0`

  Lv4: valueParam `1#29320\|2#0`

  Lv5: valueParam `1#32580\|2#0`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Combo - 3_1/4 - Slam 1st Hit - Launch Farther — 25%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |
  | 2 | none | 146.6% of current ATK[0] of self |
  | 3 | none | 183.2% of current ATK[0] of self |
  | 4 | none | 219.9% of current ATK[0] of self |
  | 5 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500816006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12220\|2#0`

  Lv2: valueParam `1#14660\|2#0`

  Lv3: valueParam `1#18320\|2#0`

  Lv4: valueParam `1#21990\|2#0`

  Lv5: valueParam `1#24430\|2#0`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Controller Vibration - Pet - Ultimate Cast - Light — L1, 0.15s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600025` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Combo - 3/4 - Slam 1st Hit - Launch — 25%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK[0] of self |
  | 2 | none | 195.5% of current ATK[0] of self |
  | 3 | none | 244.3% of current ATK[0] of self |
  | 4 | none | 293.2% of current ATK[0] of self |
  | 5 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500816002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0`

  Lv2: valueParam `1#19550\|2#0`

  Lv3: valueParam `1#24430\|2#0`

  Lv4: valueParam `1#29320\|2#0`

  Lv5: valueParam `1#32580\|2#0`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Combo - 4/4 - Slam 1st Hit Long Launch - Settle by Lost HP — MIN(35%,70%*Enemy's Lost HP)*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | min(244.3% of current ATK[0] of self, -16% of CURRENT_HEALTH of target + 16% of current Max HP[0] of target) |
  | 2 | none | min(293.2% of current ATK[0] of self, -20% of CURRENT_HEALTH of target + 20% of current Max HP[0] of target) |
  | 3 | none | min(366.5% of current ATK[0] of self, -24% of CURRENT_HEALTH of target + 24% of current Max HP[0] of target) |
  | 4 | none | min(439.8% of current ATK[0] of self, -28% of CURRENT_HEALTH of target + 28% of current Max HP[0] of target) |
  | 5 | none | min(488.6% of current ATK[0] of self, -32% of CURRENT_HEALTH of target + 32% of current Max HP[0] of target) |

  <details><summary>raw data</summary>

  element `500816003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 50081601 `F_MIN((self.ATK[0]*B)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*A/10000)`

  Lv1: valueParam `1#1600\|2#24430`

  Lv2: valueParam `1#2000\|2#29320`

  Lv3: valueParam `1#2400\|2#36650`

  Lv4: valueParam `1#2800\|2#43980`

  Lv5: valueParam `1#3200\|2#48860`

  </details>

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark Mark consumption*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500815003` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `499` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark resonance overlimit damage — Dark resonance overlimit damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `498` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Level 1 - Fire attribute damage reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `421` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID FIRE_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **WATER_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Level 1 - Water attribute damage reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `422` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID WATER_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **ICE_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Level 1 - Ice attribute damage reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `423` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **WIND_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Wind resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `424` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID WIND_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Wood resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `425` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID WOOD_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **EARTH_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Earth resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `426` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID EARTH_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Thunder resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `427` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID ELEC_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Light resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `428` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID LIGHT_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **DARK_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Dark resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `429` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID DARK_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **NORMAL_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Non-attribute Echo — Lv.1 - Non-attribute resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `430` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID NORMAL_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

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

## Skills

### Shadow Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509001_9.png" width="48" alt="">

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

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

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

### Shadow Blast — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509005_9.png" width="48" alt="">

id `509005` · JP 暗影爆破 · internal 暗影爆破 · element Dark

Fires 1 large shadow ball at enemies, dealing Dark DMG. Then creates a shadow vortex that draws in nearby enemies and deals Dark DMG.

> Fires 1 large shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit. Also creates a shadow vortex that pulls nearby enemies in, then explodes and deals {1} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 34.1% | 51.1% | 0% |
| 2 | 40.9% | 61.4% | 0% |
| 3 | 51.1% | 76.7% | 0% |
| 4 | 61.4% | 92% | 0% |
| 5 | 68.2% | 102.3% | 0% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Giant Dark Orb attraction*

  | Lv | duration |
  |---|---|
  | 1 | 0.22 s |
  | 2 | 0.22 s |
  | 3 | 0.22 s |
  | 4 | 0.22 s |
  | 5 | 0.22 s |

  <details><summary>raw data</summary>

  element `50900801` (ConfigTDisplacementElementParams) · maxCount -1, combineType Cover, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Giant Dark Orb - pull knockback — 5%-dark attribute-magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 51.1% of current ATK[0] of self |
  | 2 | none | 61.4% of current ATK[0] of self |
  | 3 | none | 76.7% of current ATK[0] of self |
  | 4 | none | 92% of current ATK[0] of self |
  | 5 | none | 102.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50900804` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7670\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9200\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10230\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (extremely strong and extremely long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600021` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Giant Dark Orb explosion - knockback — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 34.1% of current ATK[0] of self |
  | 2 | none | 40.9% of current ATK[0] of self |
  | 3 | none | 51.1% of current ATK[0] of self |
  | 4 | none | 61.4% of current ATK[0] of self |
  | 5 | none | 68.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50900803` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3410\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4090\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6820\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Nightmit's Slash — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50081603` · JP ニートミットの斬撃 · internal 暗夜斩击 · element Dark, Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): Break Effect*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500816004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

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

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700309`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Earth attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-地 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 暗夜守望者-宠物大招瞬移 — helper (blink)

id `50081602` · element Dark, Earth

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Overflowing Edge — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101208` · JP 溢れる鋒芒 · internal 锋芒毕露

Increases this Kibo's DEF Penetration by 12%.

> Increases this Kibo's DEF Penetration by 12%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Blade — Self gains 20% Defense Penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1200 |

  <details><summary>raw data</summary>

  element `510120801` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1200\|2#0`

  </details>

[other Kibo with this trait](../traits/Overflowing_Edge.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Focused I](../factors/Focused_I.md) (`532053`)
- Innate factor pool: [Focused II](../factors/Focused_II.md) (`532054`)
- Innate factor pool: [Focused III](../factors/Focused_III.md) (`532055`)
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
