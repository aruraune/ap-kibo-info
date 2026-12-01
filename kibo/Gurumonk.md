# Gurumonk

<img src="../img/kibo/500131.png" width="256" alt="Gurumonk">

JP グルマンク · id `500131` · element Lightning · tier 4 · race Unique, Beast · role Attack

> Gurumonk cuts an imposing figure with its slender body and nimble limbs. Its long, arcing tail is marked with black and white rings. Often tasked with protecting its troop, it uses its size and its cry to intimidate hostile intruders and drive them off.

[← index](../README.md) · [Kibo Arena version](../arena/Gurumonk.md)

## Evolution

| <img src="../img/kibo/500129.png" width="96" alt=""><br>[Homey](../kibo/Homey.md) | → Lv40 | <img src="../img/kibo/500130.png" width="96" alt=""><br>[Waokey](../kibo/Waokey.md) | → Lv60 | <img src="../img/kibo/500131.png" width="96" alt=""><br>**Gurumonk** |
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

- **Fleece City** — 2 points

  <img src="../img/spawn/500131_101.jpg" width="480" alt="Fleece City">

- **Azure Thunder Boon Lv. 5** — 1 point
- **Tutorial - Peipei SSR2** — 1 point
- **Tutorial - Pengpeng SR** — 1 point
- **Tutorial - Nono SR** — 1 point

## Special Skill

### Great Ape's Scratch — Special Skill

<img src="../img/skill/tex_icon_petskill_500131_01_7.png" width="48" alt="">

id `50013101` · JP 大猿のひっかき · internal 环影连击 · element Lightning

Repeatedly attacks enemies, dealing Lightning DMG and increasing this Kibo's CRIT DMG for 16s. Also grants all allies 1 Lightning Mark.

