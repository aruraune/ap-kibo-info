# Waver

<img src="../img/kibo/500262.png" width="256" alt="Waver">

JP ウェイバー · id `500262` · element Water Attribute · tier 5 · race Unique, Beast · role Burst

> Waver travels the world in search of materials worthy of its masterpiece. It has firm ideas about architecture and builds different burrows and dams to suit its surroundings. As its skill grows, so do its confidence and pride, and it no longer gives ground easily.

[← index](../README.md) · [Kibo Arena version](../arena/Waver.md)

## Evolution

| <img src="../img/kibo/500261.png" width="96" alt=""><br>[Beaver](../kibo/Beaver.md) | → Lv40 | <img src="../img/kibo/500262.png" width="96" alt=""><br>**Waver** | → Lv60 | <img src="../img/kibo/500263.png" width="96" alt=""><br>[Mustiva](../kibo/Mustiva.md) |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Watering](../farm/README.md#watering) | 40–60 |

Home talents: [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## Special Skill

### Wave Strike — Special Skill

<img src="../img/skill/tex_icon_petskill_500263_02_6.png" width="48" alt="">

id `50026202` · JP 波の一撃 · internal 波波狸击 · element Water Attribute

Increases this Kibo's Break Efficiency and deals Water DMG to enemies multiple times.

> Gains "Break Efficiency Up (S)", increasing own Break Efficiency by {0} for 16s. Then repeatedly attacks enemies ahead, dealing up to {1} of ATK as Water DMG.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 12.5% | 1882% |
| 2 | 12.5% | 2258% |
| 3 | 12.5% | 2822.7% |
| 4 | 12.5% | 3387.2% |
| 5 | 12.5% | 3763.5% |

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
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hits 1 & 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 188.2% of current ATK[0] of self |
  | 2 | none | 225.8% of current ATK[0] of self |
  | 3 | none | 282.3% of current ATK[0] of self |
  | 4 | none | 338.7% of current ATK[0] of self |
  | 5 | none | 376.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500262002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18820\|2#0\|7#10000`

  Lv2: valueParam `1#22580\|2#0\|7#10000`

  Lv3: valueParam `1#28230\|2#0\|7#10000`

  Lv4: valueParam `1#33870\|2#0\|7#10000`

  Lv5: valueParam `1#37640\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hit 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 282.3% of current ATK[0] of self |
  | 2 | none | 338.7% of current ATK[0] of self |
  | 3 | none | 423.4% of current ATK[0] of self |
  | 4 | none | 508.1% of current ATK[0] of self |
  | 5 | none | 564.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500262011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#28230\|2#0\|7#10000`

  Lv2: valueParam `1#33870\|2#0\|7#10000`

  Lv3: valueParam `1#42340\|2#0\|7#10000`

  Lv4: valueParam `1#50810\|2#0\|7#10000`

  Lv5: valueParam `1#56450\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hit 4*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 376.4% of current ATK[0] of self |
  | 2 | none | 451.6% of current ATK[0] of self |
  | 3 | none | 564.5% of current ATK[0] of self |
  | 4 | none | 677.4% of current ATK[0] of self |
  | 5 | none | 752.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500262010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#37640\|2#0\|7#10000`

  Lv2: valueParam `1#45160\|2#0\|7#10000`

  Lv3: valueParam `1#56450\|2#0\|7#10000`

  Lv4: valueParam `1#67740\|2#0\|7#10000`

  Lv5: valueParam `1#75270\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Bever - Exclusive 2 - Torrent Combo - hit 5*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 282.3% of current ATK[0] of self |
  | 2 | none | 338.7% of current ATK[0] of self |
  | 3 | none | 423.4% of current ATK[0] of self |
  | 4 | none | 508.1% of current ATK[0] of self |
  | 5 | none | 564.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500262004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#28230\|2#0\|7#10000`

  Lv2: valueParam `1#33870\|2#0\|7#10000`

  Lv3: valueParam `1#42340\|2#0\|7#10000`

  Lv4: valueParam `1#50810\|2#0\|7#10000`

  Lv5: valueParam `1#56450\|2#0\|7#10000`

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

## Skills

### Rapid Water Shots — Skill

<img src="../img/skill/tex_icon_PetSkillPool_502032_6.png" width="48" alt="">

id `502032` · JP 水弾速射 · internal 水弹速射 · element Water Attribute

Fires a rapid barrage of small water balls at enemies, dealing Water DMG.

> Rapidly fires 6 small Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 8.7% | 0% | 0% |
| 2 | 10.5% | 0% | 0% |
| 3 | 13.1% | 0% | 0% |
| 4 | 15.7% | 0% | 0% |
| 5 | 17.5% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L2 - Water Bomb Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.7% of current ATK[0] of self |
  | 2 | none | 10.5% of current ATK[0] of self |
  | 3 | none | 13.1% of current ATK[0] of self |
  | 4 | none | 15.7% of current ATK[0] of self |
  | 5 | none | 17.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50203201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1750\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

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

### Waver's Water Jet — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50026204` · JP ウェイバーの水流 · internal 波狸水流 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): [Final] Pet Wave Beaver combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500262000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50026203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Gift for Water — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101512` · JP 水を操る才能 · internal 驭水天赋

Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

> Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): For each Water mark, ATK and break increase by 10%*
  - condition 13 with param 850
  - then applies element `510151202`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): ATK up 10%*
  - then applies element `510151203`: **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Break efficiency up 10%*

  duration: 1

  <details><summary>raw data</summary>

  element `510151201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): ATK up 10%*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `510151202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Break efficiency up 10%*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `510151203` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

[other Kibo with this trait](../traits/Gift_for_Water.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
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
