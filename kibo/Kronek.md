# Kronek

<img src="../img/kibo/500260.png" width="256" alt="Kronek">

JP クローネック · id `500260` · element Wood Attribute · tier 5 · race Unique, Beast · role Support

> Kronek are graceful and regal. Their glossy horns are a sign of full maturity. They take great pride in them and walk tall, the envy of other Kibo. Kronek form a spiritual connection with plants and can sense when one is about to wither. They use their own power to heal it, just like a kindly forest spirit.

[← index](../README.md) · [Kibo Arena version](../arena/Kronek.md)

## Evolution

| <img src="../img/kibo/500258.png" width="96" alt=""><br>[Leafox](../kibo/Leafox.md) | → Lv40 | <img src="../img/kibo/500259.png" width="96" alt=""><br>[Flattail](../kibo/Flattail.md) | → Lv60 | <img src="../img/kibo/500260.png" width="96" alt=""><br>**Kronek** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Farming | 40–60 |

Home talents: Farming Pioneer I–III

## Special Skill

### Breath of the Deep Green — Special Skill

<img src="../img/skill/tex_icon_petskill_500260_01_4.png" width="48" alt="">

id `50026001` · JP 万緑の息吹 · internal 萝冠之息 · element Wood Attribute

Deals Wood DMG to nearby enemies and increases all allies' CRIT Rate. Also grants all allies 1 Wood Mark.

> Sweeps its surroundings with a beam of Wood energy, dealing {0} of ATK as Wood DMG to enemies 3 times. Increases all allies' CRIT Rate by {1}, plus {2} for every 10% base CRIT Rate this Kibo has, up to {3}, for 16s. Grants all allies 1 Wood Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 24.3% | 0.9% | 0.5% | 4.5% |
| 2 | 29.1% | 0.9% | 0.6% | 5.4% |
| 3 | 36.4% | 0.9% | 0.8% | 6.8% |
| 4 | 43.7% | 0.9% | 1% | 8.1% |
| 5 | 48.6% | 0.9% | 1.2% | 9% |

**Cooldown in battle:** 24 s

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Verdant Crown Words - Exclusive 1 - Petal Fall Star screen shake — One*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500260007` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Verdant Crown Words - Exclusive 1 - Petal Fall Star screen shake — Two*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500260008` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Verdant Crown Words - Exclusive 1 - Petal Fall Star screen shake — Three*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500260009` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood-attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `550` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **MASTERY_INC flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood ball sustained overlimit crit increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `554` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Crit rate increase Buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500260014` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Kronek - crit rate increase — 8%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(450, 90 + 5.14% of base Crit Rate[4] of source) |
  | 2 | 16 s | min(540, 90 + 6.43% of base Crit Rate[4] of source) |
  | 3 | 16 s | min(680, 90 + 8.43% of base Crit Rate[4] of source) |
  | 4 | 16 s | min(810, 90 + 10.29% of base Crit Rate[4] of source) |
  | 5 | 16 s | min(900, 90 + 11.57% of base Crit Rate[4] of source) |

  <details><summary>raw data</summary>

  element `500260029` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2064 `F_MIN(B,(source.CRI[4]*A)/10000+H)`

  Lv1: valueParam `1#514\|2#450\|7#10000\|8#90`

  Lv2: valueParam `1#643\|2#540\|7#10000\|8#90`

  Lv3: valueParam `1#843\|2#680\|7#10000\|8#90`

  Lv4: valueParam `1#1029\|2#810\|7#10000\|8#90`

  Lv5: valueParam `1#1157\|2#900\|7#10000\|8#90`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flattail - Exclusive 1 - Flower Word Falling Star — 35% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24.3% of current ATK[0] of self |
  | 2 | none | 29.1% of current ATK[0] of self |
  | 3 | none | 36.4% of current ATK[0] of self |
  | 4 | none | 43.7% of current ATK[0] of self |
  | 5 | none | 48.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500260004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2430\|2#0\|7#10000`

  Lv2: valueParam `1#2910\|2#0\|7#10000`

  Lv3: valueParam `1#3640\|2#0\|7#10000`

  Lv4: valueParam `1#4370\|2#0\|7#10000`

  Lv5: valueParam `1#4860\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Qianluo Crown Words - Exclusive 1 - Flower Words Falling Star - Freeze Frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500260006` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

