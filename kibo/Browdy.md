# Browdy

JP ブラウディ · id `500208` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

> Browdy have a pair of enormous, beautiful horns, both sharp and sturdy. Their bodies are made up of layers of plant tissue with brightly colored patterns. Those layers form a protective shield as the Kibo moves.

[← index](../README.md) · [Kibo Arena version](../arena/Browdy.md)

## Special Skill

### Forest Cage — Special Skill

id `50020801` · JP 森の檻 · internal 森野囚笼 · element Wood Attribute

Attacks enemies for Wood DMG and inflicts "Bind". Also increases Wood allies' ATK and grants all allies 1 Wood Mark. "Bind": The target cannot move.

> Summons a thicket. Its thorny vines hit enemies 2 times, each dealing {0} of ATK as Wood DMG, and inflict "Bind" for 5s. Increases Wood allies' ATK by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}, for 8s. Grants all allies 1 Wood Mark. "Bind": The target cannot move.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 59% | 0.9% | 0.1% | 4.5% |
| 2 | 70.7% | 0.9% | 0.2% | 5.4% |
| 3 | 88.4% | 0.9% | 0.2% | 6.8% |
| 4 | 106.1% | 0.9% | 0.3% | 8.1% |
| 5 | 117.9% | 0.9% | 0.3% | 9% |

**Cooldown in battle:** 18 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500208001` **Damage** — 【正式】宠物 松野鹿 森境束缚 伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*5900)/10000` | `1#5900\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*7070)/10000` | `1#7070\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*8840)/10000` | `1#8840\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*10610)/10000` | `1#10610\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*11790)/10000` | `1#11790\|2#0\|7#10000` |

- `500208004` **ChangeProperty** — 松野鹿专属-木属性友军攻击力上升 (持续8s) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 2075 `F_MIN(B,(source.ATK[4]*A)/10000+H)/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `F_MIN(450,(source.ATK[4]*1385)/10000+90)/10000` | `1#1385\|2#450\|7#10000\|8#90` |
  | 2 | 8 s | `F_MIN(540,(source.ATK[4]*1731)/10000+90)/10000` | `1#1731\|2#540\|7#10000\|8#90` |
  | 3 | 8 s | `F_MIN(680,(source.ATK[4]*2269)/10000+90)/10000` | `1#2269\|2#680\|7#10000\|8#90` |
  | 4 | 8 s | `F_MIN(810,(source.ATK[4]*2769)/10000+90)/10000` | `1#2769\|2#810\|7#10000\|8#90` |
  | 5 | 8 s | `F_MIN(900,(source.ATK[4]*3115)/10000+90)/10000` | `1#3115\|2#900\|7#10000\|8#90` |

## Skills

### Homing Thorns — Skill

id `505082` · JP 荊の追跡 · internal 荆棘追踪 · element Wood Attribute

Fires 1 homing thorn that explodes on hit and raises spikes from the ground, dealing Wood DMG and inflicting "Laceration". "Laceration": Deals continuous Non-elemental DMG to the target.

> Follows up with 1 homing thorn. It explodes on hit, triggering Rock Pillar Thrust, dealing {0} of ATK as Wood DMG and inflicting "Laceration" for 30s. "Laceration": Every second, the target takes {1} of the source's ATK as Non-elemental DMG per 1 stack.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 2% | 0% |
| 2 | 62.9% | 2% | 0% |
| 3 | 78.7% | 2% | 0% |
| 4 | 94.4% | 2% | 0% |
| 5 | 104.9% | 2% | 0% |

**Cooldown in battle:** 10 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50508201` **Damage** — 【正式】根茎穿刺-伤害 (35%-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(5240*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5240\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(6290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6290\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(7870*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#7870\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(9440*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#9440\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(10490*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#10490\|2#0\|3#0\|7#10000` |

### Energy Shot — Skill

id `505131` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 3 Energy Shots that slowly home in on enemies and deal Wood DMG.

> Fires 3 Energy Shots that slowly home in on enemies, dealing {0} of ATK as Wood DMG per 1 shot.

| Lv | {0} |
|---|---|
| 1 | 21.9% |
| 2 | 26.2% |
| 3 | 32.8% |
| 4 | 39.3% |
| 5 | 43.7% |

**Cooldown in battle:** 4 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50513101` **Damage** — 【正式】能量球改-伤害 (12.5%-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(2190*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2190\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(2620*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2620\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(3280*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3280\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(3930*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3930\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(4370*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4370\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Browdy's Gore — Co-op Attack

id `50020804` · JP ブラウディの角突き · internal 松野顶角 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500208000` **Damage** — 【正式】宠物森境鹿合击技能（击破break）伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0\|7#10000` |

## World / fixed-slot skills

### 木-解密技能 — world skill: Attack

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-木 — world skill: Mining

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-木 — world skill: Swift Step

id `700207`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-木 — slot 506

id `700307`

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

id `50020803`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Forest Blessing — Trait

id `5101307` · JP 森の祝福 · internal 森林祝福

Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

> Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130702` **ChangeProperty** — 全队木属性单位增加7%超限会心，持续20秒。 · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 20 s | `700` | `1#700\|2#0` |

[other Kibo with this trait](../traits/Forest_Blessing.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
