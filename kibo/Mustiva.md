# Mustiva

JP マスティーバ · id `500263` · element Water Attribute · tier 5 · race Unique, Beast · role One Hit

> Mustiva don't claim their title themselves. It's an honor "bestowed" by the local Kibo after winning them over with their creations. They have grown more stately and composed, but remain gentle and humble. When a Mustiva finds a Kibo without a suitable burrow, it builds a beautiful, intricately crafted home to suit it.

[← index](../README.md) · [Kibo Arena version](../arena/Mustiva.md)

## Special Skill

### Surging Wave Strike — Special Skill

id `50026302` · JP 怒濤の一撃 · internal 大师狸击 · element Water Attribute

Increases this Kibo's Break Efficiency and deals Water DMG to enemies multiple times.

> Gains "Break Efficiency Up (L)", increasing own Break Efficiency by {0} for 16s. Then hits enemies ahead repeatedly for up to {1} of ATK as Water DMG.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 25% | 1757.2% |
| 2 | 25% | 2108.6% |
| 3 | 25% | 2635.8% |
| 4 | 25% | 3162.8% |
| 5 | 25% | 3514.2% |

**Cooldown in battle:** 24 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Billiver - Exclusive 2 - Torrent Combo - ground slam damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 175.7% of ATK[0] of self |
  | 2 | none | 210.9% of ATK[0] of self |
  | 3 | none | 263.6% of ATK[0] of self |
  | 4 | none | 316.3% of ATK[0] of self |
  | 5 | none | 351.4% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500263004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17570\|2#0\|7#10000`

  Lv2: valueParam `1#21090\|2#0\|7#10000`

  Lv3: valueParam `1#26360\|2#0\|7#10000`

  Lv4: valueParam `1#31630\|2#0\|7#10000`

  Lv5: valueParam `1#35140\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Billiver - Exclusive 2 - Torrent Combo final hit damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 234.3% of ATK[0] of self |
  | 2 | none | 281.1% of ATK[0] of self |
  | 3 | none | 351.4% of ATK[0] of self |
  | 4 | none | 421.7% of ATK[0] of self |
  | 5 | none | 468.6% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500263012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#23430\|2#0\|7#10000`

  Lv2: valueParam `1#28110\|2#0\|7#10000`

  Lv3: valueParam `1#35140\|2#0\|7#10000`

  Lv4: valueParam `1#42170\|2#0\|7#10000`

  Lv5: valueParam `1#46860\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Master Billiver - Exclusive 2 - Torrent Combo - first two hits*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 263.6% of ATK[0] of self |
  | 2 | none | 316.3% of ATK[0] of self |
  | 3 | none | 395.4% of ATK[0] of self |
  | 4 | none | 474.4% of ATK[0] of self |
  | 5 | none | 527.1% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500263013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#26360\|2#0\|7#10000`

  Lv2: valueParam `1#31630\|2#0\|7#10000`

  Lv3: valueParam `1#39540\|2#0\|7#10000`

  Lv4: valueParam `1#47440\|2#0\|7#10000`

  Lv5: valueParam `1#52710\|2#0\|7#10000`

  </details>

## Skills

### Torrent of Water Shots — Skill

id `502033` · JP 水弾の奔流 · internal 水弹倾泻 · element Water Attribute

Fires a rapid barrage of small water balls at enemies, followed by a large water ball, dealing Water DMG.

> Quickly fires 16 small water balls at enemies, dealing {0} of ATK as Water DMG per 1 ball. Finishes with 1 large water ball that deals {1} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.3% | 17% | 0% |
| 2 | 5.1% | 20.4% | 0% |
| 3 | 6.4% | 25.6% | 0% |
| 4 | 7.7% | 30.7% | 0% |
| 5 | 8.5% | 34.1% | 0% |

**Cooldown in battle:** 17 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3 - small water bomb damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.3% of ATK[0] of self |
  | 2 | none | 5.1% of ATK[0] of self |
  | 3 | none | 6.4% of ATK[0] of self |
  | 4 | none | 7.7% of ATK[0] of self |
  | 5 | none | 8.5% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50203301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#430\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#510\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#640\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#770\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#850\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Water Bomb L3-Water Burst Bomb Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of ATK[0] of self |
  | 2 | none | 20.4% of ATK[0] of self |
  | 3 | none | 25.6% of ATK[0] of self |
  | 4 | none | 30.7% of ATK[0] of self |
  | 5 | none | 34.1% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50203302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2040\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

### Thunder Bubble Array — Skill

id `502103` · JP バブル雷陣 · internal 泡泡雷阵 · element Water Attribute

Spawns several bubbles near enemies for a short time. They explode on hit, dealing Water DMG and reducing ATK.

> For a short time, continuously spawns floating bubbles at random points near enemies. They explode on hit, dealing {0} of ATK as Water DMG per 1 explosion. Inflicts "ATK Down (L)", reducing enemy ATK by {1} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.9% | 5% | 0% |
| 2 | 7% | 5% | 0% |
| 3 | 8.8% | 5% | 0% |
| 4 | 10.5% | 5% | 0% |
| 5 | 11.7% | 5% | 0% |

**Cooldown in battle:** 17 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bubble Mine L3 - damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.9% of ATK[0] of self |
  | 2 | none | 7% of ATK[0] of self |
  | 3 | none | 8.8% of ATK[0] of self |
  | 4 | none | 10.5% of ATK[0] of self |
  | 5 | none | 11.7% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50210301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#590\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#700\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#880\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1170\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Mustiva's Water Jet — Co-op Attack

id `50026304` · JP マスティーバの水流 · internal 大师水流 · element Water Attribute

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

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Mustiva combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of ATK[0] of self |
  | 2 | none | 351.6% of ATK[0] of self |
  | 3 | none | 452% of ATK[0] of self |
  | 4 | none | 552.5% of ATK[0] of self |
  | 5 | none | 652.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500263011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Azure Tide's Balm — Mounted Skill

id `50026306` · JP 碧波の潤い · internal 碧波润泽 · element Water Attribute

Harnesses the flow of water, increasing this Kibo's Movement Speed by 10% and underwater Movement Speed by an additional 10% for 15s.

> Harnesses the flow of water, increasing this Kibo's Movement Speed by 10% and underwater Movement Speed by an additional 10% for 15s.

**Cooldown in battle:** 24 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **PER_SPEED_SWIM flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Mount] - Mustiva - swim speed additionally increased — Swim speed additionally increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 1000 |

  <details><summary>raw data</summary>

  element `500263034` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID PER_SPEED_SWIM, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Mount] - Mustiva - movement speed additionally increased — Movement speed increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 1000 |

  <details><summary>raw data</summary>

  element `500263038` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### Water - Puzzle Skill — world skill: Attack

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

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

id `50026303`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Gift for Water — Trait

id `5101512` · JP 水を操る才能 · internal 驭水天赋

Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

> Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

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