## Skills

### Blazing Sun Laser — Skill

<img src="../img/skill/tex_icon_PetSkillPool_505133_4.png" width="48" alt="">

id `505133` · JP 烈日レーザー · internal 烈阳射线 · element Wood Attribute

Builds up power and fires a strong beam forward, dealing continuous Wood DMG to enemies.

> Charges up, then fires a continuous powerful beam ahead, dealing {0} of ATK as Wood DMG per 1 hit.

| Lv | {0} |
|---|---|
| 1 | 17% |
| 2 | 20.5% |
| 3 | 25.6% |
| 4 | 30.7% |
| 5 | 34.1% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Solar Blaze - base damage — 35% - Wood attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 20.5% of current ATK[0] of self |
  | 3 | none | 25.6% of current ATK[0] of self |
  | 4 | none | 30.7% of current ATK[0] of self |
  | 5 | none | 34.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50513301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame breath screen shake, weak long*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `50100402` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

### Seed Burst — Skill

<img src="../img/skill/tex_icon_petskill_505004_4.png" width="48" alt="">

id `505031` · JP 種バースト · internal 种子连射 · element Wood Attribute

Fires a barrage of seeds into the area ahead, dealing Wood DMG to enemies.

> Rapidly fires seeds into the area ahead, dealing up to {0} of ATK as Wood DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 52.8% |
| 2 | 62.4% |
| 3 | 79.2% |
| 4 | 94.8% |
| 5 | 104.4% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Seed Barrage - damage — 7% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.4% of current ATK[0] of self |
  | 2 | none | 5.2% of current ATK[0] of self |
  | 3 | none | 6.6% of current ATK[0] of self |
  | 4 | none | 7.9% of current ATK[0] of self |
  | 5 | none | 8.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50503101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#870\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Kronek's Tail Sweep — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50026004` · JP クローネックの尻尾なぎ払い · internal 萝冠扫尾 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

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

  element `500260003` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Verdant Crown Words - Exclusive 1 - Petal Fall Star screen shake — One*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500260007` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Mounted Skill

### Verdant Tail Spin — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50026005_4.png" width="48" alt="">

id `50026005` · JP 翠尾の回旋 · internal 萝冠灵狐-坐骑技能 · element Wood Attribute

Swings its tail in place, dealing {0} of ATK as Wood DMG to enemies. Deals 3600 DMG to trees.

> Swings its tail in place, dealing {0} of ATK as Wood DMG to enemies. Deals 3600 DMG to trees.

| Lv | {0} |
|---|---|
| 1 | 325.8% |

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
  *Developer note (machine-translated): [Final] Crown Spirit Fox - mount skill gather damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500260030` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kronek - mount skill damage dealt to enemies — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 108.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500260031` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10860\|2#0\|8#10000`

  </details>

## World / fixed-slot skills

### 木-解密技能 — world skill: Attack

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wood attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-木 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-木 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700207`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-木 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700307`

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

id `50026003`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Luxurious Fur — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101111` · JP 豪奢な毛皮 · internal 华贵皮毛

Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

> Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Luxurious Fur — Unaffected by abnormal status; after casting a special skill, whole team's crit damage and overlimit crit increased by 15%, lasting 15s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510111102`
  - then applies element `510111103`
  - then applies element `510111102`
  - then applies element `510111103`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510111101` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit Damage increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 650 |

  <details><summary>raw data</summary>

  element `510111102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 650 |

  <details><summary>raw data</summary>

  element `510111103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unaffected by abnormal status — Control immunity*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `510111104` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

[other Kibo with this trait](../traits/Luxurious_Fur.md)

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
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
