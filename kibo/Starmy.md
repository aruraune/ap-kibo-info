# Starmy

<img src="../img/kibo/500118.png" width="256" alt="Starmy">

JP スターミィ · id `500118` · element Light · tier 4 · race Unique, Beast · role Attack

> Starmy are much larger than Kirami, with more prominent gems on their chests. They can store more starlight and begin to glow when they've taken in all they can hold. Starmy are graceful, with long, bushy tails that shine faintly like a galaxy. Sitting primly, they have the poise of a lady. But in truth...

[← index](../README.md) · [Kibo Arena version](../arena/Starmy.md)

## Evolution

| <img src="../img/kibo/500117.png" width="96" alt=""><br>[Kirami](../kibo/Kirami.md) | → Lv60 | <img src="../img/kibo/500118.png" width="96" alt=""><br>**Starmy** |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Tending](../farm/README.md#tending) | 50–75 |

Home talents: [Hunting Pioneer](../home-talents/Hunting_Pioneer.md) I–III, [Hatching Boost](../home-talents/Hatching_Boost.md) I–III, [Hunting Intuition](../home-talents/Hunting_Intuition.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 2 points

  <img src="../img/spawn/500118_101.jpg" width="480" alt="Fleece City">

- **TBD Lv. 5** — 1 point
- **Tutorial - Minamoto Chiyo SSR2** — 1 point

## Special Skill

### Glimmer of Starlight — Special Skill

<img src="../img/skill/tex_icon_petskill_500118_01_8.png" width="48" alt="">

id `50011801` · JP 星灯りの煌めき · internal 星光璀璨 · element Light

Fires starlight shots, dealing Light DMG to enemies. Consumes 1 Light Mark to deal EX DMG.

> Releases all stored starlight, firing 6 starlight projectiles that deal {0} of ATK as Light DMG per 1 projectile. Then fires 1 gleaming projectile that deals {1} of ATK as Light DMG to enemies. Consumes 1 Light Mark to deal EX DMG 1 time.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 40.7% | 488.6% |
| 2 | 48.9% | 586.4% |
| 3 | 61.1% | 733% |
| 4 | 73.3% | 879.6% |
| 5 | 81.4% | 977.3% |

**Cooldown in battle:** 18 s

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
  *Developer note (machine-translated): Starlight - Charge 1 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173028` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173029` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - clear all marks — Dispel Charge 2 and Charge 3*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `520173034` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173031` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173030` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173032` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173033` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 1 — Apply Charge 2 to self 20s after entering combat*
  - then applies element `520173027`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*
  - then applies element `520173030`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*
  - then applies element `520173031`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*
  - then applies element `500118007`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173007` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `520173027` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach trail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173026` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500118007` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 2 — Apply Charge 3 to self 40s after entering combat*
  - then applies element `520173032`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*
  - then applies element `520173012`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*
  - then applies element `520173033`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*
  - then applies element `500118008`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173008` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `520173012` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500118008` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 1 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500118009` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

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
  *Developer note (machine-translated): Starmy exclusive skill damage (large) — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 488.6% of current ATK[0] of self |
  | 2 | none | 586.4% of current ATK[0] of self |
  | 3 | none | 733% of current ATK[0] of self |
  | 4 | none | 879.6% of current ATK[0] of self |
  | 5 | none | 977.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500118003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#48860\|2#0\|7#10000`

  Lv2: valueParam `1#58640\|2#0\|7#10000`

  Lv3: valueParam `1#73300\|2#0\|7#10000`

  Lv4: valueParam `1#87960\|2#0\|7#10000`

  Lv5: valueParam `1#97730\|2#0\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1 stack of Light Tuning — 1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500118012` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `999` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — 1hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `997` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — True damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |

  <details><summary>raw data</summary>

  element `996` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Starmy exclusive skill damage (small) — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40.7% of current ATK[0] of self |
  | 2 | none | 48.9% of current ATK[0] of self |
  | 3 | none | 61.1% of current ATK[0] of self |
  | 4 | none | 73.3% of current ATK[0] of self |
  | 5 | none | 81.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500118002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4070\|2#0\|7#10000`

  Lv2: valueParam `1#4890\|2#0\|7#10000`

  Lv3: valueParam `1#6110\|2#0\|7#10000`

  Lv4: valueParam `1#7330\|2#0\|7#10000`

  Lv5: valueParam `1#8140\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starmy exclusive skill trigger 1 — Self trigger*
  - condition 2 with param 520173030

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500118004` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starmy exclusive skill trigger 2 — Self trigger*
  - condition 2 with param 520173032

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500118005` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starmy exclusive skill trigger 3 — Self trigger*
  - condition 2 with param 520173030
  - condition 2 with param 520173032

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500118006` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

## Skills

### Celestial Light Rain — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508053_8.png" width="48" alt="">

id `508053` · JP 天輝の光雨 · internal 天辉光雨 · element Light

Rains down a dense barrage of beams, dealing Light DMG.

> Gathers light and rains down a dense cluster of beams above the target location, dealing up to {0} of ATK as Light DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 84.6% | 0% | 0% |
| 2 | 102.6% | 0% | 0% |
| 3 | 127.8% | 0% | 0% |
| 4 | 153% | 0% | 0% |
| 5 | 171% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final Version] - Piercing Laser - laser hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.7% of current ATK[0] of self |
  | 2 | none | 5.7% of current ATK[0] of self |
  | 3 | none | 7.1% of current ATK[0] of self |
  | 4 | none | 8.5% of current ATK[0] of self |
  | 5 | none | 9.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50805301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#470\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#710\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#850\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#950\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`308051002` FreezeFrame, `30806302` Fx

</details>

### Light Orb Follow-Up — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508011_8.png" width="48" alt="">

id `508011` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Gathers light and fires homing light projectiles at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] - Kibo damage - light orb*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50801101` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`308011002` FreezeFrame

</details>

## Co-op Attack

### Starmy's Claw Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_8.png" width="48" alt="">

id `50011803` · JP スターミィの爪撃 · internal 落星爪击 · element Light

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Punches enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Starmy combo damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500118001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173028` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173029` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - clear all marks — Dispel Charge 2 and Charge 3*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `520173034` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173031` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173030` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173032` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173033` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 1 — Apply Charge 2 to self 20s after entering combat*
  - then applies element `520173027`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*
  - then applies element `520173030`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*
  - then applies element `520173031`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*
  - then applies element `500118007`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173007` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `520173027` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach trail effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173026` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500118007` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 2 — Apply Charge 3 to self 40s after entering combat*
  - then applies element `520173032`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*
  - then applies element `520173012`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*
  - then applies element `520173033`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*
  - then applies element `500118008`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520173008` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `520173012` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500118008` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Starmy exclusive skill damage (large) — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 70% of current ATK[0] of self |
  | 3 | none | 70% of current ATK[0] of self |
  | 4 | none | 70% of current ATK[0] of self |
  | 5 | none | 70% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500118003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1 stack of Light Tuning — 1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500118012` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `999` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — 1hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `997` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — True damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |

  <details><summary>raw data</summary>

  element `996` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Starmy exclusive skill damage (small) — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 70% of current ATK[0] of self |
  | 3 | none | 70% of current ATK[0] of self |
  | 4 | none | 70% of current ATK[0] of self |
  | 5 | none | 70% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500118002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## World / fixed-slot skills

### 光-解密技能 — world skill: Attack

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light Attribute Decryption — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-光 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700108`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-光 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700208`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-光 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700308`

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

