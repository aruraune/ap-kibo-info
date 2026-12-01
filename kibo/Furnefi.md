# Furnefi

<img src="../img/kibo/500125.png" width="256" alt="Furnefi">

JP フルネフィ · id `500125` · element Wind · tier 2 · race Fantasy, Spirit · role Support

> Furnefi is lovely enough to be called a wind spirit. It rarely shows itself, and when it does, you hear its voice before you see it. After Furnefi passes by on the breeze, it leaves a fresh scent said to restore the body and refresh the mind.

[← index](../README.md) · [Kibo Arena version](../arena/Furnefi.md)

## Evolution

| <img src="../img/kibo/500123.png" width="96" alt=""><br>[Fumo](../kibo/Fumo.md) | → Lv30 | <img src="../img/kibo/500124.png" width="96" alt=""><br>[Fulief](../kibo/Fulief.md) | → Lv60 | <img src="../img/kibo/500125.png" width="96" alt=""><br>**Furnefi** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 35–55 |
| [Tending](../farm/README.md#tending) | 35–55 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Innate Miller](../home-talents/Innate_Miller.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Hunting Pioneer](../home-talents/Hunting_Pioneer.md) I–III, [Hatching Boost](../home-talents/Hatching_Boost.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Milling Pioneer](../home-talents/Milling_Pioneer.md) I–III, [Hunting Intuition](../home-talents/Hunting_Intuition.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 12 min | 5 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 12 min | 5 |
| <img src="../img/material/360005.png" width="48" alt=""> | [Honey](../materials/Honey.md) | 3 | 30 min | 6 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 1 point

  <img src="../img/spawn/500125_101.jpg" width="480" alt="Fleece City">

- **Skyward Ward Lv. 2** — 1 point
- **Bittercold Wall Lv. 2** — 1 point
- **TBD 1 Lv. 2** — 1 point

## Special Skill

### Furnefi's Flight Dance — Special Skill

<img src="../img/skill/tex_icon_petskill_500125_01_2.png" width="48" alt="">

id `50012502` · JP フルネフィの飛舞 · internal 飞绒漫舞 · element Wind

Increases Wind DMG dealt by allies in the area. Stacks.

> Creates a field of swirling down for 8s. Every 2s, increases Wind DMG dealt by allies inside by {0}. The increase rises by {1} per 100 of this Kibo's base EX Power, up to {2} (max 3 stacks, lasts 4s).

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 0.5% | 0.1% | 2.5% |
| 2 | 0.5% | 0.2% | 3% |
| 3 | 0.5% | 0.2% | 3.8% |
| 4 | 0.5% | 0.3% | 4.5% |
| 5 | 0.5% | 0.3% | 5% |

**Cooldown in battle:** 24 s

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

- **WIND_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increase Wind attribute damage bonus — Exclusive 1*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 4 s | 50 + 13.33% of base MASTERY[4] of source |
  | 2 | 4 s | 50 + 16.67% of base MASTERY[4] of source |
  | 3 | 4 s | 50 + 21.8% of base MASTERY[4] of source |
  | 4 | 4 s | 50 + 26.67% of base MASTERY[4] of source |
  | 5 | 4 s | 50 + 30% of base MASTERY[4] of source |

  <details><summary>raw data</summary>

  element `500125001` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2051 `(source.MASTERY[4]*A)/10000+H`

  Lv1: valueParam `1#1333\|2#250\|7#10000\|8#50`

  Lv2: valueParam `1#1667\|2#300\|7#10000\|8#50`

  Lv3: valueParam `1#2180\|2#377\|7#10000\|8#50`

  Lv4: valueParam `1#2667\|2#450\|7#10000\|8#50`

  Lv5: valueParam `1#3000\|2#500\|7#10000\|8#50`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fulief wind damage bonus stacking display buff*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `500125004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Skills

### Wind Scattershot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504066_2.png" width="48" alt="">

id `504066` · JP 風弾の散弾 · internal 风弹散射 · element Wind

Fires 3 Wind Shots, dealing Wind DMG to enemies.

> Fires 3 Wind Shots forward, dealing {0} of ATK as Wind DMG per 1 shot to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.5% | 0% | 0% |
| 2 | 6.6% | 0% | 0% |
| 3 | 8.2% | 0% | 0% |
| 4 | 9.8% | 0% | 0% |
| 5 | 10.9% | 0% | 0% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Shotgun - Damage — 70% - Wind attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.5% of current ATK[0] of self |
  | 2 | none | 6.6% of current ATK[0] of self |
  | 3 | none | 8.2% of current ATK[0] of self |
  | 4 | none | 9.8% of current ATK[0] of self |
  | 5 | none | 10.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406601` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#550\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#820\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#980\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1090\|2#0\|3#0\|7#10000`

  </details>

### Triple Spiral Wind Shot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504063_2.png" width="48" alt="">

id `504063` · JP トリプル螺旋風弾 · internal 三旋风弹 · element Wind

Fires 3 Spiral Wind Shots, dealing Wind DMG to enemies. After every 4 uses of this skill, the 5th use fires 1 Spiral Wind Blade that deals Wind DMG.

> Fires 3 Spiral Wind Shots at enemies, dealing up to {0} of ATK as Wind DMG over 3.5s. After every 4 uses of this skill, the 5th use fires 1 large Whirlwind Shot that deals up to {1} of ATK as Wind DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 68.4% | 153.5% | 0% |
| 2 | 81.9% | 184% | 0% |
| 3 | 102.6% | 230% | 0% |
| 4 | 122.4% | 276% | 0% |
| 5 | 135.9% | 307% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Spiral Orb - Trigger*
  - condition 5 with param 504063
  - then applies element `50406304`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Clear trigger*
  - then applies element `50406303`: **Switch Skill Index** · re-apply: block (阻挡) — *Developer note (machine-translated): [Final] Spiral Orb - Switch Sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `50406301` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Clear trigger*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50406304` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Spiral Orb - Switch Sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `50406303` (ConfigTSwitchSkillIndexElementParams) · combineType Block, combineNumber 1, elementType SwitchSkillIndexElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spiral Orb - damage — 35% - Wind attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.6% of current ATK[0] of self |
  | 2 | none | 9.1% of current ATK[0] of self |
  | 3 | none | 11.4% of current ATK[0] of self |
  | 4 | none | 13.6% of current ATK[0] of self |
  | 5 | none | 15.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406305` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#760\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#910\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1140\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1510\|2#0\|3#0\|7#10000`

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Clear skill switch*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50406307` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spiral Orb - explosion damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30.7% of current ATK[0] of self |
  | 2 | none | 36.8% of current ATK[0] of self |
  | 3 | none | 46% of current ATK[0] of self |
  | 4 | none | 55.2% of current ATK[0] of self |
  | 5 | none | 61.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406306` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3680\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#4600\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#5520\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6140\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600012` Fx, `600025` FreezeFrame

</details>

## Co-op Attack

### Furnefi's Assault — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50012504` · JP フルネフィの突撃 · internal 岚音突击 · element Wind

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
  *Developer note (machine-translated): Combo damage — Slash*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500125003` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 岚音花-宠物大招瞬移 — helper (blink)

id `50012501` · element Wind

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Lief — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101318` · JP リィフ · internal 花灵

Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

> Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Crit technique decreased by 20%; own and partner's tuning intensity increased by 30%.*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510131801` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1000\|2#0`

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Own and partner's tuning intensity increased by 30%.*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510131802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1300\|2#0`

  </details>

[other Kibo with this trait](../traits/Lief.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
