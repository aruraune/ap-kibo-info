# Pamora

<img src="../img/kibo/500296.png" width="256" alt="Pamora">

JP パモーラ · id `500296` · element Lightning, Wind · tier 4 · race Unique, Feather · role Burst

> Among the Skyhawk that love to soar and long for freedom, the one named "Pamora" is special. Wingfolk legend says it is the keen eye of the Hawk God, watching everything from heights beyond ordinary reach. That's why the Wingfolk of Windbreak Weir named this Skyhawk "Pamora," meaning "Spirit of Thunder."

[← index](../README.md) · [Kibo Arena version](../arena/Pamora.md)

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Element | 40–40 |

Home talents: Lightning Element Master I–III, Innate Element Crafter I–III, Elemental Pioneer I–III, Wind Element Expert I–III

## How to obtain

- Bond reward from **Faridah** — Claim at Bond Level 6 (a preset individual)

## Special Skill

### Thunder Dash — Special Skill

<img src="../img/skill/tex_icon_petskill_500296_01_7.png" width="48" alt="">

id `50029601` · JP 雷霆の疾走 · internal 雷霆穿梭 · element Lightning

Increases this Kibo's Break Efficiency and charges forward, dealing Lightning DMG to enemies.

> Charges up and gains "Break Efficiency Up (S)", increasing own Break Efficiency by {0} for 16s. Then rushes forward, dealing {1} of own ATK as Lightning DMG.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 12.5% | 1933.2% |
| 2 | 12.5% | 2319.8% |
| 3 | 12.5% | 2899.8% |
| 4 | 12.5% | 3479.7% |
| 5 | 12.5% | 3866.3% |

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Charge damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1933.2% of current ATK[0] of self |
  | 2 | none | 2319.8% of current ATK[0] of self |
  | 3 | none | 2899.8% of current ATK[0] of self |
  | 4 | none | 3479.7% of current ATK[0] of self |
  | 5 | none | 3866.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500296000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#193320\|2#0\|7#10000`

  Lv2: valueParam `1#231980\|2#0\|7#10000`

  Lv3: valueParam `1#289980\|2#0\|7#10000`

  Lv4: valueParam `1#347970\|2#0\|7#10000`

  Lv5: valueParam `1#386630\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wind-Cutting Eagle Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500296001` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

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

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Break efficiency up 1 — Break efficiency up by [25.0%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1250 |
  | 2 | 16 s | 1250 |
  | 3 | 16 s | 1250 |
  | 4 | 16 s | 1250 |
  | 5 | 16 s | 1250 |

  <details><summary>raw data</summary>

  element `540070` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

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

- **WDM_PHYSICAL +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Stance break efficiency increased — 40%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 35% |
  | 2 | 16 s | 40% |
  | 3 | 16 s | 40% |
  | 4 | 16 s | 40% |
  | 5 | 16 s | 40% |

  <details><summary>raw data</summary>

  element `500296103` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WDM_PHYSICAL, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3500\|2#0\|7#10000`

  </details>

## Skills

### Raging Thunder Strike — Skill

<img src="../img/skill/tex_icon_petskill_507002_7.png" width="48" alt="">

id `507002` · JP 怒雷の閃撃 · internal 惊雷闪击 · element Lightning

Charges forward, dealing Lightning DMG to enemies in the area.

> Charges forward, dealing {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Thunder Flash Strike - Damage — 35% - Lightning Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK[0] of self |
  | 2 | none | 47.2% of current ATK[0] of self |
  | 3 | none | 59% of current ATK[0] of self |
  | 4 | none | 70.8% of current ATK[0] of self |
  | 5 | none | 78.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701380` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Thunderclaw Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50029604` · JP 雷霆の鋏撃 · internal 霆剪刺 · element Lightning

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

  element `500296003` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Lightning Orb — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50029605_7.png" width="48" alt="">

id `50029605` · JP 電光の雷球 · internal 电光雷球 · element Lightning

Fires a Lightning Orb toward the target, dealing up to {0} of ATK as Lightning DMG to enemies.

> Fires a Lightning Orb toward the target, dealing up to {0} of ATK as Lightning DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 163% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lightning Damage 15% — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 32.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500296051` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3260\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Generic Freeze\|2F — 2-frame Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `101005009` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

### Air Combat - Normal Attack — slot 752

<img src="../img/skill/tex_icon_GamePlay_AirCombat_500296_01_9.png" width="48" alt="">

id `50029612` · JP 空中戦-通常攻撃 · internal 空战-普攻 · element Dark

Normal Attack

**Cooldown in battle:** 0.8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Pamora Aerial Combat - Exclusive Damage - Normal Shot — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 100 |

  <details><summary>raw data</summary>

  element `500296101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 5 `A`

  </details>

### Air Combat - Charged Shot — slot 753

<img src="../img/skill/tex_icon_GamePlay_AirCombat_500296_02_9.png" width="48" alt="">

id `50029613` · JP 空中戦-チャージ射撃 · internal 空战-蓄能射击 · element Dark

Charged Shot

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Pamora Aerial Combat - Exclusive Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1000 |

  <details><summary>raw data</summary>

  element `500296102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 5 `A`

  </details>

### Air Combat - Melee Ambush — slot 754

<img src="../img/skill/tex_icon_petskill_500296_01_9.png" width="48" alt="">

id `50029614` · JP 空中戦-近接奇襲 · internal 空战-近战突袭 · element Dark

Melee Assault

**Cooldown in battle:** 5 s

### Accelerate — slot 755

<img src="../img/skill/tex_icon_petskill_500296_01_9.png" width="48" alt="">

id `50029615` · JP 加速 · internal 加速 · element Dark

Accelerate

**Cooldown in battle:** 0.8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Aerial Combat - Speed Up*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 5000 |

  <details><summary>raw data</summary>

  element `500296105` (ConfigTChangePropertyElementParams) · combineType Cover, frequency 99, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

### Roll Left — slot 756

<img src="../img/skill/tex_icon_petskill_500296_01_9.png" width="48" alt="">

id `50029616` · JP 左ロール · internal 左滚转 · element Dark

Roll Left

**Cooldown in battle:** 1 s

### Roll Right — slot 757

<img src="../img/skill/tex_icon_petskill_500296_01_9.png" width="48" alt="">

id `50029617` · JP 右ロール · internal 右滚转 · element Dark

Roll Right

**Cooldown in battle:** 1 s

### Roll Up — slot 758

<img src="../img/skill/tex_icon_petskill_500296_01_9.png" width="48" alt="">

id `50029618` · JP 上方ロール · internal 上滚转 · element Dark

Roll Up

**Cooldown in battle:** 1 s

### Roll Down — slot 759

<img src="../img/skill/tex_icon_petskill_500296_01_9.png" width="48" alt="">

id `50029619` · JP 下方ロール · internal 下滚转 · element Dark

Roll Down

**Cooldown in battle:** 1 s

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

### 风-解密技能 — slot 507

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-风 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700103`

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

id `50029603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Hawk Eyes — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101220` · JP 鷹の眼 · internal 鹰眼

Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

> Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Eagle Eye — Own crit rate increased by 25%, toughness break efficiency increased by 25%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 550 |

  <details><summary>raw data</summary>

  element `510122001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#550\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Eagle Eye — Own crit rate increased by 25%, toughness break efficiency increased by 25%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1300 |

  <details><summary>raw data</summary>

  element `510122002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1300\|2#0`

  </details>

[other Kibo with this trait](../traits/Hawk_Eyes.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
- Recommended: [Valiant I](../factors/Valiant_I.md) (`533052`)
- Recommended: [Valiant II](../factors/Valiant_II.md) (`533053`)
- Recommended: [Valiant III](../factors/Valiant_III.md) (`533054`)
- Recommended: [Indomitable I](../factors/Indomitable_I_533055.md) (`533055`)
- Recommended: [Indomitable II](../factors/Indomitable_II_533056.md) (`533056`)
- Recommended: [Indomitable III](../factors/Indomitable_III_533057.md) (`533057`)
- Recommended: [Stubborn I](../factors/Stubborn_I.md) (`533091`)
- Recommended: [Stubborn II](../factors/Stubborn_II.md) (`533092`)
- Recommended: [Stubborn III](../factors/Stubborn_III.md) (`533093`)
- Recommended: [Belligerent I](../factors/Belligerent_I.md) (`533094`)
- Recommended: [Belligerent II](../factors/Belligerent_II.md) (`533095`)
- Recommended: [Belligerent III](../factors/Belligerent_III.md) (`533096`)
