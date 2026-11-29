# Inky & Chalky

JP 小黒小白 · id `500557` · element Dark · tier 4 · race Fantasy, Spirit · role Support

> Inky & Chalky are a special pair of Kibo born in the shadows of Jinghua Cape. They can't move too far apart, but they can play together for more than half a day without ever getting bored. They're quick learners and endlessly curious about passersby. People tend to flee in fright when they notice they're being watched, which at least has taught the pair a wide range of expressions. For a long time, they thought "It's a ghost!" was their name, because that's what people shouted as they ran away.

[← index](../README.md) · [Kibo Arena version](../arena/Inky__Chalky.md)

## Special Skill

### Evil Spirit Absorption — Special Skill

id `50055701` · JP 悪霊吸収 · internal 恶灵吸取 · element Dark

Hits enemies multiple times for Dark DMG and increases all allies' CRIT DMG. Also grants all allies 1 Dark Mark.

> Draws evil spirits out of enemies, dealing {0} of ATK as Dark DMG 5 times. Also increases all allies' CRIT DMG by {1} for 12s. The bonus rises by {2} per 10% of this Kibo's base CRIT Rate, up to {3}. Grants all allies 1 Dark Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 10.9% | 1.5% | 0.9% | 7.5% |
| 2 | 13.1% | 1.5% | 1.1% | 9% |
| 3 | 16.3% | 1.5% | 1.4% | 11.3% |
| 4 | 19.6% | 1.5% | 1.7% | 13.5% |
| 5 | 21.8% | 1.5% | 1.9% | 15% |

**Cooldown in battle:** 24 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Big Chalky & Inky damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.9% of ATK[0] of self |
  | 2 | none | 13.1% of ATK[0] of self |
  | 3 | none | 16.3% of ATK[0] of self |
  | 4 | none | 19.6% of ATK[0] of self |
  | 5 | none | 21.8% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500557000` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1090\|2#0\|7#10000`

  Lv2: valueParam `1#1310\|2#0\|7#10000`

  Lv3: valueParam `1#1630\|2#0\|7#10000`

  Lv4: valueParam `1#1960\|2#0\|7#10000`

  Lv5: valueParam `1#2180\|2#0\|7#10000`

  </details>

- **CRI_DMG +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Inky & Chalky - Crit damage increase — Value based on own crit rate, lasts 12s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 12 s | min(7.5, 1.5 + 0.000857 × CRI[4] of source)% |
  | 2 | 12 s | min(9, 1.5 + 0.001071 × CRI[4] of source)% |
  | 3 | 12 s | min(11.3, 1.5 + 0.0014 × CRI[4] of source)% |
  | 4 | 12 s | min(13.5, 1.5 + 0.001714 × CRI[4] of source)% |
  | 5 | 12 s | min(15, 1.5 + 0.001929 × CRI[4] of source)% |

  <details><summary>raw data</summary>

  element `500557008` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI_DMG, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2074 `F_MIN(B,(source.CRI[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#857\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#1071\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#1400\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#1714\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#1929\|2#1500\|7#10000\|8#150`

  </details>

## Skills

### Shadow Barrage — Skill

id `509001` · JP 暗影連射 · internal 暗影连射 · element Dark

Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of ATK[0] of self |
  | 2 | none | 8.7% of ATK[0] of self |
  | 3 | none | 10.9% of ATK[0] of self |
  | 4 | none | 13.1% of ATK[0] of self |
  | 5 | none | 14.6% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701353` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

### Ghostfire Orb — Skill

id `509017` · JP 幽火の玉 · internal 鬼火 · element Dark

Fires 2 Ghostfire Orbs at the enemy, dealing Dark DMG and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Fires 2 slow-moving Ghostfire Orbs at enemies, dealing {0} of ATK as Dark DMG on hit and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {1} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {2} of the inflicter's ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.4% | 2.2% | 4.4% |
| 2 | 5.2% | 2.6% | 5.2% |
| 3 | 6.6% | 3.3% | 6.6% |
| 4 | 7.8% | 3.9% | 7.9% |
| 5 | 8.8% | 4.4% | 8.7% |

**Cooldown in battle:** 3 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Will-o'-Wisp - damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.2% of ATK[0] of self |
  | 2 | none | 2.6% of ATK[0] of self |
  | 3 | none | 3.3% of ATK[0] of self |
  | 4 | none | 3.9% of ATK[0] of self |
  | 5 | none | 4.4% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002144` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#220\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#260\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#330\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#390\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#440\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (pet) Will-o'-Wisp - damage final damage — Caster's 20% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.4% of ATK[0] of source |
  | 2 | none | 5.2% of ATK[0] of source |
  | 3 | none | 6.6% of ATK[0] of source |
  | 4 | none | 7.9% of ATK[0] of source |
  | 5 | none | 8.7% of ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002150` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#870\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (pet) Will-o'-Wisp - damage per-tick damage — Caster's 10% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.2% of ATK[0] of source |
  | 2 | none | 2.6% of ATK[0] of source |
  | 3 | none | 3.3% of ATK[0] of source |
  | 4 | none | 3.9% of ATK[0] of source |
  | 5 | none | 4.4% of ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002151` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#220\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#260\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#330\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#390\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#440\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Power of Inky & Chalky — Co-op Attack

id `50055703` · JP 小黒小白の力 · internal 黑白之力 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): [Final] Big Chalky & Inky combo attack — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of ATK[0] of self |
  | 2 | none | 351.6% of ATK[0] of self |
  | 3 | none | 452% of ATK[0] of self |
  | 4 | none | 552.5% of ATK[0] of self |
  | 5 | none | 652.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500557002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 暗-解密技能 — world skill: Attack

id `509101` · element Dark

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-暗 — world skill: Mining

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

id `700309`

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

id `50055702` · element Dark

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Ghostfire — Trait

id `5101317` · JP 幽火 · internal 幽火

Increases all allies' CRIT Rate by 9.5%.

> Increases all allies' CRIT Rate by 9.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ghostfire — Whole team crit rate +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 950 |

  <details><summary>raw data</summary>

  element `510131701` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#950\|2#0`

  </details>

[other Kibo with this trait](../traits/Ghostfire.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
