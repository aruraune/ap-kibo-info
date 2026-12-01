# Flufous

<img src="../img/kibo/500249.png" width="256" alt="Flufous">

JP フルーフォウス · id `500249` · element Lightning · tier 4 · race Unique, Beast · role Attack

> Beneath the fur around its neck, Flufous has a special layer of hair that quickly puffs into a ring when enough air passes through it. The ring is soft and fluffy, like a donut. Its long, slender tail, covered in spines, is its secret weapon.

[← index](../README.md) · [Kibo Arena version](../arena/Flufous.md)

## Evolution

| <img src="../img/kibo/500247.png" width="96" alt=""><br>[Frau](../kibo/Frau.md) | → Lv40 | <img src="../img/kibo/500248.png" width="96" alt=""><br>[Ballmou](../kibo/Ballmou.md) | → Lv60 | <img src="../img/kibo/500249.png" width="96" alt=""><br>**Flufous** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 50–70 |

Home talents: Innate Spinner I–III, Innate Miller I–III, Innate Tanner I–III, Spinning Pioneer I–III, Tanning Pioneer I–III, Milling Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 5 points

  <img src="../img/spawn/500249_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Overload Discharge — Special Skill

<img src="../img/skill/tex_icon_petskill_500249_01_7.png" width="48" alt="">

id `50024901` · JP オーバーロード放電 · internal 过载放电 · element Lightning

Rams enemies and creates an electric field, dealing Lightning DMG. Consumes 1 Lightning Mark to deal EX DMG 1 time.

> Charges the enemy and unleashes a burst of lightning, dealing up to {0} of ATK as Lightning DMG. Also releases 5 roaming orbs of ball lightning. Every 4s for 10s, the orbs discharge at nearby enemies, dealing {1} of ATK as Lightning DMG per 1 discharge. Consumes 1 Lightning Mark to deal EX DMG 1 time.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 651.7% | 855.4% |
| 2 | 781.9% | 1026.2% |
| 3 | 977.1% | 1282.4% |
| 4 | 1172.4% | 1539.2% |
| 5 | 1303.4% | 1710.2% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): Exclusive 1 - Discharge - Electric Shock*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 61.1% of current ATK[0] of self |
  | 2 | none | 73.3% of current ATK[0] of self |
  | 3 | none | 91.6% of current ATK[0] of self |
  | 4 | none | 109.9% of current ATK[0] of self |
  | 5 | none | 122.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6110\|2#0\|7#10000`

  Lv2: valueParam `1#7330\|2#0\|7#10000`

  Lv3: valueParam `1#9160\|2#0\|7#10000`

  Lv4: valueParam `1#10990\|2#0\|7#10000`

  Lv5: valueParam `1#12220\|2#0\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 1 - Discharge - pull*

  | Lv | duration |
  |---|---|
  | 1 | 0.2 s |
  | 2 | 0.2 s |
  | 3 | 0.2 s |
  | 4 | 0.2 s |
  | 5 | 0.2 s |

  <details><summary>raw data</summary>

  element `500249007` (ConfigTDisplacementElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType DisplacementElement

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

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 1 - Discharge - mark consumption*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500249018` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lightning-attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `299` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lightning-attribute overdrive damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `296` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lightning-attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `294` (ConfigTTriggerElementParams) · combineType Coexist, elementType TriggerElement

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lightning-attribute overdrive defense percentage penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |

  <details><summary>raw data</summary>

  element `293` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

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

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 1 - Discharge - Lightning vulnerability debuff*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 12 s | -410 |
  | 2 | 12 s | -410 |
  | 3 | 12 s | -410 |
  | 4 | 12 s | -410 |
  | 5 | 12 s | -410 |

  <details><summary>raw data</summary>

  element `500249006` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency -1, attributeID ELEC_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-410\|2#0\|7#10000`

  Lv2: valueParam `1#-410\|2#0\|7#10000`

  Lv3: valueParam `1#-410\|2#0\|7#10000`

  Lv4: valueParam `1#-410\|2#0\|7#10000`

  Lv5: valueParam `1#-410\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Discharge - Final Impact*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK[0] of self |
  | 2 | none | 195.5% of current ATK[0] of self |
  | 3 | none | 244.3% of current ATK[0] of self |
  | 4 | none | 293.2% of current ATK[0] of self |
  | 5 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Discharge - Ball Lightning*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 61.1% of current ATK[0] of self |
  | 2 | none | 73.3% of current ATK[0] of self |
  | 3 | none | 91.6% of current ATK[0] of self |
  | 4 | none | 109.9% of current ATK[0] of self |
  | 5 | none | 122.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6110\|2#0\|7#10000`

  Lv2: valueParam `1#7330\|2#0\|7#10000`

  Lv3: valueParam `1#9160\|2#0\|7#10000`

  Lv4: valueParam `1#10990\|2#0\|7#10000`

  Lv5: valueParam `1#12220\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Discharge - Current*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |
  | 2 | none | 146.6% of current ATK[0] of self |
  | 3 | none | 183.2% of current ATK[0] of self |
  | 4 | none | 219.9% of current ATK[0] of self |
  | 5 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12220\|2#0\|7#10000`

  Lv2: valueParam `1#14660\|2#0\|7#10000`

  Lv3: valueParam `1#18320\|2#0\|7#10000`

  Lv4: valueParam `1#21990\|2#0\|7#10000`

  Lv5: valueParam `1#24430\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Discharge - Lightning DoT*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 61.1% of current ATK[0] of self |
  | 2 | none | 61.1% of current ATK[0] of self |
  | 3 | none | 61.1% of current ATK[0] of self |
  | 4 | none | 61.1% of current ATK[0] of self |
  | 5 | none | 61.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249017` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6110\|2#0\|7#10000`

  Lv2: valueParam `1#6110\|2#0\|7#10000`

  Lv3: valueParam `1#6110\|2#0\|7#10000`

  Lv4: valueParam `1#6110\|2#0\|7#10000`

  Lv5: valueParam `1#6110\|2#0\|7#10000`

  </details>

