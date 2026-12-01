# Flammy

<img src="../img/kibo/500747.png" width="256" alt="Flammy">

JP フラミー · id `500747` · element Fire Attribute · tier 3 · race Unique, Feather · role Attack

> Flammy grew up with Mitty and is keenly attuned to her feelings. Whenever Mitty is in distress, Flammy beats its wings furiously and scatters sparks, trying to dispel the clouds over her heart. Few are more determined to protect Mitty than Flammy. If someone approaches when she's down or weak, Flammy bristles, spreads its wings, and sends out a shower of sparks to warn them off.

[← index](../README.md) · [Kibo Arena version](../arena/Flammy.md)

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Kindling | 30–30 |

Home talents: Innate Refiner I–III, Reliable Light Eater I–III, Refining Pioneer I–III

## How to obtain

- Bond reward from **Mitty** — Claim at Bond Level 6 (a preset individual)

## Special Skill

### Cheeping Fireball — Special Skill

<img src="../img/skill/tex_icon_petskill_500158_02_1.png" width="48" alt="">

id `50074702` · JP ぴよぴよ火球 · internal 化身火球 · element Fire Attribute

Fires a Fireball at enemies, then becomes a Fireball and charges at enemies, dealing Fire DMG. Gains CRIT Rate while this Kibo's HP is high.

> Fires a Fireball at enemies for up to {0} of ATK as Fire DMG. Then becomes a Fireball and charges at enemies, dealing up to {1} of ATK as Fire DMG. While above 80% HP, gains "CRIT Rate Up (S)", increasing CRIT Rate by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 453.5% | 302.2% | 2.5% |
| 2 | 544% | 362.8% | 2.5% |
| 3 | 680% | 453.4% | 2.5% |
| 4 | 816% | 544% | 2.5% |
| 5 | 907% | 604.6% | 2.5% |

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dash damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 151.1% of current ATK[0] of self |
  | 2 | none | 181.4% of current ATK[0] of self |
  | 3 | none | 226.7% of current ATK[0] of self |
  | 4 | none | 272% of current ATK[0] of self |
  | 5 | none | 302.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500747102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15110\|2#0\|7#10000`

  Lv2: valueParam `1#18140\|2#0\|7#10000`

  Lv3: valueParam `1#22670\|2#0\|7#10000`

  Lv4: valueParam `1#27200\|2#0\|7#10000`

  Lv5: valueParam `1#30230\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Flammy - Exclusive 2 - Spark Whirlwind screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500747101` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Triggers when HP is above 80% — Increase crit*

  | Lv | duration |
  |---|---|
  | 1 | 3.25 s |
  | 2 | 3.25 s |
  | 3 | 3.25 s |
  | 4 | 3.25 s |
  | 5 | 3.25 s |

  <details><summary>raw data</summary>

  element `500747105` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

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

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Clear effects*

  | Lv | duration |
  |---|---|
  | 1 | 0.5 s |
  | 2 | 0.5 s |
  | 3 | 0.5 s |
  | 4 | 0.5 s |
  | 5 | 0.5 s |

  <details><summary>raw data</summary>

  element `500747106` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fireball damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 90.7% of current ATK[0] of self |
  | 2 | none | 108.8% of current ATK[0] of self |
  | 3 | none | 136% of current ATK[0] of self |
  | 4 | none | 163.2% of current ATK[0] of self |
  | 5 | none | 181.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500747100` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#9070\|2#0\|7#10000`

  Lv2: valueParam `1#10880\|2#0\|7#10000`

  Lv3: valueParam `1#13600\|2#0\|7#10000`

  Lv4: valueParam `1#16320\|2#0\|7#10000`

  Lv5: valueParam `1#18140\|2#0\|7#10000`

  </details>

## Skills

### Homing Fireball — Skill

<img src="../img/skill/tex_icon_petskill_501001_1.png" width="48" alt="">

id `501004` · JP 追尾する火球 · internal 追踪火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Small Fireball Triple - damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100403` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - damage — 17%-Fire attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 19.4% of current ATK[0] of self |
  | 2 | none | 23.3% of current ATK[0] of self |
  | 3 | none | 29.1% of current ATK[0] of self |
  | 4 | none | 35% of current ATK[0] of self |
  | 5 | none | 38.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701315` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1940\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2330\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2910\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3880\|2#0\|3#0\|7#10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn buff*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `51000117` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 3, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn - Damage Trigger — Triggers every 0.5s*
  - then applies element `51000108`

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `51000109` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 3, exitBattleClear True, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn Damage — 10% - Fire element*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 10% of current ATK[0] of self |
  | 3 | none | 10% of current ATK[0] of self |
  | 4 | none | 10% of current ATK[0] of self |
  | 5 | none | 10% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `51000108` (ConfigTDamageElementParams) · combineType Coexist, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## Co-op Attack

### Little Spark — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50074704` · JP 幼き火花 · internal 火花射击 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies with sparks, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet combo attack freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600010` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Spark missing pet combined attack skill — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500747107` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700301`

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

id `50074701`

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

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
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
