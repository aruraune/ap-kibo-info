# Magmalos

JP マグマロス · id `500085` · element Fire Attribute, Earth · tier 4 · race Unique, Beast · role Support

> Magmalos can't see very well, so it often bumps its head on rocks. It's always the rock that cracks. If a person or a Kibo throws a stone to tease it, the stone will bounce off the shell and hit them in the face. That's how hard the shell is.

[← index](../README.md) · [Kibo Arena version](../arena/Magmalos.md)

## Special Skill

### Scorching Meteor — Special Skill

id `50008503` · JP 灼熱の隕星 · internal 炽火陨星 · element Fire Attribute

Attacks enemies and sets the area ablaze, dealing Fire DMG. Also increases all allies' DEF.

> Curls into a ball and rolls into enemies, dealing {0} of ATK as Fire DMG 3 times. Increases all allies' DEF by {1}, plus {2} for every 100 base DEF this Kibo has, up to {3}, for 16s. Then sets the area ablaze, dealing {4} of ATK as Fire DMG to enemies every 1s for 10s.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 139.4% | 3.6% | 1.8% | 18% | 69.7% |
| 2 | 167.3% | 3.6% | 2.3% | 21.6% | 83.6% |
| 3 | 209.1% | 3.6% | 2.9% | 27% | 104.5% |
| 4 | 250.9% | 3.6% | 3.6% | 32.4% | 125.4% |
| 5 | 278.8% | 3.6% | 4.1% | 36% | 139.4% |

**Cooldown in battle:** 18 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500085031` **Damage** — 专属2滚球陨星-爆炸伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*13940)/10000` | `1#13940\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*16730)/10000` | `1#16730\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*20910)/10000` | `1#20910\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*25090)/10000` | `1#25090\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*27880)/10000` | `1#27880\|2#0\|7#10000` |

- `500085033` **Damage** — 专属2滚球陨星-燃烧伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*6970)/10000` | `1#6970\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*8360)/10000` | `1#8360\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*10450)/10000` | `1#10450\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*12540)/10000` | `1#12540\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*13940)/10000` | `1#13940\|2#0\|7#10000` |

- `500085050` **ChangeProperty** — 【正式】增加全队防御 · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 2072 `F_MIN(B,(source.DEF[4]*A)/10000+H)/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `F_MIN(1800,(source.DEF[4]*18000)/10000+360)/10000` | `1#18000\|2#1800\|7#10000\|8#360` |
  | 2 | 16 s | `F_MIN(2160,(source.DEF[4]*22500)/10000+360)/10000` | `1#22500\|2#2160\|7#10000\|8#360` |
  | 3 | 16 s | `F_MIN(2700,(source.DEF[4]*29250)/10000+360)/10000` | `1#29250\|2#2700\|7#10000\|8#360` |
  | 4 | 16 s | `F_MIN(3240,(source.DEF[4]*36000)/10000+360)/10000` | `1#36000\|2#3240\|7#10000\|8#360` |
  | 5 | 16 s | `F_MIN(3600,(source.DEF[4]*40500)/10000+360)/10000` | `1#40500\|2#3600\|7#10000\|8#360` |

## Skills

### Flame Pillar Collapse — Skill

id `501023` · JP 火柱崩壊 · internal 裂解火柱 · element Fire Attribute

Raises 1 Flame Pillar at the target location, then spreads more Flame Pillars outward, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG. Then spreads 4 Flame Pillars around it, dealing {1} of ATK as Fire DMG per 1 pillar.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 17% | 17.1% |
| 2 | 20.5% | 20.5% |
| 3 | 25.6% | 25.6% |
| 4 | 30.7% | 30.7% |
| 5 | 34.1% | 34.1% |

**Cooldown in battle:** 17 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50102301` **Damage** — 【正式】扩散火柱火柱中心爆发-伤害 (35%-火属性) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*1700)/10000` | `1#1700\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*2050)/10000` | `1#2050\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*2560)/10000` | `1#2560\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*3070)/10000` | `1#3070\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*3410)/10000` | `1#3410\|2#0\|3#0\|7#10000` |

- `50102302` **Damage** — 【正式】扩散火柱-小火球碰撞伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*1070)/10000` | `1#1070\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*1280)/10000` | `1#1280\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*1600)/10000` | `1#1600\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*1920)/10000` | `1#1920\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*2130)/10000` | `1#2130\|2#0\|3#0\|7#10000` |

- `50102303` **Damage** — 【正式】扩散火柱-落地溅射伤害 (70%-火属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*640)/10000` | `1#640\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*770)/10000` | `1#770\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*960)/10000` | `1#960\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*1150)/10000` | `1#1150\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*1280)/10000` | `1#1280\|2#0\|3#0\|7#10000` |

### Multi Rock Pillar — Skill

id `506032` · JP 多重岩柱 · internal 多重地刺 · element Earth

Uses Rock Pillar Thrust 3 times in succession, dealing Earth DMG to enemies in range.

> Unleashes Rock Pillar Thrust under enemies 3 times in succession, each dealing {0} of ATK as Earth DMG to enemies in range per 1 thrust.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50603201` **Damage** — 【正式】地刺L2-伤害 (35%-地属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(1750*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1750\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(2100*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2100\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(2620*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2620\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(3150*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3150\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(3500*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3500\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Magmalos's Ram — Co-op Attack

id `50008504` · JP マグマロスの体当たり · internal 熔岩撞击 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500085041` **Damage** — 合击伤害 · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Spinning Flame Ring — Mounted Skill

id `50008505` · JP 炎輪の回転 · internal 坐骑功能 · element Fire Attribute

Dismounts when used. Charges up and rolls forward, dealing up to {0} of ATK as Fire DMG to enemies.

> Dismounts when used. Charges up and rolls forward, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 977.4% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500085049` **Damage** — 【正式】熔岩犰坐骑技能 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*32580)/10000` | `1#32580\|2#0\|7#10000` |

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

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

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

id `50008501`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Burning Shell — Trait

id `5101102` · JP 燃える外殻 · internal 燃火外壳

Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

> Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510110202` **ChangeProperty** — 防御力增加30% · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1800/10000` | `1#1800\|2#0` |

[other Kibo with this trait](../traits/Burning_Shell.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cooperative I](../factors/Cooperative_I.md) (`532074`)
- Innate factor pool: [Cooperative II](../factors/Cooperative_II.md) (`532075`)
- Innate factor pool: [Cooperative III](../factors/Cooperative_III.md) (`532076`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Innate factor pool: [Cheerleader III](../factors/Cheerleader_III.md) (`532085`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
