# Broken-Fang King-Raga

JP 断牙キングラーガ · id `500613` · element Lightning, Earth · tier 0 · race Unique, Beast · role 

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md) · [Kibo Arena version](../arena/Broken-Fang_King-Raga.md)

## Special Skill

### Boar King's Rush — Special Skill

id `50023101` · JP 猪王の猛進撃 · internal 霸主奔袭 · element Lightning

Keeps charging forward and attacking enemies, dealing Lightning DMG. Also increases Lightning DMG dealt by all allies.

> Fires 1 lightning strike ahead, dealing {0} of ATK as Lightning DMG. Then charges forward wreathed in lightning, dealing up to {1} of ATK as Lightning DMG. Also increases Lightning DMG dealt by all allies by {2} for 16s. The increase rises by {3} per 100 of this Kibo's base EX Power, up to {4}.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 232% | 1160% | 2.1% | 0.6% | 10.5% |
| 2 | 278.3% | 1391.5% | 2.1% | 0.7% | 12.6% |
| 3 | 347.9% | 1739.5% | 2.1% | 0.9% | 15.8% |
| 4 | 417.5% | 2087.5% | 2.1% | 1.1% | 18.9% |
| 5 | 463.9% | 2319.5% | 2.1% | 1.3% | 21% |

**Cooldown in battle:** 18 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 500231001 — Exclusive*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 232% of current ATK of self |
  | 2 | none | 278.3% of current ATK of self |
  | 3 | none | 347.9% of current ATK of self |
  | 4 | none | 417.5% of current ATK of self |
  | 5 | none | 463.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `500231001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#23200\|2#0\|7#10000`

  Lv2: valueParam `1#27830\|2#0\|7#10000`

  Lv3: valueParam `1#34790\|2#0\|7#10000`

  Lv4: valueParam `1#41750\|2#0\|7#10000`

  Lv5: valueParam `1#46390\|2#0\|7#10000`

  </details>

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive 1-Lightning damage increased (Overlimit)*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(1050, 210 + 56% of base MASTERY of source) |
  | 2 | 16 s | min(1260, 210 + 70% of base MASTERY of source) |
  | 3 | 16 s | min(1580, 210 + 91.33% of base MASTERY of source) |
  | 4 | 16 s | min(1890, 210 + 112% of base MASTERY of source) |
  | 5 | 16 s | min(2100, 210 + 126% of base MASTERY of source) |

  <details><summary>raw data</summary>

  element `500231012` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#5600\|2#1050\|7#10000\|8#210`

  Lv2: valueParam `1#7000\|2#1260\|7#10000\|8#210`

  Lv3: valueParam `1#9133\|2#1580\|7#10000\|8#210`

  Lv4: valueParam `1#11200\|2#1890\|7#10000\|8#210`

  Lv5: valueParam `1#12600\|2#2100\|7#10000\|8#210`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (very strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600019` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

### Raging Thunder Strike — Skill

id `507002` · JP 怒雷の閃撃 · internal 惊雷闪击 · element Lightning

Charges forward, dealing Lightning DMG to enemies in the area.

> Charges forward, dealing {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Thunder Flash Strike - Damage — 35% - Lightning Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK of self |
  | 2 | none | 47.2% of current ATK of self |
  | 3 | none | 59% of current ATK of self |
  | 4 | none | 70.8% of current ATK of self |
  | 5 | none | 78.7% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701380` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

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

### Lightning Strike — Skill

id `507003` · JP 落雷 · element Lightning

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Falling Thunder - damage — 35% - Lightning Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 43.7% of current ATK of self |
  | 2 | none | 52.4% of current ATK of self |
  | 3 | none | 65.6% of current ATK of self |
  | 4 | none | 78.7% of current ATK of self |
  | 5 | none | 87.4% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701381` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4370\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#6560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#8740\|2#0\|3#0\|7#10000`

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Falling Thunder - damage — 35% - Lightning Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 43.7% of current ATK of self |
  | 2 | none | 52.4% of current ATK of self |
  | 3 | none | 65.6% of current ATK of self |
  | 4 | none | 78.7% of current ATK of self |
  | 5 | none | 87.4% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701400` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4370\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#6560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#8740\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Raga's Tusk — Co-op Attack

id `50023104` · JP ラーガの牙 · internal 铁鬃獠牙 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams the enemy, dealing {0} of ATK as Lightning DMG and heavy damage to its Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 500231002*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK of self |
  | 2 | none | 351.6% of current ATK of self |
  | 3 | none | 452% of current ATK of self |
  | 4 | none | 552.5% of current ATK of self |
  | 5 | none | 652.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `500231002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Hit flash white — Character universal Lv1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500231003` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Mounted Skill

### Sprint Crash — slot 770

id `50061301` · JP スプリントクラッシュ · internal 酷跑-撞 · element Earth

**Cooldown in battle:** 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Speed Run - Arch - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of current Max HP of target |

  <details><summary>raw data</summary>

  element `500613000` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Speed Run - Arch - Freeze Frame*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500613002` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## World / fixed-slot skills

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

id `700305`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Earth attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `500045009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-地 — slot 508

id `700104`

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

id `50023103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### 520038 — Trait

id `520038`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/520038.md)

### 520078 — Trait

id `520078`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/520078.md)
