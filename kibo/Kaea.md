# Kaea

<img src="../img/kibo/500752.png" width="256" alt="Kaea">

JP カエア · id `500752` · element Water Attribute · tier 5 · race Unique, Beast · role Support

> Kaea was born on a farm outside Fleece. While still little, Kaea was taken in by the former director of Carnon Sanatorium, who placed the young Kibo in Anais's care. Over time, Kaea grew into a dependable Star Link companion, helping Anais treat patients and ease their families' worries. Anais made the medical bag Kaea carries, and whenever Anais needs help, Kaea is the first to rush to her side. Sometimes Anais feels that Kaea protects her just as much as she protects Kaea.

[← index](../README.md) · [Kibo Arena version](../arena/Kaea.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Watering](../farm/README.md#watering) | 40–40 |

Home talents: [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## How to obtain

- Bond reward from **Anais** — Claim at Bond Level 6 (a preset individual)

## Special Skill

### Rainbow Rain — Special Skill

<img src="../img/skill/tex_icon_petskill_500752_01_6.png" width="48" alt="">

id `50075201` · JP 虹の雨 · internal 彩虹之雨 · element Water Attribute

Summons a field that increases DEF and Healing Received for allies inside.

> Summons a field for 10s. Increases the DEF of allies inside by {0}, plus {1} for every 100 base DEF this Kibo has, up to {2}. Also grants allies inside "Healing Received Up (S)", increasing Healing Received by {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 3.6% | 1.8% | 18% | 4% |
| 2 | 3.6% | 2.3% | 21.6% | 4% |
| 3 | 3.6% | 2.9% | 27% | 4% |
| 4 | 3.6% | 3.6% | 32.4% | 4% |
| 5 | 3.6% | 4.1% | 36% | 4% |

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Kaea - Healing received bonus, defense bonus*

  | Lv | duration |
  |---|---|
  | 1 | 2 s |
  | 2 | 2 s |
  | 3 | 2 s |
  | 4 | 2 s |
  | 5 | 2 s |

  <details><summary>raw data</summary>

  element `500752004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Kaea - physical defense buff 1 — Physical defense increased by [20%] of the caster, lasting 2s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 3 s | min(18, 3.6 + 0.018 × base DEF[4] of source)% |
  | 2 | 3 s | min(21.6, 3.6 + 0.0225 × base DEF[4] of source)% |
  | 3 | 3 s | min(27, 3.6 + 0.02925 × base DEF[4] of source)% |
  | 4 | 3 s | min(32.4, 3.6 + 0.036 × base DEF[4] of source)% |
  | 5 | 3 s | min(36, 3.6 + 0.0405 × base DEF[4] of source)% |

  <details><summary>raw data</summary>

  element `500752008` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2072 `F_MIN(B,(source.DEF[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#18000\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#22500\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#29250\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#36000\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#40500\|2#3600\|7#10000\|8#360`

  </details>

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Healing received bonus increased by 1 — Healing bonus increased by [4%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 400 |
  | 2 | 16 s | 400 |
  | 3 | 16 s | 400 |
  | 4 | 16 s | 400 |
  | 5 | 16 s | 400 |

  <details><summary>raw data</summary>

  element `540079` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Kaea - Healing received bonus, defense bonus shield visual (no effect)*

  | Lv | duration |
  |---|---|
  | 1 | 3 s |
  | 2 | 3 s |
  | 3 | 3 s |
  | 4 | 3 s |
  | 5 | 3 s |

  <details><summary>raw data</summary>

  element `500752007` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **SUFFER_HEALUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): Kaea - healing received buff 1 — Healing received increased [10%], lasting 4s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 4 s | 29250 |
  | 2 | 4 s | 1000 |
  | 3 | 4 s | 1000 |
  | 4 | 4 s | 1000 |
  | 5 | 4 s | 1000 |

  <details><summary>raw data</summary>

  element `500752006` (ConfigTChangePropertyElementParams) · combineType Block, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#29250\|2#2700\|7#10000\|8#360`

  </details>

## Skills

### Water Shot Launch — Skill

<img src="../img/skill/tex_icon_petskill_502010_6.png" width="48" alt="">

id `502013` · JP 水弾発射 · internal 弹射水弹 · element Water Attribute

Fires a large bouncing Water Orb at enemies. It splashes and rebounds on hitting the ground, dealing Water DMG.

> Fires 1 large bouncing water ball at enemies, dealing {0} of ATK as Water DMG. Every time it hits the ground, it splashes and bounces, dealing {1} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17% | 68.2% | 0% |
| 2 | 20.4% | 81.8% | 0% |
| 3 | 25.6% | 102.3% | 0% |
| 4 | 30.7% | 122.7% | 0% |
| 5 | 34.1% | 136.3% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3-Water Burst Bomb Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 20.4% of current ATK[0] of self |
  | 3 | none | 25.6% of current ATK[0] of self |
  | 4 | none | 30.7% of current ATK[0] of self |
  | 5 | none | 34.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2040\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3-Wave Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 68.2% of current ATK[0] of self |
  | 2 | none | 81.8% of current ATK[0] of self |
  | 3 | none | 102.3% of current ATK[0] of self |
  | 4 | none | 122.7% of current ATK[0] of self |
  | 5 | none | 136.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50201302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6820\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#8180\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#10230\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#12270\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#13630\|2#0\|3#0\|7#10000`

  </details>

### Healing Bubble — Skill

<img src="../img/skill/tex_icon_petskill_502019_6.png" width="48" alt="">

id `502112` · JP 治癒バブル · internal 治愈泡泡 · element Water Attribute

Fires healing bubbles at allies, restoring their HP.

> Fires 1 Healing Bubble at an ally, restoring HP equal to {0} of this Kibo's Max HP.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 2.1% | 0% | 0% |
| 2 | 2.5% | 0% | 0% |
| 3 | 3.2% | 0% | 0% |
| 4 | 3.8% | 0% | 0% |
| 5 | 4.2% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Healing Bubble L2-Bubble Heal — 10% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.1% of current Max HP[0] of self |
  | 2 | none | 2.5% of current Max HP[0] of self |
  | 3 | none | 3.2% of current Max HP[0] of self |
  | 4 | none | 3.8% of current Max HP[0] of self |
  | 5 | none | 4.2% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `50211201` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#210\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#250\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#320\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#380\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#420\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Kaea's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50075203` · JP カエアの突進 · internal 盖娅冲撞 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Water DMG and heavy damage to its Posture Gauge.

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

  element `500752001` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

<details><summary>visual-only effects (1)</summary>

`600011` Fx

</details>

## Mounted Skill

### Blessing of Tidal Rain — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50075204_6.png" width="48" alt="">

id `50075205` · JP 潮雨の祝福 · internal 盖娅-坐骑技能 · element Water Attribute

Dismounts on activation and flies up into the sky to rain down a blessing. Increases DEF by {0} and Healing Received by {1} for allies in the area. Adds {2} to the bonuses for every 1000 base Max HP this Kibo has, up to {3}, for 10s.

> Dismounts on activation and flies up into the sky to rain down a blessing. Increases DEF by {0} and Healing Received by {1} for allies in the area. Adds {2} to the bonuses for every 1000 base Max HP this Kibo has, up to {3}, for 10s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 3.6% | 3.6% | 0.7% | 27% |

**Cooldown in battle:** 30 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  duration: 1

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  duration: 1

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  duration: 1

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  duration: 1

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Mount Kaea - Healing received bonus, defense bonus*

  duration: 1

  <details><summary>raw data</summary>

  element `500752014` (ConfigTBuffElementParams) · combineType Block, elementType BuffElement

  </details>

- **SUFFER_HEALUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): Kaea - healing received buff 1 — Healing received increased [10%], lasting 4s*

  duration: 1 · amount: 4 s

  <details><summary>raw data</summary>

  element `500752016` (ConfigTChangePropertyElementParams) · combineType Block, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#669\|2#2700\|7#10000\|8#360`

  </details>

- **DEF +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Mount Kaea - physical defense buff 1 — Physical defense increased by [20%] of the caster, lasting 4s*

  duration: 1 · amount: 4 s

  <details><summary>raw data</summary>

  element `500752017` (ConfigTChangePropertyElementParams) · combineType Block, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#669\|2#2700\|7#10000\|8#360`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Kaea - Healing received bonus, defense bonus shield visual (no effect)*

  duration: 1

  <details><summary>raw data</summary>

  element `500752007` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

### 盖娅-宠物大招瞬移 — helper (blink)

id `50075202`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Water Spray — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101308` · JP 飛び散る水しぶき · internal 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wet weather — After using a special skill, the whole team's Water-type damage increases by 2%, up to a maximum of 20%.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510130802`: **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*
  - then applies element `510130802`: **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*

  duration: 1

  <details><summary>raw data</summary>

  element `510130801` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#290\|2#0`

  </details>

[other Kibo with this trait](../traits/Water_Spray.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
