# Seaclid

JP シークリッド · id `500359` · element Fire Attribute · tier 0 · race Special Lifeforms · role 

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md) · [Kibo Arena version](../arena/Seaclid.md)

## Special Skill

### 阿比-大招 — Special Skill

id `50026401` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 24 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Ranged Knockback*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500264004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Knockback*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500264006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Ranged Knockback*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500264018` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Water Dragon Torrent - Damage - Knockback*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500264019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

  </details>

## Skills

### Bubble Attack — Skill

id `502007` · JP バブルアタック · internal 泡泡攻击 · element Water Attribute

Fires a bubble at the target, dealing Water DMG.

> Fires 3 bubbles at the target, dealing {0} of ATK as Water DMG per 1 bubble that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 175% | 0% | 0% |
| 2 | 210% | 0% | 0% |
| 3 | 262.5% | 0% | 0% |
| 4 | 315% | 0% | 0% |
| 5 | 350% | 0% | 0% |

**Cooldown in battle:** 8 s

### Water Shot Blast — Skill

id `502003` · JP 水弾ブラスト · internal 爆裂水球 · element Water Attribute

Fires a homing water orb at the target. It explodes on hit, dealing Water DMG to enemies in range.

> Fires a large homing Water Orb at the target. It explodes on hit, dealing {0} of ATK as Water DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87% | 0% | 0% |
| 2 | 104.4% | 0% | 0% |
| 3 | 130.5% | 0% | 0% |
| 4 | 156.6% | 0% | 0% |
| 5 | 174% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Water Attribute) - Damage — 160% - Water Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of ATK[0] of self |
  | 2 | none | 160% of ATK[0] of self |
  | 3 | none | 160% of ATK[0] of self |
  | 4 | none | 160% of ATK[0] of self |
  | 5 | none | 160% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `502002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#16000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#16000\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### 阿比-合击技能 — Co-op Attack

id `50026403` · element Water Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 5 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Pet] Spirit Dragon - Combo Skill (Break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500264015` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|2#0\|7#10000`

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

### 阿比-大招瞬移 — helper (blink)

id `50026402`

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
