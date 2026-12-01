# Grenard

<img src="../img/kibo/500420.png" width="256" alt="Grenard">

JP グレナード · id `500420` · element Wood Attribute, Earth · tier 5 · race Unique, Scale · role Healing

> Grenard is slender and nimble. It can hold its own in a fight and no longer needs to hide all the time. Its tail secretes a sticky fluid that helps it collect and carry wheat. In a pinch, it can detach the tail and leave the wheat behind to escape. It can stand and fight, retreat and disguise itself as an ear of wheat, or flee swiftly when outmatched.

[← index](../README.md) · [Kibo Arena version](../arena/Grenard.md)

## Evolution

| <img src="../img/kibo/500419.png" width="96" alt=""><br>[Grainy](../kibo/Grainy.md) | → Lv40 | <img src="../img/kibo/500420.png" width="96" alt=""><br>**Grenard** | → Lv60 | <img src="../img/kibo/500421.png" width="96" alt=""><br>[Graintarg](../kibo/Graintarg.md) |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Farming](../farm/README.md#farming) | 40–60 |

Home talents: [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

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

- **Fleece City** — 11 points

  <img src="../img/spawn/500420_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Selected Wheat Seeds — Special Skill

<img src="../img/skill/tex_icon_petskill_500421_01_4.png" width="48" alt="">

id `50042001` · JP 厳選された麦の種 · internal 精选麦种 · element Wood Attribute

Fires 3 wheat seeds. Allies who pick them up recover Energy and HP.

> Fires 3 wheat seeds. An ally who picks one up recovers {0} Energy and HP equal to {1} of this Kibo's Max HP.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1% | 1.2% |
| 2 | 1.2% | 1.4% |
| 3 | 1.5% | 1.8% |
| 4 | 1.8% | 2.1% |
| 5 | 2% | 2.4% |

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

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Grainy - Increase Energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 100% |
  | 2 | none | 120% |
  | 3 | none | 150% |
  | 4 | none | 180% |
  | 5 | none | 200% |

  <details><summary>raw data</summary>

  element `500420000` (ConfigTSpElementParams) · combineType Cover, combineNumber 1, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  Lv1: valueParam `1#10000\|2#0`

  Lv2: valueParam `1#12000\|2#0`

  Lv3: valueParam `1#15000\|2#0`

  Lv4: valueParam `1#18000\|2#0`

  Lv5: valueParam `1#20000\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Grainy - Restore HP — Percentage-based fixed healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 1.2% of current Max HP[0] of self |
  | 2 | none | 1.4% of current Max HP[0] of self |
  | 3 | none | 1.8% of current Max HP[0] of self |
  | 4 | none | 2.1% of current Max HP[0] of self |
  | 5 | none | 2.4% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500420001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#120\|2#0`

  Lv2: valueParam `1#140\|2#0`

  Lv3: valueParam `1#180\|2#0`

  Lv4: valueParam `1#210\|2#0`

  Lv5: valueParam `1#240\|2#0`

  </details>

## Skills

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

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

### Rockfall Rain — Skill

<img src="../img/skill/tex_icon_petskill_506007_3.png" width="48" alt="">

id `506022` · JP 落石の雨 · internal 落石雨 · element Earth

Summons 3 falling rocks above the target location, dealing Earth DMG to enemies.

> Summons 3 falling rocks above the target location, dealing {0} of ATK as Earth DMG to enemies in the area per 1 rock.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Falling Rocks L2 - damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK[0] of self |
  | 2 | none | 21% of current ATK[0] of self |
  | 3 | none | 26.2% of current ATK[0] of self |
  | 4 | none | 31.5% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50602201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Co-op Attack

### Grenard's Heavy Blow — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50042003` · JP グレナードの重撃 · internal 粒粒重击 · element Wood Attribute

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Grainy Break — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500420002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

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

  duration: 1 · damage: none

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

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Earth attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-地 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 粒扎德--宠物大招瞬移 — helper (blink)

id `50042002`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Inspiring Grain — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101405` · JP 鼓舞の穀粒 · internal 振奋谷粒

When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

> When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invigorating Fruit — When casting a special skill, partner and self recover 25% max HP and gain the "Small" Crit Boost effect.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510140503`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Partner and self restore 25% Max HP*
  - then applies element `510140502`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): and gain +10% Crit Rate for 5s;*
  - then applies element `510140503`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Partner and self restore 25% Max HP*
  - then applies element `510140502`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): and gain +10% Crit Rate for 5s;*

  duration: 1

  <details><summary>raw data</summary>

  element `510140501` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Partner and self restore 25% Max HP*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `510140503` (ConfigTDamageElementParams) · maxCount -1, combineType Coexist, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): and gain +10% Crit Rate for 5s;*

  duration: 1 · amount: 5 s

  <details><summary>raw data</summary>

  element `510140502` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#400\|2#0`

  </details>

[other Kibo with this trait](../traits/Inspiring_Grain.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Persistent I](../factors/Persistent_I.md) (`532092`)
- Innate factor pool: [Persistent II](../factors/Persistent_II.md) (`532093`)
- Innate factor pool: [Persistent III](../factors/Persistent_III.md) (`532094`)
- Innate factor pool: [Indomitable I](../factors/Indomitable_I.md) (`532095`)
- Innate factor pool: [Indomitable II](../factors/Indomitable_II.md) (`532096`)
- Innate factor pool: [Indomitable III](../factors/Indomitable_III.md) (`532097`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