## Skills

### Lightning Swarm — Skill

<img src="../img/skill/tex_icon_PetSkillPool_507114_7.png" width="48" alt="">

id `507114` · JP 稲妻の群れ · internal 闪电集群 · element Lightning

Unleashes several bursts of Chain Lightning in succession, dealing Lightning DMG to enemies.

> Unleashes 8 bursts of Chain Lightning in succession, dealing {0} of ATK as Lightning DMG to enemies hit every 0.15s.

| Lv | {0} |
|---|---|
| 1 | 14.4% |
| 2 | 17.3% |
| 3 | 21.6% |
| 4 | 25.9% |
| 5 | 28.8% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] One-Character Repeating Crossbow - Chain Lightning Damage — 3%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 14.4% of current ATK[0] of self |
  | 2 | none | 17.3% of current ATK[0] of self |
  | 3 | none | 21.6% of current ATK[0] of self |
  | 4 | none | 25.9% of current ATK[0] of self |
  | 5 | none | 28.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50711401` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1440\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1730\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2160\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2590\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2880\|2#0\|3#0\|7#10000`

  </details>

### Lightning Orb Ring — Skill

<img src="../img/skill/tex_icon_petskill_507018_7.png" width="48" alt="">

id `507082` · JP 雷球輪射 · internal 雷球轮射 · element Lightning

Launches small Thunder Balls in quick succession over 2 volleys, dealing Lightning DMG to enemies. After every 5 uses of this skill, the next 1 use fires 1 large Thunder Ball and several small Thunder Balls at once, dealing Lightning DMG to enemies.

> Fires 8 small Lightning Orbs in 2 volleys, dealing {0} of ATK as Lightning DMG per 1 orb. After every 5 uses of this skill, the next 1 use fires 1 large Lightning Orb and 12 small ones at once. The large orb deals {1} of ATK as Lightning DMG to enemies it hits every 0.1s. The small orbs deal {2} of ATK as Lightning DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.8% | 5.8% | 5.8% |
| 2 | 7% | 7% | 7% |
| 3 | 8.7% | 8.7% | 8.7% |
| 4 | 10.5% | 10.5% | 10.5% |
| 5 | 11.7% | 11.7% | 11.7% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Count Trigger*
  - condition 5 with param 507082
  - then applies element `50708202`
  - then applies element `50708203`

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `50708201` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Switch Sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `50708202` (ConfigTSwitchSkillIndexElementParams) · combineType Coexist, combineNumber 1, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Clear Trigger*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50708203` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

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
  *Developer note (machine-translated): [Final] Drone - Electric Rapid Fire - Small Bullet Damage — 7%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.8% of current ATK[0] of self |
  | 2 | none | 7% of current ATK[0] of self |
  | 3 | none | 8.7% of current ATK[0] of self |
  | 4 | none | 10.5% of current ATK[0] of self |
  | 5 | none | 11.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50708205` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#580\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#700\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1170\|2#0\|3#0\|7#10000`

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Clear Skill Switch*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50708204` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Co-op Attack

### Flufous's Sweep — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50024904` · JP フルーフォウスのなぎ払い · internal 翼鼠挥击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Punches the enemy, dealing {0} of ATK as Lightning DMG and heavy damage to its Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249011` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50024903` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Warm Down — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101213` · JP 温かい綿毛 · internal 温暖绒毛

Increases DMG dealt by its Kibo Skills by 80%.

> Increases DMG dealt by its Kibo Skills by 80%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Condensed Light Fluff Feather — Kibo skill (non-special skill) damage increased by 50%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 8000 |

  <details><summary>raw data</summary>

  element `510121301` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency 999999, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#8000\|2#0`

  </details>

[other Kibo with this trait](../traits/Warm_Down.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
