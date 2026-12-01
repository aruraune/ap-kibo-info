# Griffa

<img src="../img/kibo/500054.png" width="256" alt="Griffa">

JP グリファ · id `500054` · element Wind, Light · tier 6 · race Unique, Beast · role Attack

> Griffa has small, soft wings, hasn't yet grown its hard horns, and feels wonderfully fluffy to the touch. Most Griffa are sunny-tempered. Spend time with one patiently and you'll eventually earn its friendship.

[← index](../README.md) · [Kibo Arena version](../arena/Griffa.md)

## Evolution

| <img src="../img/kibo/500054.png" width="96" alt=""><br>**Griffa** | → Lv40 | <img src="../img/kibo/500055.png" width="96" alt=""><br>[Griffon](../kibo/Griffon.md) | → Lv60 | <img src="../img/kibo/500056.png" width="96" alt=""><br>[Wingriff](../kibo/Wingriff.md) |
|---|---|---|---|---|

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
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 18 min | 3.33 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 18 min | 3.33 |
| <img src="../img/material/308009.png" width="48" alt=""> | [Fresh Egg](../materials/Fresh_Egg.md) | 3 | 30 min | 6 |

## Special Skill

### Wing Charge — Special Skill

<img src="../img/skill/tex_icon_petskill_500054_01_2.png" width="48" alt="">

id `50005401` · JP 羽翼の突撃 · internal 羽翼冲击 · element Wind

Attacks enemies for Wind DMG.

> Fires 6 feathers forward, dealing {0} of ATK as Wind DMG to enemies per 1 feather.

| Lv | {0} |
|---|---|
| 1 | 135.7% |
| 2 | 162.9% |
| 3 | 203.6% |
| 4 | 244.3% |
| 5 | 271.5% |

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
  *Developer note (machine-translated): [Final] Wing Attack - bullet damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135.7% of current ATK[0] of self |
  | 2 | none | 162.9% of current ATK[0] of self |
  | 3 | none | 203.6% of current ATK[0] of self |
  | 4 | none | 244.3% of current ATK[0] of self |
  | 5 | none | 271.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500054000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13570\|2#0\|7#10000`

  Lv2: valueParam `1#16290\|2#0\|7#10000`

  Lv3: valueParam `1#20360\|2#0\|7#10000`

  Lv4: valueParam `1#24430\|2#0\|7#10000`

  Lv5: valueParam `1#27150\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Skills

### Wind Shot Salvo — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504065_2.png" width="48" alt="">

id `504065` · JP 風弾乱射 · internal 风弹乱射 · element Wind

Fires a barrage of Wind Shots, dealing Wind DMG to enemies.

> Fires a barrage of wind shots ahead, dealing up to {0} of ATK as Wind DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 170.4% | 0% | 0% |
| 2 | 204.6% | 0% | 0% |
| 3 | 255.6% | 0% | 0% |
| 4 | 306.9% | 0% | 0% |
| 5 | 340.8% | 0% | 0% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Shotgun - Damage — 70% - Wind attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 56.8% of current ATK[0] of self |
  | 2 | none | 68.2% of current ATK[0] of self |
  | 3 | none | 85.2% of current ATK[0] of self |
  | 4 | none | 102.3% of current ATK[0] of self |
  | 5 | none | 113.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406501` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5680\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6820\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#8520\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#10230\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#11360\|2#0\|3#0\|7#10000`

  </details>

### Spiral Wind Shot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504061_2.png" width="48" alt="">

id `504061` · JP 螺旋風弾 · internal 螺旋风弹 · element Wind

Fires 1 spiraling wind shot, dealing Wind DMG to enemies.

> Fires 1 Spiral Wind Shot at enemies, dealing up to {0} of ATK as Wind DMG every 1s for 3.5s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Bullet - damage — 35% - Wind attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50406101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Wing Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50005403` · JP 羽翼の痛撃 · internal 羽翼痛击 · element Wind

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Griffa beak beast break — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500054001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50005402`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Lord of the Skies — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101617` · JP 天空の領主 · internal 天空领主

When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

> When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sky Lord — When using a skill, increase own defense penetration by 30%, lasting 16s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)

  duration: 1

  <details><summary>raw data</summary>

  element `510161701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- `510161704`: no config asset
[other Kibo with this trait](../traits/Lord_of_the_Skies.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Free Spirit](../factors/Free_Spirit.md) (`536017`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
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