id `50011802`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Starlight — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520173` · JP 星灯り · internal 星光

Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

> Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Encapsulation — Contains 5 buffs*

  duration: 1

  <details><summary>raw data</summary>

  element `520173006` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 1 — Apply Charge 2 to self 20s after entering combat*
  - then applies element `520173027`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*
  - then applies element `520173030`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*
  - then applies element `520173031`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*
  - then applies element `500118007`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  duration: 1

  <details><summary>raw data</summary>

  element `520173007` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 2 dispels Charge 1*

  duration: 1

  <details><summary>raw data</summary>

  element `520173027` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach trail effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520173026` (ConfigTBuffElementParams) · combineType Cover, exitBattleClear True, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Hang bell effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520173028` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 1 — Attach tail effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520173029` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Hang bell effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520173030` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 2 — Attach tail effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520173031` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 2 — Permanent*

  duration: 1

  <details><summary>raw data</summary>

  element `500118007` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Self trigger 2 — Apply Charge 3 to self 40s after entering combat*
  - then applies element `520173032`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*
  - then applies element `520173012`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*
  - then applies element `520173033`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*
  - then applies element `500118008`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  duration: 1

  <details><summary>raw data</summary>

  element `520173008` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Hang bell effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520173032` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Clear effect — Charge 3 dispels Charge 2*

  duration: 1

  <details><summary>raw data</summary>

  element `520173012` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight - Charge 3 — Attach tail effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520173033` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill switches to tier 3 — Permanent*

  duration: 1

  <details><summary>raw data</summary>

  element `500118008` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

[other Kibo with this trait](../traits/Starlight_520173.md)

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
