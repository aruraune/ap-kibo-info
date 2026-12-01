# Maelshark

<img src="../img/kibo/500295.png" width="256" alt="Maelshark">

JP メイルジャーク · id `500295` · element Water Attribute, Fire Attribute · tier 5 · race Unique, Scale · role Attack

> Maelsharks, renowned for their aggressive habits, swim at speeds beyond their massive size and possess top-tier swimming abilities among underwater warts. As a fierce hunter, his instincts are sharp, and his incredible sense of smell accurately distinguishes the direction and distance of the source. Once he locks on the target and attacks, fierce flames erupt in his powerful arms, unleashing an instant blow to take down the enemy!

[← index](../README.md) · [Kibo Arena version](../arena/Maelshark.md)

## Evolution

| <img src="../img/kibo/500293.png" width="96" alt=""><br>[Puffershark](../kibo/Puffershark.md) | → Lv40 | <img src="../img/kibo/500294.png" width="96" alt=""><br>[Rageshark](../kibo/Rageshark.md) | → Lv60 | <img src="../img/kibo/500295.png" width="96" alt=""><br>**Maelshark** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Watering](../farm/README.md#watering) | 40–60 |
| [Kindling](../farm/README.md#kindling) | 40–60 |

Home talents: [Innate Refiner](../home-talents/Innate_Refiner.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_300303.md) I–III, [Refining Pioneer](../home-talents/Refining_Pioneer.md) I–III, [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302021.png" width="48" alt=""> | [Gleaming Scale Film](../materials/Gleaming_Scale_Film.md) | 1 | 12 min | 5 |
| <img src="../img/material/302014.png" width="48" alt=""> | [Ghostlight Scale](../materials/Ghostlight_Scale.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 2 points

  <img src="../img/spawn/500295_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Maelshark's infiltration — Special Skill

<img src="../img/skill/tex_icon_petskill_500295_01_6.png" width="48" alt="">

id `50029501` · JP メイルジャークの潜行 · internal 潜行狂鲨 · element Water Attribute

Attacks enemies, dealing Water DMG and granting all allies 1 Water Mark. While "High Heat" is active, deals Fire DMG instead. "Charged Burn": Own CRIT Rate increases some time after the start of battle. It rises further after gaining "High Heat".

> Swims toward enemies and leaps to attack, dealing up to {0} of ATK as Water DMG. Dives underground, then bursts out and rams enemies for up to {1} of ATK as Water DMG. Grants all allies 1 Water Mark. While "High Heat" is active, the ram instead deals up to {2} of ATK as Fire DMG. "Charged Burn": 20s after combat starts, gains "Low Heat", increasing CRIT Rate by {3}. At 40s, gains "High Heat", increasing CRIT Rate by {4}.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 543% | 814.2% | 814.2% | 5% | 10% |
| 2 | 651.6% | 977.4% | 977.4% | 5% | 10% |
| 3 | 814.4% | 1221.6% | 1221.6% | 5% | 10% |
| 4 | 977.2% | 1465.8% | 1465.8% | 5% | 10% |
| 5 | 1085.8% | 1629% | 1629% | 5% | 10% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `850` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water Ball damage amplification increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `854` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - Stealth Burst - Slash — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 271.5% of current ATK[0] of self |
  | 2 | none | 325.8% of current ATK[0] of self |
  | 3 | none | 407.2% of current ATK[0] of self |
  | 4 | none | 488.6% of current ATK[0] of self |
  | 5 | none | 542.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500295101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#27150\|2#0\|7#10000`

  Lv2: valueParam `1#32580\|2#0\|7#10000`

  Lv3: valueParam `1#40720\|2#0\|7#10000`

  Lv4: valueParam `1#48860\|2#0\|7#10000`

  Lv5: valueParam `1#54290\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - Stealth Burst - Impact - Water — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135.7% of current ATK[0] of self |
  | 2 | none | 162.9% of current ATK[0] of self |
  | 3 | none | 203.6% of current ATK[0] of self |
  | 4 | none | 244.3% of current ATK[0] of self |
  | 5 | none | 271.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500295102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13570\|2#0\|7#10000`

  Lv2: valueParam `1#16290\|2#0\|7#10000`

  Lv3: valueParam `1#20360\|2#0\|7#10000`

  Lv4: valueParam `1#24430\|2#0\|7#10000`

  Lv5: valueParam `1#27150\|2#0\|7#10000`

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
  *Developer note (machine-translated): Combo jump trigger*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `500295001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Stealth invincibility*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `500295104` (ConfigTImmuneElementParams) · combineType Cover, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Clear invincibility*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `500295105` (ConfigTImmuneElementParams) · combineType Cover, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

<details><summary>visual-only effects (2)</summary>

`600014` Fx, `500295106` FreezeFrame

</details>

## Skills

### Water Shot Launch — Skill

<img src="../img/skill/tex_icon_petskill_502010_6.png" width="48" alt="">

id `502013` · JP 水弾発射 · internal 弹射水弹 · element Water Attribute

Fires a large bouncing Water Orb at enemies. It splashes and rebounds on hitting the ground, dealing Water DMG.

> Fires 1 large bouncing water ball at enemies, dealing {0} of ATK as Water DMG. Every time it hits the ground, it splashes and bounces, dealing {1} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17% | 68.2% | 0% |
| 2 | 20.4% | 81.8% | 0% |
| 3 | 25.6% | 102.3% | 0% |
| 4 | 30.7% | 122.7% | 0% |
| 5 | 34.1% | 136.3% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3-Water Burst Bomb Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 20.4% of current ATK[0] of self |
  | 3 | none | 25.6% of current ATK[0] of self |
  | 4 | none | 30.7% of current ATK[0] of self |
  | 5 | none | 34.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2040\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3-Wave Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 68.2% of current ATK[0] of self |
  | 2 | none | 81.8% of current ATK[0] of self |
  | 3 | none | 102.3% of current ATK[0] of self |
  | 4 | none | 122.7% of current ATK[0] of self |
  | 5 | none | 136.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6820\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#8180\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#10230\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#12270\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#13630\|2#0\|3#0\|7#10000`

  </details>

### Bubble Depth Charge — Skill

<img src="../img/skill/tex_icon_petskill_502007_6.png" width="48" alt="">

id `502102` · JP バブル爆雷 · internal 泡泡雷 · element Water Attribute

Creates a bubble near the enemy. It explodes on hit, dealing Water DMG and reducing the enemy's ATK.

> Conjures several floating bubbles near enemies. They explode on hit, dealing {0} of ATK as Water DMG per 1 explosion. Inflicts "ATK Down (L)", reducing enemy ATK by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.2% | 5% | 0% |
| 2 | 8.6% | 5% | 0% |
| 3 | 10.8% | 5% | 0% |
| 4 | 13% | 5% | 0% |
| 5 | 14.4% | 5% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bubble Mine L2 - damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.2% of current ATK[0] of self |
  | 2 | none | 8.6% of current ATK[0] of self |
  | 3 | none | 10.8% of current ATK[0] of self |
  | 4 | none | 13% of current ATK[0] of self |
  | 5 | none | 14.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50210201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#720\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#860\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1080\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1300\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1440\|2#0\|3#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Physical attack decreased by 2 — Physical attack decreased by [5.0%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -5% |
  | 2 | 16 s | -5% |
  | 3 | 16 s | -5% |
  | 4 | 16 s | -5% |
  | 5 | 16 s | -5% |

  <details><summary>raw data</summary>

  element `540043` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

## Co-op Attack

### Maelshark's Torrent — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50029504` · JP メイルジャークの激流 · internal 狂鲨激流 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires a Water Pillar at enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauges.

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

  element `500295401` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Searing Charge — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50029505_1.png" width="48" alt="">

id `50029505` · JP 灼熱の突進 · internal 爆燃加速 · element Fire Attribute

Glows red-hot, dealing {0} of ATK as Fire DMG to enemies hit. Increases this Kibo's underwater Movement Speed by 20% for 20s.

> Glows red-hot, dealing {0} of ATK as Fire DMG to enemies hit. Increases this Kibo's underwater Movement Speed by 20% for 20s.

| Lv | {0} |
|---|---|
| 1 | 1221.6% |

**Cooldown in battle:** 30 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mount - Encapsulation*

  duration: 1

  <details><summary>raw data</summary>

  element `500295500` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **PER_SPEED_SWIM flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mount - Speed-up*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `500295501` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID PER_SPEED_SWIM, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mount - Collision*

  duration: 1

  <details><summary>raw data</summary>

  element `500295502` (ConfigTAreaElementParams) · maxCount -1, combineType Cover, elementType Area

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  duration: 1

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mount - Damage*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500295503` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#122160\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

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

  duration: 1 · damage: none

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

### 火-解密技能 — slot 507

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-火 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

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

id `50029503`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charged Burn — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520168` · JP チャージ燃焼 · internal 蓄力燃烧

20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

> 20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - main element — Trigger on battle start*
  - then applies element `520168002`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - trigger 1 — Triggers at 20s*
  - then applies element `520168004`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - trigger 2 — Triggers at 40s*

  duration: 1

  <details><summary>raw data</summary>

  element `520168001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - trigger 1 — Triggers at 20s*
  - then applies element `520168003`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn-Effect 1 — Crit rate increased*

  duration: 1

  <details><summary>raw data</summary>

  element `520168002` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn-Effect 1 — Crit rate increased*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `520168003` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - trigger 2 — Triggers at 40s*
  - then applies element `520168005`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - Effect 2 — Crit rate increased*
  - then applies element `520168006`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Slow Burn - clear effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520168004` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - Effect 2 — Crit rate increased*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `520168005` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Slow Burn - clear effect*

  duration: 1

  <details><summary>raw data</summary>

  element `520168006` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

[other Kibo with this trait](../traits/Charged_Burn.md)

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
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
