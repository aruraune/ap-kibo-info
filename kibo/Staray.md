# Staray

<img src="../img/kibo/500068.png" width="256" alt="Staray">

JP メテオール · id `500068` · element Water Attribute · tier 4 · race Unique, Scale · role Attack

Variant name: Variant Staray

> This Kibo can glide for hours on its broad, powerful wings and scatter poison at will to attack its enemies. When excited, it lets the poison out without meaning to, but it only causes paralysis or fainting and poses no threat to life.

[← index](../README.md) · [Kibo Arena version](../arena/Staray.md)

## Evolution

| <img src="../img/kibo/500066.png" width="96" alt=""><br>[Airay](../kibo/Airay.md) | → Lv30 | <img src="../img/kibo/500067.png" width="96" alt=""><br>[Flyly](../kibo/Flyly.md) | → Lv60 | <img src="../img/kibo/500068.png" width="96" alt=""><br>**Staray** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Watering | 20–35 |

Home talents: Watering Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 3 points

  <img src="../img/spawn/500068_100.jpg" width="480" alt="Sprout Valley">

- **Rockwall Shield Lv. 2** — 1 point
- **Rockwall Shield Lv. 3** — 1 point
- **Rapids Ward Lv. 2** — 1 point
- **TBD 2 Lv. 2** — 1 point
- **TBD 2 Lv. 3** — 1 point
- **Sprout Valley - Medium** — 1 point

## Special Skill

### Burst Flow — Special Skill

<img src="../img/skill/tex_icon_petskill_500068_01_6.png" width="48" alt="">

id `50006801` · JP バーストフロー · internal 水流激涌 · element Water Attribute

Attacks in a cone, dealing Water DMG to enemies. Consumes 1 Water Mark to deal EX DMG 1 time.

> Fires 8 Water Pillars in a cone ahead, dealing {0} of ATK as Water DMG per 1 pillar. Also fires 3 large Water Pillars straight ahead, dealing up to {1} of ATK as Water DMG to enemies. Consumes 1 Water Mark to deal EX DMG 1 time.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 135.7% | 1357.3% |
| 2 | 162.9% | 1629% |
| 3 | 203.6% | 2035.9% |
| 4 | 244.3% | 2443.2% |
| 5 | 271.5% | 2714.9% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flyly Water Surge Continuous Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135.7% of current ATK[0] of self |
  | 2 | none | 162.9% of current ATK[0] of self |
  | 3 | none | 203.6% of current ATK[0] of self |
  | 4 | none | 244.3% of current ATK[0] of self |
  | 5 | none | 271.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13570\|2#0\|7#10000`

  Lv2: valueParam `1#16290\|2#0\|7#10000`

  Lv3: valueParam `1#20360\|2#0\|7#10000`

  Lv4: valueParam `1#24430\|2#0\|7#10000`

  Lv5: valueParam `1#27150\|2#0\|7#10000`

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
  *Developer note (machine-translated): [Final] Flyly Water Surge Finishing Explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 325.8% of current ATK[0] of self |
  | 2 | none | 390.9% of current ATK[0] of self |
  | 3 | none | 488.6% of current ATK[0] of self |
  | 4 | none | 586.4% of current ATK[0] of self |
  | 5 | none | 651.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#32580\|2#0\|7#10000`

  Lv2: valueParam `1#39090\|2#0\|7#10000`

  Lv3: valueParam `1#48860\|2#0\|7#10000`

  Lv4: valueParam `1#58640\|2#0\|7#10000`

  Lv5: valueParam `1#65150\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500068004` (ConfigTFreezeFrameElementParams) · combineType Cover, elementType FreezeFrameElement

  </details>

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Staray resonance echo consumption*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500068015` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `899` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Resonance Overlimit damage — Water Resonance Overlimit damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [850]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [850]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [850]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [850]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [850]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `897` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **DEF +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Resonance — Water Resonance defense reduction*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [850]*-50/10000` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [850]*-50/10000` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [850]*-50/10000` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [850]*-50/10000` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [850]*-50/10000` |

  <details><summary>raw data</summary>

  element `898` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 107203 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Staray Water Surge continuous attack long knock-up*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK[0] of self |
  | 2 | none | 195.5% of current ATK[0] of self |
  | 3 | none | 244.3% of current ATK[0] of self |
  | 4 | none | 293.2% of current ATK[0] of self |
  | 5 | none | 325.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

  </details>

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

## Skills

