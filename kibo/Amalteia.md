# Amalteia

<img src="../img/kibo/500364.png" width="256" alt="Amalteia">

JP アマルテイア · id `500364` · element Water Attribute, Light · tier 8 · race Unique, Beast · role Support

> A mysterious Kibo said to have brought the Spring of Blessings to Fleece. Once the city-state had grown strong enough to weather its own storms, Amalteia quietly disappeared. The residents still believe that somewhere, kindhearted Amalteia watches over Fleece.

[← index](../README.md) · [Kibo Arena version](../arena/Amalteia.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Watering](../farm/README.md#watering) | 40–60 |
| [Farming](../farm/README.md#farming) | 40–60 |

Home talents: [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III, [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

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

  <img src="../img/spawn/500364_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Radiant Nectar — Special Skill

<img src="../img/skill/tex_icon_petskill_500364_01_6.png" width="48" alt="">

id `50036401` · JP 輝光の甘露 · internal 辉光甘泉 · element Water Attribute

Increases Water and Light DMG dealt by all allies and restores their HP.

> Lets out a clear cry, increasing all allies' Water and Light DMG by {0} for 16s. Adds {1} to the bonus for every 1000 base Max HP this Kibo has, up to {2}. Also restores HP to all allies equal to {3} of this Kibo's Max HP.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 2.7% | 0.3% | 13.5% | 3.5% |
| 2 | 2.7% | 0.4% | 16.2% | 4.2% |
| 3 | 2.7% | 0.5% | 20.3% | 5.3% |
| 4 | 2.7% | 0.6% | 24.3% | 6.3% |
| 5 | 2.7% | 0.7% | 27% | 7% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Buff Wrapper — Light DMG Bonus + Water DMG Bonus + Healing*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500364010` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Water damage bonus increase — Max HP%+C*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(1350, 270 + 3.09% of base Max HP[4] of source) |
  | 2 | -1 (as stored) | min(1620, 270 + 3.86% of base Max HP[4] of source) |
  | 3 | -1 (as stored) | min(2030, 270 + 5.03% of base Max HP[4] of source) |
  | 4 | -1 (as stored) | min(2430, 270 + 6.17% of base Max HP[4] of source) |
  | 5 | -1 (as stored) | min(2700, 270 + 6.94% of base Max HP[4] of source) |

  <details><summary>raw data</summary>

  element `500364011` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#309\|2#1350\|7#10000\|8#270`

  Lv2: valueParam `1#386\|2#1620\|7#10000\|8#270`

  Lv3: valueParam `1#503\|2#2030\|7#10000\|8#270`

  Lv4: valueParam `1#617\|2#2430\|7#10000\|8#270`

  Lv5: valueParam `1#694\|2#2700\|7#10000\|8#270`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Light damage bonus increase — Max HP%+C*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(1350, 270 + 3.09% of base Max HP[4] of source) |
  | 2 | -1 (as stored) | min(1620, 270 + 3.86% of base Max HP[4] of source) |
  | 3 | -1 (as stored) | min(2030, 270 + 5.03% of base Max HP[4] of source) |
  | 4 | -1 (as stored) | min(2430, 270 + 6.17% of base Max HP[4] of source) |
  | 5 | -1 (as stored) | min(2700, 270 + 6.94% of base Max HP[4] of source) |

  <details><summary>raw data</summary>

  element `500364015` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#309\|2#1350\|7#10000\|8#270`

  Lv2: valueParam `1#386\|2#1620\|7#10000\|8#270`

  Lv3: valueParam `1#503\|2#2030\|7#10000\|8#270`

  Lv4: valueParam `1#617\|2#2430\|7#10000\|8#270`

  Lv5: valueParam `1#694\|2#2700\|7#10000\|8#270`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Healing — Max HP%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3.5% of current Max HP[0] of self |
  | 2 | none | 4.2% of current Max HP[0] of self |
  | 3 | none | 5.3% of current Max HP[0] of self |
  | 4 | none | 6.3% of current Max HP[0] of self |
  | 5 | none | 7% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500364016` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#350\|2#0\|8#1\|9#1`

  Lv2: valueParam `1#420\|2#0\|8#1\|9#1`

  Lv3: valueParam `1#530\|2#0\|8#1\|9#1`

  Lv4: valueParam `1#630\|2#0\|8#1\|9#1`

  Lv5: valueParam `1#700\|2#0\|8#1\|9#1`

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

### Water Jet Blast — Skill

<img src="../img/skill/tex_icon_PetSkillPool_502052_6.png" width="48" alt="">

id `502051` · JP 水流激射 · internal 激射水流 · element Water Attribute

Fires a powerful jet of water ahead, dealing Water DMG.

> Fires a powerful jet of water ahead, dealing {0} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Flow L1 - Laser damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50205101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

### Water Pillar Chain — Skill

<img src="../img/skill/tex_icon_PetSkillPool_502074_6.png" width="48" alt="">

id `502074` · JP 水柱連環 · internal 连环水柱 · element Water Attribute

Repeatedly raises Water Pillars near enemies for a short time, dealing Water DMG.

> For a short time, repeatedly raises Water Pillars at random points near enemies, dealing {0} of ATK as Water DMG per 1 pillar.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 40.8% | 0% | 0% |
| 2 | 48.9% | 0% | 0% |
| 3 | 61.2% | 0% | 0% |
| 4 | 73.4% | 0% | 0% |
| 5 | 81.6% | 0% | 0% |

**Cooldown in battle:** 26 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Pillar L4 - Water Pillar Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40.8% of current ATK[0] of self |
  | 2 | none | 48.9% of current ATK[0] of self |
  | 3 | none | 61.2% of current ATK[0] of self |
  | 4 | none | 73.4% of current ATK[0] of self |
  | 5 | none | 81.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50207401` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#4080\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4890\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#6120\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7340\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#8160\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Radiant Torrent — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50036404` · JP 輝光の奔流 · internal 辉光急流 · element Water Attribute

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
  *Developer note (machine-translated): Combo damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500364041` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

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

id `50036403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Ancient Bloodline — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101602` · JP 太古の血脈 · internal 远古血脉

All allies become immune to "Laceration" and "Poison".

> All allies become immune to "Laceration" and "Poison".

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ancient Bloodline — All allies immune to bleed and poison effects.*

  duration: 1

  <details><summary>raw data</summary>

  element `510160201` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#-1\|2#0`

  </details>

[other Kibo with this trait](../traits/Ancient_Bloodline.md)

### Heavy Wave — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101607` · JP 重波 · internal 层浪

Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

> Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rippling Waves — Each time damage is dealt, increases the whole team's Water and Ice DMG by 0.25%, up to 25%.*
  - then applies element `510160702`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Water-attribute allies' damage increased — 0.7%, max 7%*
  - then applies element `510160702`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Water-attribute allies' damage increased — 0.7%, max 7%*
  - then applies element `510160703`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Light-attribute allies' damage increased — 0.7%, max 7%*
  - then applies element `510160703`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Light-attribute allies' damage increased — 0.7%, max 7%*

  duration: 1

  <details><summary>raw data</summary>

  element `510160701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water-attribute allies' damage increased — 0.7%, max 7%*

  duration: 1 · amount: 5 s

  <details><summary>raw data</summary>

  element `510160702` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#70\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Light-attribute allies' damage increased — 0.7%, max 7%*

  duration: 1 · amount: 5 s

  <details><summary>raw data</summary>

  element `510160703` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#70\|2#0`

  </details>

[other Kibo with this trait](../traits/Heavy_Wave.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Friend of Nature](../factors/Friend_of_Nature.md) (`536010`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
