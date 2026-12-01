# Galtigar

<img src="../img/kibo/500256.png" width="256" alt="Galtigar">

JP ガルティガー · id `500256` · element Ice · tier 5 · race Unique, Beast · role Attack

> Galtigar take their name from their long, swordlike fangs. Their razor-sharp claws are retractable, and sturdy bone armor around their forelegs and necks lets them attack and defend at once. Fierce and territorial, they attack enemies without hesitation.

[← index](../README.md) · [Kibo Arena version](../arena/Galtigar.md)

## Evolution

| <img src="../img/kibo/500254.png" width="96" alt=""><br>[Chiko](../kibo/Chiko.md) | → Lv40 | <img src="../img/kibo/500255.png" width="96" alt=""><br>[Teaga](../kibo/Teaga.md) | → Lv60 | <img src="../img/kibo/500256.png" width="96" alt=""><br>**Galtigar** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Element | 45–65 |

Home talents: Ice Element Expert I–III, Innate Element Crafter I–III, Elemental Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 2 points

  <img src="../img/spawn/500256_101.jpg" width="480" alt="Fleece City">

- **Tutorial - Starborn SR** — 1 point
- **Tutorial - Terara SR** — 1 point
- **Tutorial - Han Youyou SR** — 1 point
- **Tutorial - Faridah SSR** — 1 point
- **Tutorial - Ruby SSR** — 1 point
- **Tutorial - Anais SR** — 1 point
- **Tutorial - Starborn SSR** — 1 point

## Special Skill

### Ice Fang Sweep — Special Skill

<img src="../img/skill/tex_icon_petskill_500256_01_5.png" width="48" alt="">

id `50025601` · JP 氷牙のなぎ払い · internal 冰牙横扫 · element Ice

Increases this Kibo's CRIT Rate and repeatedly attacks enemies, dealing Ice DMG.

> Gains "CRIT Rate Up (S)", increasing own CRIT Rate by {0} for 16s. Also deals up to {1} of ATK as Ice DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 2.5% | 1133.8% | 3.3% |
| 2 | 2.5% | 1360.2% | 3.3% |
| 3 | 2.5% | 1699.8% | 3.3% |
| 4 | 2.5% | 2040% | 3.3% |
| 5 | 2.5% | 2266.8% | 3.3% |

