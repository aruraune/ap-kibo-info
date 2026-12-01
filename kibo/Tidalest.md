# Tidalest

<img src="../img/kibo/500004.png" width="256" alt="Tidalest">

JP タイダレスト · id `500004` · element Water Attribute · tier 1 · race Fantasy, Elemental · role Healing

Variant name: Variant Tidalest

> Tidalest could be called the embodiment of the will of water. Though it has gained immense power, it remains gentle and easygoing and prefers peaceful surroundings.

[← index](../README.md) · [Kibo Arena version](../arena/Tidalest.md)

## Evolution

| <img src="../img/kibo/500002.png" width="96" alt=""><br>[Rainy](../kibo/Rainy.md) | → Lv20 | <img src="../img/kibo/500003.png" width="96" alt=""><br>[Rainel](../kibo/Rainel.md) | → Lv40 | <img src="../img/kibo/500004.png" width="96" alt=""><br>**Tidalest** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Element](../farm/README.md#element) | 15–30 |
| [Watering](../farm/README.md#watering) | 15–30 |

Home talents: [Water Element Expert](../home-talents/Water_Element_Expert.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302023.png" width="48" alt=""> | [Elemental Sand](../materials/Elemental_Sand.md) | 1 | 12 min | 5 |
| <img src="../img/material/302026.png" width="48" alt=""> | [Elemental Lump](../materials/Elemental_Lump.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 2 points

  <img src="../img/spawn/500004_100.jpg" width="480" alt="Sprout Valley">

- **Sprout Valley - Low** — 1 point

## Special Skill

### Tidal Ripple — Special Skill

<img src="../img/skill/tex_icon_petskill_500004_02_6.png" width="48" alt="">

id `50000404` · JP 潮汐の波紋 · internal 潮汐涟漪 · element Water Attribute

Restores HP to all allies. Water allies gain increased Healing Received. Grants all allies 1 Water Mark.

> Sends out 1 ripple, restoring HP to all allies equal to {0} of this Kibo's Max HP. Also restores {1} of its own Max HP every 2s for 10s. Grants Water allies "Healing Received Up (S)", increasing Healing Received by {2} for 16s. Also grants all allies 1 Water Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 3.4% | 0.7% | 4% |
| 2 | 4.1% | 0.8% | 4% |
| 3 | 5.1% | 1% | 4% |
| 4 | 6.1% | 1.2% | 4% |
| 5 | 6.8% | 1.4% | 4% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Triggers once every 2s — Restore HP*
  - then applies element `500004025`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Tidalest - Surging Spring - continuous recovery — 5% max HP*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `500004026` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Tidalest - Surging Spring - continuous recovery — 5% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.7% of current Max HP[0] of self |
  | 2 | none | 0.8% of current Max HP[0] of self |
  | 3 | none | 1% of current Max HP[0] of self |
  | 4 | none | 1.2% of current Max HP[0] of self |
  | 5 | none | 1.4% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500004025` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#70\|2#0\|7#10000`

  Lv2: valueParam `1#80\|2#0\|7#10000`

  Lv3: valueParam `1#100\|2#0\|7#10000`

  Lv4: valueParam `1#120\|2#0\|7#10000`

  Lv5: valueParam `1#140\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rising Spring Surge - Recovery — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3.4% of current Max HP[0] of self |
  | 2 | none | 4.1% of current Max HP[0] of self |
  | 3 | none | 5.1% of current Max HP[0] of self |
  | 4 | none | 6.1% of current Max HP[0] of self |
  | 5 | none | 6.8% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500004023` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#340\|2#0\|7#10000`

  Lv2: valueParam `1#410\|2#0\|7#10000`

  Lv3: valueParam `1#510\|2#0\|7#10000`

  Lv4: valueParam `1#610\|2#0\|7#10000`

  Lv5: valueParam `1#680\|2#0\|7#10000`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `850` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water Ball damage amplification increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `854` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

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

- **Shield** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Shield — 5% max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 2.3% of current Max HP[0] of target |
  | 2 | 10 s | 2.6% of current Max HP[0] of target |
  | 3 | 10 s | 3% of current Max HP[0] of target |
  | 4 | 10 s | 3.4% of current Max HP[0] of target |
  | 5 | 10 s | 3.8% of current Max HP[0] of target |

  <details><summary>raw data</summary>

  element `500004024` (ConfigTShieldElementParams) · combineType Cover, combineNumber -1, elementType ShieldElement

  shield: formula 108 `(target.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#230\|2#10000\|7#10000`

  Lv2: valueParam `1#260\|2#10000\|7#10000`

  Lv3: valueParam `1#300\|2#10000\|7#10000`

  Lv4: valueParam `1#340\|2#10000\|7#10000`

  Lv5: valueParam `1#380\|2#10000\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`500004031` Fx

</details>

## Skills

### Bubble Volley — Skill

<img src="../img/skill/tex_icon_PetSkillPool_502162_6.png" width="48" alt="">

id `502162` · JP 連発バブル · internal 连射水泡 · element Water Attribute

Fires several small bubbles at enemies, dealing Water DMG and reducing ATK.

> Fires 6 small bubbles that drift slowly toward the enemy, dealing {0} of ATK as Water DMG per 1 bubble. Inflicts "ATK Down (S)" on enemies, reducing their ATK by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.3% | 2.5% | 0% |
| 2 | 6.4% | 2.5% | 0% |
| 3 | 8% | 2.5% | 0% |
| 4 | 9.6% | 2.5% | 0% |
| 5 | 10.6% | 2.5% | 0% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bubble Drone L1 - Bubble damage — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.3% of current ATK[0] of self |
  | 2 | none | 6.4% of current ATK[0] of self |
  | 3 | none | 8% of current ATK[0] of self |
  | 4 | none | 9.6% of current ATK[0] of self |
  | 5 | none | 10.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50216201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#530\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#640\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#800\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#960\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1060\|2#0\|3#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Physical ATK down 1 — Physical ATK down by [2.50%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2.5% |
  | 2 | 16 s | -2.5% |
  | 3 | 16 s | -2.5% |
  | 4 | 16 s | -2.5% |
  | 5 | 16 s | -2.5% |

  <details><summary>raw data</summary>

  element `540042` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

### Water Shot Jet — Skill

<img src="../img/skill/tex_icon_PetSkillPool_502152_6.png" width="48" alt="">

id `502152` · JP 水弾噴射 · internal 水弹速射 · element Water Attribute

Rapidly fires Water Orbs at enemies, dealing Water DMG.

> Rapidly fires 6 Water Orbs at enemies, dealing {0} of ATK as Water DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 8.7% | 0% | 0% |
| 2 | 10.5% | 0% | 0% |
| 3 | 13.1% | 0% | 0% |
| 4 | 15.7% | 0% | 0% |
| 5 | 17.5% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb Drone L2 - water bomb damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.7% of current ATK[0] of self |
  | 2 | none | 10.5% of current ATK[0] of self |
  | 3 | none | 13.1% of current ATK[0] of self |
  | 4 | none | 15.7% of current ATK[0] of self |
  | 5 | none | 17.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50215201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

## Co-op Attack

### Tidalest's Water Orb — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_6.png" width="48" alt="">

id `50000417` · JP タイダレストの水球 · internal 汐灵水球 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires 1 water ball at enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): Rainel combo skill*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500004030` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50000403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Self-Cleansing — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101404` · JP 自浄 · internal 自清洁

Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

> Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fluid creature — Every 20s, remove 1 negative effect from self and partner.*
  - then applies element `510140402`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Dispel — Dispel all current Debuffs on self*
  - then applies element `510140402`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Dispel — Dispel all current Debuffs on self*

  duration: 1

  <details><summary>raw data</summary>

  element `510140401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dispel — Dispel all current Debuffs on self*

  duration: 1

  <details><summary>raw data</summary>

  element `510140402` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

[other Kibo with this trait](../traits/Self-Cleansing.md)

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
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
