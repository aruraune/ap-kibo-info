# Fiar

JP フィアール · id `500366` · element Light · tier 3 · race Fantasy, Spirit · role Healing

> Fiar is Picarin's grown form. After a youth spent exploring the forest, it has become more outgoing and no longer hides its curiosity. When it spots a visitor, it approaches in a friendly manner and circles them with interest. It watches them closely, using its little light and its dance to show that it means well.

[← index](../README.md) · [Kibo Arena version](../arena/Fiar.md)

## Special Skill

### Fiar's Dance — Special Skill

id `50036603` · JP フィアールの舞 · internal 闪萤之舞 · element Light

Shields and heals all allies, and grants them 1 Light Mark.

> Grants all allies a shield equal to {0} of this Kibo's Max HP for 10s. Then dances for 4s, healing all allies for {1} of this Kibo's Max HP every 1s. When the dance ends, heals an additional {2} of this Kibo's Max HP. Grants all allies 1 Light Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5% | 0.3% | 0.5% |
| 2 | 5% | 0.4% | 0.6% |
| 3 | 5% | 0.5% | 0.8% |
| 4 | 5% | 0.6% | 0.9% |
| 5 | 5% | 0.6% | 1.1% |

**Cooldown in battle:** 24 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Recovery — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.3% of MAXHP[0] of self |
  | 2 | none | 0.4% of MAXHP[0] of self |
  | 3 | none | 0.5% of MAXHP[0] of self |
  | 4 | none | 0.6% of MAXHP[0] of self |
  | 5 | none | 0.6% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500366001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#30\|2#0\|7#10000`

  Lv2: valueParam `1#40\|2#0\|7#10000`

  Lv3: valueParam `1#50\|2#0\|7#10000`

  Lv4: valueParam `1#60\|2#0\|7#10000`

  Lv5: valueParam `1#60\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Final Recovery — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.5% of MAXHP[0] of self |
  | 2 | none | 0.6% of MAXHP[0] of self |
  | 3 | none | 0.8% of MAXHP[0] of self |
  | 4 | none | 0.9% of MAXHP[0] of self |
  | 5 | none | 1.1% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500366002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#50\|2#0\|7#10000`

  Lv2: valueParam `1#60\|2#0\|7#10000`

  Lv3: valueParam `1#80\|2#0\|7#10000`

  Lv4: valueParam `1#90\|2#0\|7#10000`

  Lv5: valueParam `1#110\|2#0\|7#10000`

  </details>

- **Shield** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Shield*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 5% of MAXHP[0] of self |
  | 2 | 10 s | 5% of MAXHP[0] of self |
  | 3 | 10 s | 5% of MAXHP[0] of self |
  | 4 | 10 s | 5% of MAXHP[0] of self |
  | 5 | 10 s | 5% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500366003` (ConfigTShieldElementParams) · combineType Cover, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#500\|2#10000\|7#10000`

  Lv2: valueParam `1#500\|2#10000\|7#10000`

  Lv3: valueParam `1#500\|2#10000\|7#10000`

  Lv4: valueParam `1#500\|2#10000\|7#10000`

  Lv5: valueParam `1#500\|2#10000\|7#10000`

  </details>

## Skills

### Charged Radiant Star — Skill

id `508029` · JP チャージ耀星 · internal 蓄能耀星 · element Light

Fires a homing radiant star at enemies, dealing Light DMG. After every 6 uses of this skill, the next cast turns the radiant star into a focal point that fires a beam at enemies, dealing Light DMG.

> Condenses radiance and fires 4 homing stars, dealing up to {0} of ATK as Light DMG per 1 star that hits an enemy. After every 6 uses, on the next use the stars become a radiant focus that locks on and fires 10 beams. Each 1 beam that hits an enemy deals {1} of ATK as Light DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 13.1% | 13.1% | 0% |
| 2 | 15.7% | 15.7% | 0% |
| 3 | 19.7% | 19.7% | 0% |
| 4 | 23.6% | 23.6% | 0% |
| 5 | 26.2% | 26.2% | 0% |

**Cooldown in battle:** 1 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] - Kibo damage - light orb*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of ATK[0] of self |
  | 2 | none | 15.7% of ATK[0] of self |
  | 3 | none | 19.7% of ATK[0] of self |
  | 4 | none | 23.6% of ATK[0] of self |
  | 5 | none | 26.2% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50802901` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final Version] - Piercing Laser - laser hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of ATK[0] of self |
  | 2 | none | 15.7% of ATK[0] of self |
  | 3 | none | 19.7% of ATK[0] of self |
  | 4 | none | 23.6% of ATK[0] of self |
  | 5 | none | 26.2% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50802902` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

  </details>

### Falling Light Spear — Skill

id `508123` · JP 光槍の墜撃 · internal 光矛坠击 · element Light

Summons spears of light above enemies, dealing Light DMG.

> Gathers light and summons 1 spear of light above the target location, dealing {0} of ATK as Light DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Floating Cannon - Light Spear - L1*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of ATK[0] of self |
  | 2 | none | 26.2% of ATK[0] of self |
  | 3 | none | 32.8% of ATK[0] of self |
  | 4 | none | 39.3% of ATK[0] of self |
  | 5 | none | 43.7% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `50812301` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Fiar's Attack — Co-op Attack

id `50036601` · JP フィアールの攻撃 · internal 闪萤击 · element Light

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of ATK[0] of self |
  | 2 | none | 351.6% of ATK[0] of self |
  | 3 | none | 452% of ATK[0] of self |
  | 4 | none | 552.5% of ATK[0] of self |
  | 5 | none | 652.9% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500366000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

id `50036602`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Healing Glimmer — Trait

id `5101403` · JP 癒しの微光 · internal 治愈微光

After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

> After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Restore HP to all allies equal to 20% of own Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 27% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `510140302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2700\|2#0`

  </details>

[other Kibo with this trait](../traits/Healing_Glimmer.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Caring I](../factors/Caring_I.md) (`532086`)
- Innate factor pool: [Caring II](../factors/Caring_II.md) (`532087`)
- Innate factor pool: [Caring III](../factors/Caring_III.md) (`532088`)
- Innate factor pool: [Altruistic I](../factors/Altruistic_I.md) (`532101`)
- Innate factor pool: [Altruistic II](../factors/Altruistic_II.md) (`532102`)
- Innate factor pool: [Altruistic III](../factors/Altruistic_III.md) (`532103`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
