# Phantomfly

<img src="../img/kibo/500185.png" width="256" alt="Phantomfly">

JP モルフォーレ · id `500185` · element Wind, Light · tier 6 · race Fantasy, Spirit · role Attack

Variant name: Variant Phantomfly

> A hazy legend that lurks in the depths of the Mist-Veiled Forest. Drawn out by powerful obsessions, it offers little in return but capricious tricks. Truth or illusion? Dream or reality? This is the fairy butterfly that no one can touch.

[← index](../README.md) · [Kibo Arena version](../arena/Phantomfly.md)

## Evolution

| <img src="../img/kibo/500043.png" width="96" alt=""><br>[Halu](../kibo/Halu.md) | → Lv30 | <img src="../img/kibo/500044.png" width="96" alt=""><br>[Halcy](../kibo/Halcy.md) | → Lv45 | <img src="../img/kibo/500045.png" width="96" alt=""><br>[Lepidelic](../kibo/Lepidelic.md) | → Lv60, Chrysalis Mirror ×1 | <img src="../img/kibo/500185.png" width="96" alt=""><br>**Phantomfly** |
|---|---|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Smithing](../farm/README.md#smithing) | 35–50 |

Home talents: [Reliable Light Eater](../home-talents/Reliable_Light_Eater_800803.md) I–III, [Forging Pioneer](../home-talents/Forging_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 12 min | 5 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 6 points (only after *Looming Shadows*: 1)

  <img src="../img/spawn/500185_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Dazzling Wind — Special Skill

<img src="../img/skill/tex_icon_petskill_500185_02_2.png" width="48" alt="">

id `50018502` · JP 幻惑の風 · internal 幻惑之风 · element Wind

Increases its Wind partner's EX Power and grants the party 1 Wind Mark. Then attacks enemies, dealing Wind DMG.

> Releases pollen, increasing the Wind partner's EX Power by {0} for 16s. The bonus rises by {1} per 100 of this Kibo's base EX Power, up to {2}. Grants the party 1 Wind Mark. Then summons 2 bewitching winds that repeatedly attack enemies, dealing up to {3} of ATK as Wind DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 2.7% | 0.7% | 13.5% | 1861.6% |
| 2 | 2.7% | 0.9% | 16.2% | 2233.6% |
| 3 | 2.7% | 1.2% | 20.3% | 2792% |
| 4 | 2.7% | 1.4% | 24.3% | 3350.4% |
| 5 | 2.7% | 1.6% | 27% | 3723.2% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantomfly - Exclusive 1 - Dream Dust: adds Overlimit crit based on Overlimit Intensity — 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(13.5, 2.7 + 0.0072 × base MASTERY[4] of source)% |
  | 2 | 16 s | min(16.2, 2.7 + 0.009 × base MASTERY[4] of source)% |
  | 3 | 16 s | min(20.3, 2.7 + 0.011733 × base MASTERY[4] of source)% |
  | 4 | 16 s | min(24.3, 2.7 + 0.0144 × base MASTERY[4] of source)% |
  | 5 | 16 s | min(27, 2.7 + 0.0162 × base MASTERY[4] of source)% |

  <details><summary>raw data</summary>

  element `500185021` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2071 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#7200\|2#1350\|7#10000\|8#270`

  Lv2: valueParam `1#9000\|2#1620\|7#10000\|8#270`

  Lv3: valueParam `1#11733\|2#2030\|7#10000\|8#270`

  Lv4: valueParam `1#14400\|2#2430\|7#10000\|8#270`

  Lv5: valueParam `1#16200\|2#2700\|7#10000\|8#270`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `750` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Energy recovery amplification*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `751` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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
  *Developer note (machine-translated): Phantomfly - Exclusive 2 - Butterfly Dance Wind damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 232.7% of current ATK[0] of self |
  | 2 | none | 279.2% of current ATK[0] of self |
  | 3 | none | 349% of current ATK[0] of self |
  | 4 | none | 418.8% of current ATK[0] of self |
  | 5 | none | 465.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500185003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#23270\|2#0\|7#10000`

  Lv2: valueParam `1#27920\|2#0\|7#10000`

  Lv3: valueParam `1#34900\|2#0\|7#10000`

  Lv4: valueParam `1#41880\|2#0\|7#10000`

  Lv5: valueParam `1#46540\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 2 - Butterfly Scale Powder - crit boost — Gain 5% crit rate of Rainbow Butterfly + 1 crit rate*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1 |
  | 2 | 16 s | 1 |
  | 3 | 16 s | 1 |
  | 4 | 16 s | 1 |
  | 5 | 16 s | 1 |

  <details><summary>raw data</summary>

  element `500185009` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2002 `(self.CRI[4]*B)/10000+H`

  Lv1: valueParam `1#990\|2#0\|7#10000`

  Lv2: valueParam `1#1150\|2#0\|7#10000`

  Lv3: valueParam `1#1320\|2#0\|7#10000`

  Lv4: valueParam `1#1480\|2#0\|7#10000`

  Lv5: valueParam `1#1650\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`500185004` Fx

</details>

## Skills

### Whirlwind Array — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504033_2.png" width="48" alt="">

id `504033` · JP 旋風陣列 · internal 旋风阵列 · element Wind

Summons 4 orbiting tornadoes that merge into a large tornado at the end, dealing Wind DMG to enemies.

> Summons 4 tornadoes that circle the enemy. Each tornado deals up to {0} of ATK as Wind DMG every 1s, lasting 1s. They then merge into a large tornado that deals up to {1} of ATK as Wind DMG every 1s, lasting 3.2s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 12.2% | 73.6% | 0% |
| 2 | 14.7% | 88% | 0% |
| 3 | 18.4% | 110.4% | 0% |
| 4 | 22% | 132% | 0% |
| 5 | 24.5% | 147.2% | 0% |

**Cooldown in battle:** 26 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Eye of the Wind God - large tornado damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 9.2% of current ATK[0] of self |
  | 2 | none | 11% of current ATK[0] of self |
  | 3 | none | 13.8% of current ATK[0] of self |
  | 4 | none | 16.5% of current ATK[0] of self |
  | 5 | none | 18.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50403302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#920\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1380\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1650\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1840\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Eye of the Wind God - small tornado damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12.2% of current ATK[0] of self |
  | 2 | none | 14.7% of current ATK[0] of self |
  | 3 | none | 18.4% of current ATK[0] of self |
  | 4 | none | 22% of current ATK[0] of self |
  | 5 | none | 24.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50403301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1220\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1470\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1840\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2200\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2450\|2#0\|3#0\|7#10000`

  </details>

### Light Orb Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508022_8.png" width="48" alt="">

id `508022` · JP 光体連射 · internal 光体连射 · element Light

Fires 3 bursts of light at enemies, dealing Light DMG.

> Gathers light and fires 3 masses of light at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.5% | 0% | 0% |
| 2 | 63% | 0% | 0% |
| 3 | 78.6% | 0% | 0% |
| 4 | 94.5% | 0% | 0% |
| 5 | 105% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] - Pet damage - Light Missile*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK[0] of self |
  | 2 | none | 21% of current ATK[0] of self |
  | 3 | none | 26.2% of current ATK[0] of self |
  | 4 | none | 31.5% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50802201` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Spirit Butterfly Dance — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50018504` · JP 霊蝶の舞 · internal 灵蝶舞 · element Wind

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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

  element `500185002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Running Instinct — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50018510_2.png" width="48" alt="">

id `50018510` · JP 疾走本能 · internal 疾行本能 · element Wind

Passive: While mounted, increases this Kibo's Movement Speed by 5% every 10s. Max 3 stacks. Dismounting removes the effect.

> Passive: While mounted, increases this Kibo's Movement Speed by 5% every 10s. Max 3 stacks. Dismounting removes the effect.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Butterfly Shadow Tracking - Trigger*
  - then applies element `500185016`: **SPEED_RATIO flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): [Mount] - Attribute change - speed up*
  - then applies element `500185023`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated):  — Effect playback only, no logic*

  duration: 1

  <details><summary>raw data</summary>

  element `500185015` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, elementType TriggerElement

  </details>

- **SPEED_RATIO flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Mount] - Attribute change - speed up*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `500185016` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Mount] Speed-up buff effect — Effect playback only, no logic*

  duration: 1

  <details><summary>raw data</summary>

  element `500216016` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 5, elementType BuffElement

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Effect playback trigger*
  - then applies element `500216018`: **SPEED_RATIO flat +** · re-apply: coexist (共存) — *Developer note (machine-translated): [Mount] - Leoburn - Effect playback*

  duration: 1

  <details><summary>raw data</summary>

  element `500216017` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **SPEED_RATIO flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] - Leoburn - Effect playback*

  duration: 1 · amount: 0.81 s

  <details><summary>raw data</summary>

  element `500216018` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 999, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## World / fixed-slot skills

### 风-解密技能 — world skill: Attack

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-风 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700303`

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

  duration: 1 · damage: none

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

id `50018503`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Energizing Dust — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101601` · JP 活性燐粉 · internal 活性磷粉

After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

> After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Active Phosphor Powder — After casting a skill, Kibo and partner character ATK increases by 2%, stacking up to 6 times, lasting 30s.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510160102`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*
  - then applies element `510160102`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*

  duration: 1

  <details><summary>raw data</summary>

  element `510160101` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*

  duration: 1 · amount: 30 s

  <details><summary>raw data</summary>

  element `510160102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#170\|2#0`

  </details>

[other Kibo with this trait](../traits/Energizing_Dust.md)

### Clever and Cute — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): On entry, ATK increased by 30% for 5s.*
  - then applies element `510151401`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*
  - then applies element `510151402`: **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  duration: 1

  <details><summary>raw data</summary>

  element `510151403` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `510151401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `510151402` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Clever_and_Cute.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unstoppable Momentum](../factors/Unstoppable_Momentum.md) (`536026`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
