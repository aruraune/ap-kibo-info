# Kirami

JP キラミィ · id `500117` · element Light · tier 4 · race Unique, Beast · role Attack

> Kirami draws most of its magic from starlight. At night it gathers as much as it can and stores it in the jewel on its chest. Starlight is vital to Kirami's growth. The more it basks in the light, the smoother its coat becomes, and the tip of its tail begins to shine.

[← index](../README.md) · [Kibo Arena version](../arena/Kirami.md)

## Special Skill

### Torrent of Starlight — Special Skill

id `50011701` · JP 星灯りの奔流 · internal 星光迸发 · element Light

Fires starlight shots, dealing Light DMG to enemies. Consumes 1 Light Mark to deal EX DMG.

> Releases all stored starlight, firing 3 starlight projectiles that deal {0} of ATK as Light DMG per 1 projectile to enemies. Then fires 1 gleaming projectile that deals {1} of ATK as Light DMG to enemies. Consumes 1 Light Mark to deal EX DMG 1 time.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 81.4% | 488.6% |
| 2 | 97.7% | 586.4% |
| 3 | 122.2% | 733% |
| 4 | 146.6% | 879.6% |
| 5 | 162.9% | 977.3% |

**Cooldown in battle:** 18 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Kirami exclusive skill damage (large) — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 488.6% of ATK[0] of self |
  | 2 | none | 586.4% of ATK[0] of self |
  | 3 | none | 733% of ATK[0] of self |
  | 4 | none | 879.6% of ATK[0] of self |
  | 5 | none | 977.3% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500117005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#48860\|2#0\|7#10000`

  Lv2: valueParam `1#58640\|2#0\|7#10000`

  Lv3: valueParam `1#73300\|2#0\|7#10000`

  Lv4: valueParam `1#87960\|2#0\|7#10000`

  Lv5: valueParam `1#97730\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Kirami exclusive skill damage (small) — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 81.4% of ATK[0] of self |
  | 2 | none | 97.7% of ATK[0] of self |
  | 3 | none | 122.2% of ATK[0] of self |
  | 4 | none | 146.6% of ATK[0] of self |
  | 5 | none | 162.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500117006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8140\|2#0\|7#10000`

  Lv2: valueParam `1#9770\|2#0\|7#10000`

  Lv3: valueParam `1#12220\|2#0\|7#10000`

  Lv4: valueParam `1#14660\|2#0\|7#10000`

  Lv5: valueParam `1#16290\|2#0\|7#10000`

  </details>

## Skills

### Celestial Light Laser — Skill

id `508052` · JP 天輝レーザー · internal 天辉光束 · element Light

Rains down beams of light, dealing Light DMG.

> Gathers light and brings down 1 beam on the target location, dealing up to {0} of ATK as Light DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.04% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] - pet damage - laser*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of ATK[0] of self |
  | 2 | none | 62.9% of ATK[0] of self |
  | 3 | none | 78.7% of ATK[0] of self |
  | 4 | none | 94.4% of ATK[0] of self |
  | 5 | none | 104.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50805201` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

### Light Orb Follow-Up — Skill

id `508011` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Gathers light and fires homing light projectiles at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] - Kibo damage - light orb*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of ATK[0] of self |
  | 2 | none | 26.2% of ATK[0] of self |
  | 3 | none | 32.8% of ATK[0] of self |
  | 4 | none | 39.3% of ATK[0] of self |
  | 5 | none | 43.7% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50801101` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Kirami's Claw Strike — Co-op Attack

id `50011703` · JP キラミィの爪撃 · internal 小星爪击 · element Light

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Punches enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Kirami combo damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of ATK[0] of self |
  | 2 | none | 351.6% of ATK[0] of self |
  | 3 | none | 452% of ATK[0] of self |
  | 4 | none | 552.5% of ATK[0] of self |
  | 5 | none | 652.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500117001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 光-解密技能 — world skill: Attack

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-光 — world skill: Mining

id `700108`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-光 — world skill: Swift Step

id `700208`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-光 — slot 506

id `700308`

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

id `50011702`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Starlight — Trait

id `520180` · JP 星灯り · internal 星光

Gains 1 stack of "Starlight" every 20s, up to 2 stacks. Each 1 stack of "Starlight" adds 3 starlight projectiles when using a Kibo Special Skill. After using the Kibo Special Skill, removes all "Starlight".

> Gains 1 stack of "Starlight" every 20s, up to 2 stacks. Each 1 stack of "Starlight" adds 3 starlight projectiles when using a Kibo Special Skill. After using the Kibo Special Skill, removes all "Starlight".

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

[other Kibo with this trait](../traits/Starlight.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Focused I](../factors/Focused_I.md) (`532053`)
- Innate factor pool: [Focused II](../factors/Focused_II.md) (`532054`)
- Innate factor pool: [Focused III](../factors/Focused_III.md) (`532055`)
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
