# Hellmask

JP 獄鬼面 · id `500321` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role One Hit

> Hellmask is cantankerous and hates being approached. It attacks intruders in its territory without hesitation. Its huge, eerie frame is imposing and full of explosive power. Some of its Will-o'-the-Wisps have turned into arms, and the chains entwined around it seem to bind a part of its raging emotions.

[← index](../README.md) · [Kibo Arena version](../arena/Hellmask.md)

## Special Skill

### Hellfire Flash — Special Skill

id `50032101` · JP 獄炎一閃 · internal 狱火一闪 · element Dark

Attacks nearby enemies, dealing Dark DMG and increasing Dark Break Efficiency against them.

> Releases a burst of energy around self and slashes enemies for up to {0} of ATK as Dark DMG. Then detonates nearby flames for up to {1} of ATK as Dark DMG. Inflicts "Dark Break Efficiency Up (M)" on enemies hit, increasing Dark Break Efficiency Taken by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 732% | 1098.1% | 25% |
| 2 | 878.4% | 1317.7% | 25% |
| 3 | 1098% | 1647.1% | 25% |
| 4 | 1317.8% | 1976.9% | 25% |
| 5 | 1464.2% | 2196.5% | 25% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500321001` | Damage | 【正式】狱鬼面 火圈  伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12200\|2#0` | `1#14640\|2#0` | `1#18300\|2#0` | `1#21960\|2#0` | `1#24400\|2#0` |
| `500321002` | Damage | 【正式】狱鬼面 挥砍伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18300\|2#0` | `1#21960\|2#0` | `1#27450\|2#0` | `1#32950\|2#0` | `1#36610\|2#0` |
| `500321004` | Damage | 【正式】狱鬼面 最后收尾挥砍伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18300\|2#0` | `1#21960\|2#0` | `1#27450\|2#0` | `1#32950\|2#0` | `1#36610\|2#0` |
| `500321005` | Damage | 【正式】狱鬼面 最后收尾挥砍追加多段 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18300\|2#0` | `1#21960\|2#0` | `1#27450\|2#0` | `1#32950\|2#0` | `1#36610\|2#0` |
| `500321007` | Damage | 【正式】狱鬼面 最后收尾挥砍追加多段击飞 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#36610\|2#0` | `1#43930\|2#0` | `1#54910\|2#0` | `1#65890\|2#0` | `1#73210\|2#0` |
| `500321010` | ChangeProperty | 【正式】暗属性架势被破坏效率提高3【20%】 | 16 s | maxCount 9999, combineType Cover, combineNumber 1, attributeID WDM_DARK, calculateType Extra, elementType ChangePropertyElement | `1#2500\|2#0` | `1#2500\|2#0` | `1#2500\|2#0` | `1#2500\|2#0` | `1#2500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Ghostfire Explosion — Skill

id `509019` · JP 幽火爆発 · internal 鬼火爆裂 · element Dark

Detonates dark ghostfire around itself, dealing Dark DMG to enemies. Then fires a barrage of ghostfire orbs for Dark DMG and inflicts "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Detonates dark Ghostfire around itself, dealing {0} of ATK as Dark DMG to enemies in the area. Then fires a barrage of Ghostfire Orbs at enemies. On hit, they deal {1} of ATK as Dark DMG per 1 orb and inflict "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {2} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {3} of the inflicter's ATK as Dark DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 8.5% | 3.6% | 3.6% | 12.8% |
| 2 | 10.2% | 4.3% | 4.3% | 15.3% |
| 3 | 12.8% | 5.3% | 5.3% | 19.2% |
| 4 | 15.3% | 6.4% | 6.4% | 23% |
| 5 | 17% | 7.1% | 7.1% | 25.6% |

**Cooldown in battle:** 16 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50901902` | Damage | 【正式】百鬼夜行-子弹伤害 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#360\|2#0\|3#0\|7#10000` | `1#430\|2#0\|3#0\|7#10000` | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` |
| `509001901` | Damage | 【正式】百鬼夜行-爆炸伤害 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#850\|2#0\|3#0\|7#10000` | `1#1020\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` |
| `509002158` | Damage | 诅咒-(宠物)百鬼夜行-伤害 终结伤害 (施法者的20%攻击力) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1280\|2#0\|3#0\|7#10000` | `1#1530\|2#0\|3#0\|7#10000` | `1#1920\|2#0\|3#0\|7#10000` | `1#2300\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` |
| `509002159` | Damage | 诅咒-(宠物)百鬼夜行-伤害 每跳伤害 (施法者的10%攻击力) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#360\|2#0\|3#0\|7#10000` | `1#430\|2#0\|3#0\|7#10000` | `1#530\|2#0\|3#0\|7#10000` | `1#640\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Dark Bouncer — Skill

id `509096` · JP ダークバウンサー · element Dark

Charges briefly and fires 1 Dark Bouncer forward, dealing Dark DMG to enemies hit.

> Charges briefly, then fires 1 Dark Bouncer ahead. It bounces after landing and deals {0} of ATK as Dark DMG each time it hits an enemy.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | % | 0% |
| 2 | 62.9% | % | 0% |
| 3 | 78.7% | % | 0% |
| 4 | 94.4% | % | 0% |
| 5 | 104.9% | % | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50909601` | Damage | 【正式】浮游炮-暗属性弹跳子弹-伤害 (17%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### The Claw of the Hellmask — Co-op Attack

id `50032103` · JP 獄鬼面の爪 · internal 狱鬼爪 · element Dark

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500321006` | Damage | 【正式】宠物狱鬼面合击技能（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

### 火-解密技能 — slot 507

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡-沟通-火 — slot 508

id `700101`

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

id `50032102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Darkflame Erosion — Trait

id `5101609` · JP 闇炎の侵蝕 · internal 暗焰侵蚀

Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

> Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510160902` | ChangeProperty | 攻击增加1%，叠加10层 | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#50\|2#0` |
| `510160903` | ChangeProperty | 暗抗降低1%，叠加10层 | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-40\|2#0` |
| `510160904` | ChangeProperty | 火抗降低1%，叠加10层 | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-40\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Darkflame_Erosion.md)

### Ghost Blade — Trait

id `5101616` · JP 幽剣 · internal 幽剑

Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

> Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510161602` | ChangeProperty | 幽剑 (每有1个印记，自身暴伤提高10%) | -0.001 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#220` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Ghost_Blade.md)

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
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
