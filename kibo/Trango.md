# Trango

<img src="../img/kibo/500206.png" width="256" alt="Trango">

JP トランゴ · id `500206` · element Light · tier 3 · race Unique, Scale · role Support

Variant name: Variant Trango

> A very gentle Kibo found all over the world. Trango are good at carrying loads and like to pile food or anything interesting on their backs. The trouble is, it always falls off along the way.

[← index](../README.md) · [Kibo Arena version](../arena/Trango.md)

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Farming | 35–50 |

Home talents: Farming Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 5 points

  <img src="../img/spawn/500206_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 4 points

  <img src="../img/spawn/500206_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Earthquake Reverberation — Special Skill

<img src="../img/skill/tex_icon_petskill_500206_01_8.png" width="48" alt="">

id `50020601` · JP 地揺れの残響 · internal 震地回响 · element Light

Deals Light DMG to nearby enemies and increases all allies' ATK. Also grants all allies 1 Light Mark.

> Stomps the ground, dealing up to {0} of ATK as Light DMG to nearby enemies. Increases all allies' ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}, for 8s. Grants all allies 1 Light Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 157.2% | 0.9% | 0.1% | 4.5% |
| 2 | 188.7% | 0.9% | 0.1% | 5.4% |
| 3 | 235.8% | 0.9% | 0.2% | 6.8% |
| 4 | 282.9% | 0.9% | 0.2% | 8.1% |
| 5 | 314.4% | 0.9% | 0.2% | 9% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Taurick Echo buff*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `500206001` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trango - Echoing Trample - ATK increase based on own max HP — 8s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | min(4.5, 0.9 + 0.000103 × base Max HP[4] of source)% |
  | 2 | 8 s | min(5.4, 0.9 + 0.000129 × base Max HP[4] of source)% |
  | 3 | 8 s | min(6.8, 0.9 + 0.000169 × base Max HP[4] of source)% |
  | 4 | 8 s | min(8.1, 0.9 + 0.000206 × base Max HP[4] of source)% |
  | 5 | 8 s | min(9, 0.9 + 0.000231 × base Max HP[4] of source)% |

  <details><summary>raw data</summary>

  element `500206013` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, checkType Away, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#103\|2#450\|7#10000\|8#90`

  Lv2: valueParam `1#129\|2#540\|7#10000\|8#90`

  Lv3: valueParam `1#169\|2#680\|7#10000\|8#90`

  Lv4: valueParam `1#206\|2#810\|7#10000\|8#90`

  Lv5: valueParam `1#231\|2#900\|7#10000\|8#90`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trango - Echoing Trample damage — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK[0] of self |
  | 2 | none | 62.9% of current ATK[0] of self |
  | 3 | none | 78.6% of current ATK[0] of self |
  | 4 | none | 94.3% of current ATK[0] of self |
  | 5 | none | 104.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500206003` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|7#10000`

  Lv3: valueParam `1#7860\|2#0\|7#10000`

  Lv4: valueParam `1#9430\|2#0\|7#10000`

  Lv5: valueParam `1#10480\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Taurick Echo - screen shake — Ultimate screen shake X 14 ~0.8*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500206005` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Light Attribute Resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `950` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

- **Shield** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trango - Echoing Trample - shield effect*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 2.7% of current Max HP[0] of self |
  | 2 | 10 s | 3.1% of current Max HP[0] of self |
  | 3 | 10 s | 3.5% of current Max HP[0] of self |
  | 4 | 10 s | 4% of current Max HP[0] of self |
  | 5 | 10 s | 4.4% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500206002` (ConfigTShieldElementParams) · combineType Cover, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#270\|2#10000\|7#10000`

  Lv2: valueParam `1#310\|2#10000\|7#10000`

  Lv3: valueParam `1#350\|2#10000\|7#10000`

  Lv4: valueParam `1#400\|2#10000\|7#10000`

  Lv5: valueParam `1#440\|2#10000\|7#10000`

  </details>

- **ATK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trango - Echoing Trample - damage boost effect — Effect is 1% of Trango's ATK +100*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 100 |
  | 2 | 16 s | 100 |
  | 3 | 16 s | 100 |
  | 4 | 16 s | 100 |
  | 5 | 16 s | 100 |

  <details><summary>raw data</summary>

  element `500206004` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 231 `(self.ATK[0]*B)/10000+H`

  Lv1: valueParam `1#130\|2#0\|7#10000`

  Lv2: valueParam `1#150\|2#0\|7#10000`

  Lv3: valueParam `1#170\|2#0\|7#10000`

  Lv4: valueParam `1#190\|2#0\|7#10000`

  Lv5: valueParam `1#210\|2#0\|7#10000`

  </details>

## Skills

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

### Piercing Laser — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508051_8.png" width="48" alt="">

id `508051` · JP 貫通レーザー · internal 穿透光束 · element Light

Fires a Piercing Laser at enemies, dealing Light DMG.

> Gathers light and fires a piercing laser at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Light attribute] - freeze frame - 2f — [Final]*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `308051002` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] - pet damage - laser*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50805101` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final Version] - Piercing Laser - laser hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 17% of current ATK[0] of self |
  | 3 | none | 17% of current ATK[0] of self |
  | 4 | none | 17% of current ATK[0] of self |
  | 5 | none | 17% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `308051001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Co-op Attack

### Trango's Crushing Pressure — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_8.png" width="48" alt="">

id `50020604` · JP トランゴの重圧 · internal 驮驮重压 · element Light

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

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

  element `500206000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Hit flash white — Character universal Lv1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `1000` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Mounted Skill

### Energy Saver — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50020605_8.png" width="48" alt="">

id `50020606` · JP 省エネ体質 · internal 驮驮龙-坐骑技能 · element Light

Passive: Moving consumes no Fullness. Dashing consumes less Fullness.

> Passive: Moving consumes no Fullness. Dashing consumes less Fullness.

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

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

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

id `50020603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Polarizing Hide — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101311` · JP 偏光表皮 · internal 折光表皮

Increases all allies' Light EX DMG by 22%.

> Increases all allies' Light EX DMG by 22%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Refractive Fur — All-team Light transcend damage increased by 20%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 22% |

  <details><summary>raw data</summary>

  element `510131101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2200\|2#0`

  </details>

[other Kibo with this trait](../traits/Polarizing_Hide.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Caring I](../factors/Caring_I.md) (`532086`)
- Innate factor pool: [Caring II](../factors/Caring_II.md) (`532087`)
- Innate factor pool: [Caring III](../factors/Caring_III.md) (`532088`)
- Innate factor pool: [Altruistic I](../factors/Altruistic_I.md) (`532101`)
- Innate factor pool: [Altruistic II](../factors/Altruistic_II.md) (`532102`)
- Innate factor pool: [Altruistic III](../factors/Altruistic_III.md) (`532103`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