> Repeatedly attacks enemies, dealing up to {0} of ATK as Lightning DMG. Gains "CRIT DMG Up (S)", increasing CRIT DMG by {1} for 16s. Grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1629.1% | 4.5% | 2.3% |
| 2 | 1954.7% | 4.5% | 2.3% |
| 3 | 2443.1% | 4.5% | 2.3% |
| 4 | 2931.5% | 4.5% | 2.3% |
| 5 | 3257.1% | 4.5% | 2.3% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Gurumonk claw strike (weak) (left) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 148.1% of current ATK[0] of self |
  | 2 | none | 177.7% of current ATK[0] of self |
  | 3 | none | 222.1% of current ATK[0] of self |
  | 4 | none | 266.5% of current ATK[0] of self |
  | 5 | none | 296.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14810\|2#0\|7#10000`

  Lv2: valueParam `1#17770\|2#0\|7#10000`

  Lv3: valueParam `1#22210\|2#0\|7#10000`

  Lv4: valueParam `1#26650\|2#0\|7#10000`

  Lv5: valueParam `1#29610\|2#0\|7#10000`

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

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gurumonk freeze frame (short) — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500131007` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Gurumonk claw strike (weak) (right) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 148.1% of current ATK[0] of self |
  | 2 | none | 177.7% of current ATK[0] of self |
  | 3 | none | 222.1% of current ATK[0] of self |
  | 4 | none | 266.5% of current ATK[0] of self |
  | 5 | none | 296.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14810\|2#0\|7#10000`

  Lv2: valueParam `1#17770\|2#0\|7#10000`

  Lv3: valueParam `1#22210\|2#0\|7#10000`

  Lv4: valueParam `1#26650\|2#0\|7#10000`

  Lv5: valueParam `1#29610\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Gurumonk claw strike (strong) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 148.1% of current ATK[0] of self |
  | 2 | none | 177.7% of current ATK[0] of self |
  | 3 | none | 222.1% of current ATK[0] of self |
  | 4 | none | 266.5% of current ATK[0] of self |
  | 5 | none | 296.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14810\|2#0\|7#10000`

  Lv2: valueParam `1#17770\|2#0\|7#10000`

  Lv3: valueParam `1#22210\|2#0\|7#10000`

  Lv4: valueParam `1#26650\|2#0\|7#10000`

  Lv5: valueParam `1#29610\|2#0\|7#10000`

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
  *Developer note (machine-translated): [Final] Exclusive - Gurumonk claw strike (strong) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 148.1% of current ATK[0] of self |
  | 2 | none | 177.7% of current ATK[0] of self |
  | 3 | none | 222.1% of current ATK[0] of self |
  | 4 | none | 266.5% of current ATK[0] of self |
  | 5 | none | 296.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14810\|2#0\|7#10000`

  Lv2: valueParam `1#17770\|2#0\|7#10000`

  Lv3: valueParam `1#22210\|2#0\|7#10000`

  Lv4: valueParam `1#26650\|2#0\|7#10000`

  Lv5: valueParam `1#29610\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gurumonk freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500131003` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [General] - Crit damage increased (small) — Kibo \| Crit damage increased by [4.5%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 450 |
  | 2 | 16 s | 450 |
  | 3 | 16 s | 450 |
  | 4 | 16 s | 450 |
  | 5 | 16 s | 450 |

  <details><summary>raw data</summary>

  element `540014` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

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

### Thunderstorm — Skill

<img src="../img/skill/tex_icon_petskill_507014_7.png" width="48" alt="">

id `507043` · JP サンダーストーム · internal 雷电风暴 · element Lightning

Calls down 2 consecutive lightning strikes nearby, dealing Lightning DMG to enemies in the area per 1 strike.

> Calls down a total of 10 lightning bolts in 2 waves around self. Each 1 bolt deals up to {0} of ATK as Lightning DMG to enemies in range.

| Lv | {0} |
|---|---|
| 1 | 85.2% |
| 2 | 102.2% |
| 3 | 127.8% |
| 4 | 153.4% |
| 5 | 170.4% |

**Cooldown in battle:** 17 s · starts on cooldown for 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Thunderstorm - damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 42.6% of current ATK[0] of self |
  | 2 | none | 51.1% of current ATK[0] of self |
  | 3 | none | 63.9% of current ATK[0] of self |
  | 4 | none | 76.7% of current ATK[0] of self |
  | 5 | none | 85.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50704301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4260\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#6390\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7670\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#8520\|2#0\|3#0\|7#10000`

  </details>

### Electric Shock — Skill

<img src="../img/skill/tex_icon_petskill_507011_7.png" width="48" alt="">

id `507021` · JP 電撃 · internal 电击 · element Lightning

Releases Chain Lightning, dealing Lightning DMG to 1 enemy and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's action.

> Strikes 1 enemy with Chain Lightning, dealing up to {0} of ATK as Lightning DMG and inflicting 2 stacks of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | {0} |
|---|---|
| 1 | 22% |
| 2 | 26% |
| 3 | 33% |
| 4 | 39.5% |
| 5 | 43.5% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Link** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): [Final] Discharge - chain*

  | Lv | duration |
  |---|---|
  | 1 | 0.7 s |
  | 2 | 0.7 s |
  | 3 | 0.7 s |
  | 4 | 0.7 s |
  | 5 | 0.7 s |

  <details><summary>raw data</summary>

  element `50702102` (ConfigTLinkElementParams) · combineType MutuallyExclusive, elementType LinkElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Discharge - current damage — 2%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.4% of current ATK[0] of self |
  | 2 | none | 5.2% of current ATK[0] of self |
  | 3 | none | 6.6% of current ATK[0] of self |
  | 4 | none | 7.9% of current ATK[0] of self |
  | 5 | none | 8.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50702104` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#870\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### The Thunder Claw of the Gurumonk — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50013103` · JP グルマンクの雷爪 · internal 环影雷爪 · element Lightning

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
  *Developer note (machine-translated): [Final] Pet Gurumonk combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Lightning Claw Assault — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50013104_7.png" width="48" alt="">

id `50013105` · JP 雷爪襲撃 · internal 雷爪扑袭 · element Lightning

Pounces forward and claws enemies, dealing up to {0} of ATK as Lightning DMG. Deals 2400 DMG to trees.

> Pounces forward and claws enemies, dealing up to {0} of ATK as Lightning DMG. Deals 2400 DMG to trees.

| Lv | {0} |
|---|---|
| 1 | 732.9% |

**Cooldown in battle:** 4 s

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
  *Developer note (machine-translated): [Mount] Mount skill damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131016` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#24430\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Mount gather-item damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount Temporary] Gurumonk - Exclusive 1 - screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500131017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

id `50013102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Steel Tail — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101206` · JP 鋼の尾 · internal 钢尾

Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

> Critical hits inflict "Laceration" on enemies, dealing Non-elemental DMG equal to 2% of ATK every 1s (max 3 stacks, lasts 30s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Blade Tail — On crit, apply Bleed to the target, dealing 20% of ATK as non-elemental true damage, lasting 15s, stacking up to 3 times;*
  - then applies element `14003`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510120601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dot Damage Universal Bleed*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |

  <details><summary>raw data</summary>

  element `14003` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 3, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

[other Kibo with this trait](../traits/Steel_Tail.md)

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
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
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
