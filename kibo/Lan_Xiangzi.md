# Lan Xiangzi

JP 蘭香子 · id `198003` · element Dark, Ice · tier 0 · race  · role  · not released

[← index](../README.md) · [Kibo Arena version](../arena/Lan_Xiangzi.md)

## Special Skill

### Bountiful Field — Special Skill

id `50053701` · JP 豊穣領域 · internal 丰收领域 · element Light

Creates a Bountiful Field that continuously heals all allies and increases their ATK and DEF.

> Creates a field of abundance for 7.5s. Every 0.5s, restores HP to allies in the field equal to {0} of this Kibo's Max HP. Increases their ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}. Also increases their DEF by {4}, plus {5} for every 1000 base Max HP, up to {6}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} | {6} |
|---|---|---|---|---|---|---|---|
| 1 | 0.5% | 1.5% | 0.2% | 7.5% | 3.6% | 0.4% | 18% |
| 2 | 0.6% | 1.5% | 0.2% | 9% | 3.6% | 0.5% | 21.6% |
| 3 | 0.8% | 1.5% | 0.3% | 11.3% | 3.6% | 0.7% | 27% |
| 4 | 1% | 1.5% | 0.3% | 13.5% | 3.6% | 0.8% | 32.4% |
| 5 | 1.1% | 1.5% | 0.4% | 15% | 3.6% | 0.9% | 36% |

**Cooldown in battle:** 24 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Goddess of Harvest] - Golden Domain*

  | Lv | duration |
  |---|---|
  | 1 | 7.6 s |
  | 2 | 7.6 s |
  | 3 | 7.6 s |
  | 4 | 7.6 s |
  | 5 | 7.6 s |

  <details><summary>raw data</summary>

  element `500537001` (ConfigTAreaElementParams) · combineType Cover, elementType Area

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

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - Domain BUFF - Kibo effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500537007` (ConfigTBuffElementParams) · combineType Block, combineNumber -1, elementType BuffElement

  </details>

- **Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - domain healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.5% of base Max HP of source |
  | 2 | none | 0.6% of base Max HP of source |
  | 3 | none | 0.8% of base Max HP of source |
  | 4 | none | 1% of base Max HP of source |
  | 5 | none | 1.1% of base Max HP of source |

  <details><summary>raw data</summary>

  element `500537002` (ConfigTDamageElementParams) · combineType Block, elementType DamageElement

  damage: formula 2053 `(source.MAXHP[4]*A)/10000+H`

  Lv1: valueParam `1#50\|2#0\|7#10000\|8#0`

  Lv2: valueParam `1#60\|2#0\|7#10000\|8#0`

  Lv3: valueParam `1#80\|2#0\|7#10000\|8#0`

  Lv4: valueParam `1#100\|2#0\|7#10000\|8#0`

  Lv5: valueParam `1#110\|2#0\|7#10000\|8#0`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - domain - attack increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(7.5, 1.5 + 0.000171 × base Max HP of source)% |
  | 2 | -1 (as stored) | min(9, 1.5 + 0.000214 × base Max HP of source)% |
  | 3 | -1 (as stored) | min(11.3, 1.5 + 0.00028 × base Max HP of source)% |
  | 4 | -1 (as stored) | min(13.5, 1.5 + 0.000343 × base Max HP of source)% |
  | 5 | -1 (as stored) | min(15, 1.5 + 0.000386 × base Max HP of source)% |

  <details><summary>raw data</summary>

  element `500537004` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#171\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#214\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#280\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#343\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#386\|2#1500\|7#10000\|8#150`

  </details>

- **DEF +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Goddess of Harvest - domain - defense increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(18, 3.6 + 0.000411 × base Max HP of source)% |
  | 2 | -1 (as stored) | min(21.6, 3.6 + 0.000514 × base Max HP of source)% |
  | 3 | -1 (as stored) | min(27, 3.6 + 0.000669 × base Max HP of source)% |
  | 4 | -1 (as stored) | min(32.4, 3.6 + 0.000823 × base Max HP of source)% |
  | 5 | -1 (as stored) | min(36, 3.6 + 0.000926 × base Max HP of source)% |

  <details><summary>raw data</summary>

  element `500537009` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2073 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#411\|2#1800\|7#10000\|8#360`

  Lv2: valueParam `1#514\|2#2160\|7#10000\|8#360`

  Lv3: valueParam `1#669\|2#2700\|7#10000\|8#360`

  Lv4: valueParam `1#823\|2#3240\|7#10000\|8#360`

  Lv5: valueParam `1#926\|2#3600\|7#10000\|8#360`

  </details>

## Skills

### Windblade Flurry — Skill

id `504005` · JP 風刃連撃 · internal 连续风刃 · element Wind

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 29.1% | 0% | 0% |
| 2 | 35% | 0% | 0% |
| 3 | 43.7% | 0% | 0% |
| 4 | 52.4% | 0% | 0% |
| 5 | 58.3% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Continuous Wind Blade - damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 29.1% of current ATK of self |
  | 2 | none | 35% of current ATK of self |
  | 3 | none | 43.7% of current ATK of self |
  | 4 | none | 52.4% of current ATK of self |
  | 5 | none | 58.3% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701306` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2910\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#4370\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5830\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

### Shadow Might — Skill

id `509002` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow Burst Formation - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK of self |
  | 2 | none | 62.9% of current ATK of self |
  | 3 | none | 78.7% of current ATK of self |
  | 4 | none | 94.4% of current ATK of self |
  | 5 | none | 104.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701354` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Power of Plenty — Co-op Attack

id `50053704` · JP 豊穣の力 · internal 丰收之力 · element Light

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

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK of self |
  | 2 | none | 351.6% of current ATK of self |
  | 3 | none | 452% of current ATK of self |
  | 4 | none | 552.5% of current ATK of self |
  | 5 | none | 652.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `500537000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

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

### 冰-解密技能 — slot 507

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-冰 — slot 508

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50053702` · element Light

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Gloom Aura — Trait

id `5101312` · JP 幽闇のオーラ · internal 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark Matter — After using a special skill, self and partner gain minor Dark damage boost.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510131202`
  - then applies element `510131202`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510131201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 1400 |

  <details><summary>raw data</summary>

  element `510131202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Gloom_Aura.md)
