# Ysgar

<img src="../img/kibo/500021.png" width="256" alt="Ysgar">

JP イースガル · id `500021` · element Ice · tier 4 · race Unique, Beast · role Attack

> Ysgar have a keen sense of smell, move nimbly, and bear several sharp, icicle-like growths. Wild Ysgar always travel in packs, helping each other and following the lead wolf's orders with discipline. Tame Ysgar make loyal, agile companions that follow instructions calmly and swiftly.

[← index](../README.md) · [Kibo Arena version](../arena/Ysgar.md)

## Evolution

| <img src="../img/kibo/500020.png" width="96" alt=""><br>[Snowpup](../kibo/Snowpup.md) | → Lv30 | <img src="../img/kibo/500021.png" width="96" alt=""><br>**Ysgar** | → Lv60 | <img src="../img/kibo/500022.png" width="96" alt=""><br>[Luporime](../kibo/Luporime.md) |
|---|---|---|---|---|

## Where it spawns

*Spawn and encounter points in the map data, per map (some appear only during story steps or events).*

- **Charlulu Village** — 2 points

  <img src="../img/spawn/500021_200.jpg" width="480" alt="Charlulu Village">

- **map 6213** — 2 points
- **map 6345** — 2 points
- **map 6832** — 2 points
- **map 923** — 2 points
- **map 942** — 2 points
- **Sprout Valley** — 1 point

  <img src="../img/spawn/500021_100.jpg" width="480" alt="Sprout Valley">

- **Charlulu Village Mirror** — 1 point

  <img src="../img/spawn/500021_201.jpg" width="480" alt="Charlulu Village Mirror">

- **Rapids Ward Lv. 2** — 1 point
- **Rapids Ward Lv. 3** — 1 point
- **Rapids Ward Lv. 4** — 1 point
- **Bittercold Wall Lv. 2** — 1 point
- **Bittercold Wall Lv. 3** — 1 point
- **Bittercold Wall Lv. 4** — 1 point
- **Bittercold Wall Lv. 5** — 1 point
- **map 611** — 1 point
- **map 6209** — 1 point
- **map 6227** — 1 point
- **map 6327** — 1 point
- **map 6329** — 1 point
- **map 6351** — 1 point
- **map 6352** — 1 point
- **map 6355** — 1 point
- **map 6357** — 1 point
- **map 6362** — 1 point
- **map 647** — 1 point
- **map 655** — 1 point
- **map 6559** — 1 point
- **map 6567** — 1 point
- **map 662** — 1 point
- **map 663** — 1 point
- **map 667** — 1 point
- **map 6806** — 1 point
- **map 6810** — 1 point
- **map 6811** — 1 point
- **map 6813** — 1 point
- **map 6841** — 1 point
- **map 685** — 1 point
- **map 809** — 1 point

## Special Skill

### Ice Blade — Special Skill

id `50002102` · JP アイスブレード · internal 冰速横扫 · element Ice

Attacks enemies in front, dealing Ice DMG.

> Sweeps the area ahead, dealing up to {0} of ATK as Ice DMG to enemies.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 916.2% | 1.6% |
| 2 | 1099.5% | 1.6% |
| 3 | 1374.3% | 1.6% |
| 4 | 1649.1% | 1.6% |
| 5 | 1832.4% | 1.6% |

**Cooldown in battle:** 18 s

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

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): A5\|freeze frame\|*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500021044` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Xiaoxuelang - Exclusive 1 - Snow Wolf Sweep screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500021045` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 Slash - Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 305.4% of current ATK[0] of self |
  | 2 | none | 366.5% of current ATK[0] of self |
  | 3 | none | 458.1% of current ATK[0] of self |
  | 4 | none | 549.7% of current ATK[0] of self |
  | 5 | none | 610.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500021021` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#30540\|2#0\|7#10000`

  Lv2: valueParam `1#36650\|2#0\|7#10000`

  Lv3: valueParam `1#45810\|2#0\|7#10000`

  Lv4: valueParam `1#54970\|2#0\|7#10000`

  Lv5: valueParam `1#61080\|2#0\|7#10000`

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

### 3x Ice Pillar — Skill

id `503011` · JP 3連氷柱 · internal 冰锥 · element Ice

Fires multiple Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 ice pillars at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Spike - Damage — 35% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50302401` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

### Ice Spear — Skill

id `503012` · JP 氷の槍 · internal 冰矛 · element Ice

Fires 1 ice spear at enemies. It explodes on landing, also dealing Ice DMG to enemies in range.

> Fires 1 ice spear at enemies, dealing {0} of ATK as Ice DMG on hit. It explodes on landing, dealing {1} of ATK as Ice DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Spear hit explosion damage — 70% - Ice element - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK[0] of self |
  | 2 | none | 62.9% of current ATK[0] of self |
  | 3 | none | 78.7% of current ATK[0] of self |
  | 4 | none | 94.4% of current ATK[0] of self |
  | 5 | none | 104.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50302301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Ysgar's Slash — Co-op Attack

id `50002104` · JP イースガルの斬撃 · internal 冰速斩击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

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

  element `500021043` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-开心-冰 — world skill: Swift Step

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

id `700306`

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

id `50002101`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### First Strike Fang — Trait

id `5101306` · JP 先制の牙 · internal 先制之牙

After entering combat, increases DEF Penetration by 40% for 16s.

> After entering combat, increases DEF Penetration by 40% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Add trigger to monster*
  - then applies element `510130601`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510130605` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Priority Fang — Against targets with HP above 70%, defense penetration increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 4000 |

  <details><summary>raw data</summary>

  element `510130601` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#4000\|2#0`

  </details>

[other Kibo with this trait](../traits/First_Strike_Fang.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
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
