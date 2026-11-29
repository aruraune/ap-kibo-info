# Draforg

JP ドラフォルグ · id `500765` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

> As Draforg matures, its ambition grows along with its size and strength. By this stage it already has an established territory, with heaps of treasures gathered from far and wide in the depths of its cave: ores, gems, broken weapons, and objects made by sapient peoples whose purpose it doesn't understand but which "look impressive somehow." Unlike its reckless younger self, Draforg is beginning to learn strategy and leadership.

[← index](../README.md) · [Kibo Arena version](../arena/Draforg.md)

## Special Skill

### Draforg's Blaze — Special Skill

id `50076501` · JP ドラフォルグの烈火 · internal 炽焰煌煌 · element Fire Attribute

Repeatedly attacks enemies, dealing Fire DMG.

> Sweeps the area with searing dragon breath, dealing up to {0} of ATK as Fire DMG. It leaves embers along its path. When the sweep ends, they explode, dealing up to {1} of ATK as additional Fire DMG to enemies in range.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1086% | 271.2% |
| 2 | 1302.6% | 325.8% |
| 3 | 1628.6% | 407.4% |
| 4 | 1954.1% | 488.4% |
| 5 | 2171.7% | 543% |

**Cooldown in battle:** 16 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Flamethrower damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135.7% of ATK[0] of self |
  | 2 | none | 162.9% of ATK[0] of self |
  | 3 | none | 203.6% of ATK[0] of self |
  | 4 | none | 244.3% of ATK[0] of self |
  | 5 | none | 271.5% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500765057` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13570\|2#0`

  Lv2: valueParam `1#16290\|2#0`

  Lv3: valueParam `1#20360\|2#0`

  Lv4: valueParam `1#24430\|2#0`

  Lv5: valueParam `1#27150\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Spray damage (multi-hit) — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20.4% of ATK[0] of self |
  | 2 | none | 24.4% of ATK[0] of self |
  | 3 | none | 30.5% of ATK[0] of self |
  | 4 | none | 36.6% of ATK[0] of self |
  | 5 | none | 40.7% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500765059` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2040\|2#0`

  Lv2: valueParam `1#2440\|2#0`

  Lv3: valueParam `1#3050\|2#0`

  Lv4: valueParam `1#3660\|2#0`

  Lv5: valueParam `1#4070\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Explosion - Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 45.2% of ATK[0] of self |
  | 2 | none | 54.3% of ATK[0] of self |
  | 3 | none | 67.9% of ATK[0] of self |
  | 4 | none | 81.4% of ATK[0] of self |
  | 5 | none | 90.5% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500765060` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4520\|2#0`

  Lv2: valueParam `1#5430\|2#0`

  Lv3: valueParam `1#6790\|2#0`

  Lv4: valueParam `1#8140\|2#0`

  Lv5: valueParam `1#9050\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Flamethrower damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 339.3% of ATK[0] of self |
  | 2 | none | 407.2% of ATK[0] of self |
  | 3 | none | 509% of ATK[0] of self |
  | 4 | none | 610.8% of ATK[0] of self |
  | 5 | none | 678.7% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500765066` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#33930\|2#0`

  Lv2: valueParam `1#40720\|2#0`

  Lv3: valueParam `1#50900\|2#0`

  Lv4: valueParam `1#61080\|2#0`

  Lv5: valueParam `1#67870\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Spray damage (multi-hit) — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 81.4% of ATK[0] of self |
  | 2 | none | 97.7% of ATK[0] of self |
  | 3 | none | 122.2% of ATK[0] of self |
  | 4 | none | 146.6% of ATK[0] of self |
  | 5 | none | 162.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500765068` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8140\|2#0`

  Lv2: valueParam `1#9770\|2#0`

  Lv3: valueParam `1#12220\|2#0`

  Lv4: valueParam `1#14660\|2#0`

  Lv5: valueParam `1#16290\|2#0`

  </details>

## Skills

### Homing Fireball — Skill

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

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Small Fireball Triple - damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of ATK[0] of self |
  | 2 | none | 8.7% of ATK[0] of self |
  | 3 | none | 10.9% of ATK[0] of self |
  | 4 | none | 13.1% of ATK[0] of self |
  | 5 | none | 14.6% of ATK[0] of self |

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
  | 1 | none | 19.4% of ATK[0] of self |
  | 2 | none | 23.3% of ATK[0] of self |
  | 3 | none | 29.1% of ATK[0] of self |
  | 4 | none | 35% of ATK[0] of self |
  | 5 | none | 38.8% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701315` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1940\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2330\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2910\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3880\|2#0\|3#0\|7#10000`

  </details>

### Meteorfall — Skill

id `501014` · JP メテオフォール · internal 陨石坠落 · element Fire Attribute

Summons 1 meteor overhead and drops it on the enemy, dealing Fire DMG.

> Summons 1 meteor overhead and drops it on the enemy, dealing {0} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Fire Attribute Floating Cannon Bullet - Damage — 17%-Fire attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.7% of ATK[0] of self |
  | 2 | none | 10.5% of ATK[0] of self |
  | 3 | none | 13.1% of ATK[0] of self |
  | 4 | none | 15.7% of ATK[0] of self |
  | 5 | none | 17.5% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101401` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1750\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Meteor - Explosion Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of ATK[0] of self |
  | 2 | none | 62.9% of ATK[0] of self |
  | 3 | none | 78.7% of ATK[0] of self |
  | 4 | none | 94.4% of ATK[0] of self |
  | 5 | none | 104.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101402` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Draforg's Sturdy Wings — Co-op Attack

id `50076504` · JP ドラフォルグの堅翼 · internal 炽煌坚翼 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Slashes forward, dealing {0} of ATK as Fire DMG to enemies in the area and heavy damage to their Posture Gauges.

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
  *Developer note (machine-translated): [Pet] Combined Attack Skill (Break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of ATK[0] of self |
  | 2 | none | 351.6% of ATK[0] of self |
  | 3 | none | 452% of ATK[0] of self |
  | 4 | none | 552.5% of ATK[0] of self |
  | 5 | none | 652.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500765056` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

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

### 炽煌龙-大招瞬移 — helper (blink)

id `50076503`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Dragonfire — Trait

id `520169` · JP 竜炎 · internal 龙炎

At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

> At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill damage increased by 60%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 5400 |

  <details><summary>raw data</summary>

  element `520169002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#5400\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): -18 Damage Bonus*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -1800 |

  <details><summary>raw data</summary>

  element `520169004` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1800\|2#0`

  </details>

[other Kibo with this trait](../traits/Dragonfire.md)

### Dragon Bloodline — Trait

id `5101201` · JP 竜族の血脈 · internal 龙族血脉

Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

> Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Attack and HP increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 4.7% |

  <details><summary>raw data</summary>

  element `510120101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

- **MAXHP +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Attack and HP increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 4.7% |

  <details><summary>raw data</summary>

  element `510120102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Defense increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 4.7% |

  <details><summary>raw data</summary>

  element `510120103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

[other Kibo with this trait](../traits/Dragon_Bloodline.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Overheat](../factors/Overheat.md) (`536024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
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