### Baptism of the Deep — Skill

<img src="../img/skill/tex_icon_petskill_502008_6.png" width="48" alt="">

id `502063` · JP 淵流の洗礼 · internal 渊流洗礼 · element Water Attribute

Continuously fires a powerful jet of water forward, dealing Water DMG and increasing the Water DMG enemies take.

> Continuously fires a fierce jet of water forward, dealing up to {0} of ATK as Water DMG. Inflicts "Water DMG Taken Up (L)", increasing enemy Water DMG Taken by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 61.2% | 9% | 0% |
| 2 | 73.6% | 9% | 0% |
| 3 | 92% | 9% | 0% |
| 4 | 110.4% | 9% | 0% |
| 5 | 122.8% | 9% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Flow L3 - Abyssal Baptism Damage — 23%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15.3% of current ATK[0] of self |
  | 2 | none | 18.4% of current ATK[0] of self |
  | 3 | none | 23% of current ATK[0] of self |
  | 4 | none | 27.6% of current ATK[0] of self |
  | 5 | none | 30.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50206301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1840\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2300\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2760\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3070\|2#0\|3#0\|7#10000`

  </details>

- **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Water element resistance down 2 — Water element resistance down [9.00%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -900 |
  | 2 | 16 s | -900 |
  | 3 | 16 s | -900 |
  | 4 | 16 s | -900 |
  | 5 | 16 s | -900 |

  <details><summary>raw data</summary>

  element `540053` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

### Bubble — Skill

<img src="../img/skill/tex_icon_petskill_502017_6.png" width="48" alt="">

id `502091` · JP バブル · internal 水泡 · element Water Attribute

Fires small bubbles at enemies, dealing Water DMG and reducing enemy ATK.

> Fires 3 small bubbles that drift slowly toward the enemy. Deals {0} of ATK as Water DMG per 1 bubble. Inflicts "ATK Down (S)" on enemies, reducing their ATK by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.4% | 2.5% | 0% |
| 2 | 5.3% | 2.5% | 0% |
| 3 | 6.6% | 2.5% | 0% |
| 4 | 8% | 2.5% | 0% |
| 5 | 8.9% | 2.5% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bubble L1 - bubble damage — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.4% of current ATK[0] of self |
  | 2 | none | 5.3% of current ATK[0] of self |
  | 3 | none | 6.6% of current ATK[0] of self |
  | 4 | none | 8% of current ATK[0] of self |
  | 5 | none | 8.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50209101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#530\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#800\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#890\|2#0\|3#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Physical ATK down 1 — Physical ATK down by [2.50%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2.5% |
  | 2 | 16 s | -2.5% |
  | 3 | 16 s | -2.5% |
  | 4 | 16 s | -2.5% |
  | 5 | 16 s | -2.5% |

  <details><summary>raw data</summary>

  element `540042` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

## Co-op Attack

### Star Tail — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50006804` · JP スターテール · internal 星尾击 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Punches enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet combo attack freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600010` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Universal Combo screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600011` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Staray combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Tidal Torrent — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50006805_6.png" width="48" alt="">

id `50006806` · JP 連潮の激流 · internal 坐骑技能 · element Water Attribute

Fires Water Pillars ahead in succession, dealing {0} of ATK as Water DMG per 1 pillar.

> Fires Water Pillars ahead in succession, dealing {0} of ATK as Water DMG per 1 pillar.

| Lv | {0} |
|---|---|
| 1 | 122.2% |

**Cooldown in battle:** 12 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Staray mount skill Water Surge*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12220\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## World / fixed-slot skills

### Water - Puzzle Skill — world skill: Attack

<img src="../img/skill/tex_icon_petskill_502003_6.png" width="48" alt="">

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700302`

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

id `50006803`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Water-Storing Throat — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101225` · JP 蓄水の喉 · internal 蓄水喉

Increases this Kibo's Water DMG by 14%.

> Increases this Kibo's Water DMG by 14%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Water Storage Throat — Every 20s, self gains large Water attribute damage increase, lasting 5s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1400 |

  <details><summary>raw data</summary>

  element `510122501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Water-Storing_Throat.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce I](../factors/Fierce_I.md) (`532050`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Innate factor pool: [Jovial I](../factors/Jovial_I.md) (`532044`)
- Innate factor pool: [Jovial II](../factors/Jovial_II.md) (`532045`)
- Innate factor pool: [Jovial III](../factors/Jovial_III.md) (`532046`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