**Cooldown in battle:** 18 s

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

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit rate increased by 1 — Crit rate increased by [2.5%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 250 |
  | 2 | 16 s | 250 |
  | 3 | 16 s | 250 |
  | 4 | 16 s | 250 |
  | 5 | 16 s | 250 |

  <details><summary>raw data</summary>

  element `540012` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Galtigar Slash (Right 1) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 85% of current ATK[0] of self |
  | 2 | none | 102% of current ATK[0] of self |
  | 3 | none | 127.5% of current ATK[0] of self |
  | 4 | none | 153% of current ATK[0] of self |
  | 5 | none | 170% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500256000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8500\|2#0`

  Lv2: valueParam `1#10200\|2#0`

  Lv3: valueParam `1#12750\|2#0`

  Lv4: valueParam `1#15300\|2#0`

  Lv5: valueParam `1#17000\|2#0`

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
  *Developer note (machine-translated): [Final] Exclusive - Galtigar Slash (Left 2) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 113.4% of current ATK[0] of self |
  | 2 | none | 136% of current ATK[0] of self |
  | 3 | none | 170% of current ATK[0] of self |
  | 4 | none | 204% of current ATK[0] of self |
  | 5 | none | 226.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500256002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11340\|2#0`

  Lv2: valueParam `1#13600\|2#0`

  Lv3: valueParam `1#17000\|2#0`

  Lv4: valueParam `1#20400\|2#0`

  Lv5: valueParam `1#22670\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Galtigar Ice Fang — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 141.7% of current ATK[0] of self |
  | 2 | none | 170% of current ATK[0] of self |
  | 3 | none | 212.5% of current ATK[0] of self |
  | 4 | none | 255% of current ATK[0] of self |
  | 5 | none | 283.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500256005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14170\|2#0`

  Lv2: valueParam `1#17000\|2#0`

  Lv3: valueParam `1#21250\|2#0`

  Lv4: valueParam `1#25500\|2#0`

  Lv5: valueParam `1#28340\|2#0`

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
  *Developer note (machine-translated): [Final] Exclusive - Galtigar Ice Surface Shatter — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 75.6% of current ATK[0] of self |
  | 2 | none | 90.7% of current ATK[0] of self |
  | 3 | none | 113.3% of current ATK[0] of self |
  | 4 | none | 136% of current ATK[0] of self |
  | 5 | none | 151.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500256006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7560\|2#0`

  Lv2: valueParam `1#9070\|2#0`

  Lv3: valueParam `1#11330\|2#0`

  Lv4: valueParam `1#13600\|2#0`

  Lv5: valueParam `1#15110\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Sharpfang Tiger Freeze Frame (Medium) — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500256001` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

## Skills

### Ice Blade Slash — Skill

<img src="../img/skill/tex_icon_petskill_503008_5.png" width="48" alt="">

id `503008` · JP 氷刃斬り · internal 冰刃斩 · element Ice

Slashes ahead, dealing Ice DMG to enemies in range.

> Slashes forward, dealing {0} of ATK as Ice DMG to enemies in the area 3 times.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 13.1% | 0% | 0% |
| 2 | 15.7% | 0% | 0% |
| 3 | 19.7% | 0% | 0% |
| 4 | 23.6% | 0% | 0% |
| 5 | 26.2% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Blade Slash - damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK[0] of self |
  | 2 | none | 15.7% of current ATK[0] of self |
  | 3 | none | 19.7% of current ATK[0] of self |
  | 4 | none | 23.6% of current ATK[0] of self |
  | 5 | none | 26.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701378` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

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

### Ice Spike Strike — Skill

<img src="../img/skill/tex_icon_PetSkillPool_503053_5.png" width="48" alt="">

id `503053` · JP 氷棘の一撃 · internal 冰棘冲击 · element Ice

Creates a line of ice spikes toward the enemy, dealing Ice DMG on hit.

> Creates a line of ice spikes toward the enemy, dealing up to {0} Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 85.3% | 0% | 0% |
| 2 | 102.2% | 0% | 0% |
| 3 | 127.7% | 0% | 0% |
| 4 | 153.5% | 0% | 0% |
| 5 | 170.4% | 0% | 0% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Spike Path - multi-hit damage on spawn — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 11.4% of current ATK[0] of self |
  | 2 | none | 13.6% of current ATK[0] of self |
  | 3 | none | 17% of current ATK[0] of self |
  | 4 | none | 20.5% of current ATK[0] of self |
  | 5 | none | 22.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50305301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1140\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1360\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2050\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2270\|2#0\|3#0\|7#10000`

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
  *Developer note (machine-translated): [Whitebox] Ice Spike Path - damage - knock-up*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 51.1% of current ATK[0] of self |
  | 2 | none | 61.4% of current ATK[0] of self |
  | 3 | none | 76.7% of current ATK[0] of self |
  | 4 | none | 92% of current ATK[0] of self |
  | 5 | none | 102.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50305302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7670\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9200\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10230\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Galtigar's Bite — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_5.png" width="48" alt="">

id `50025603` · JP ガルティガーの噛みつき · internal 利牙击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): [Final] Exclusive - Galtigar Break — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500256003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## Mounted Skill

### Leaping Ice Burst — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50025604_5.png" width="48" alt="">

id `50025605` · JP 氷爆跳躍撃 · internal 利牙虎-合击 · element Ice

Leaps forward and triggers an icy explosion on landing, freezing the ground and dealing up to {0} of ATK as Ice DMG to enemies.

> Leaps forward and triggers an icy explosion on landing, freezing the ground and dealing up to {0} of ATK as Ice DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 732.8% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Mount Galtigar Ice Fang — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 109.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500256011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10990\|2#0`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Mount Galtigar Ice Surface Shatter — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 171% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500256012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17100\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Sharpfang Tiger Freeze Frame (Medium) — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500256001` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

## World / fixed-slot skills

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-开心-冰 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700306`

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

id `50025602`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Wild Fangs — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101211` · JP 野生の牙 · internal 獠牙

Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

> Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When attacking a Break enemy, crit damage increased 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 3200 |

  <details><summary>raw data</summary>

  element `510121101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID CRI_DMG, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3200\|2#0`

  </details>

[other Kibo with this trait](../traits/Wild_Fangs.md)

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
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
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
