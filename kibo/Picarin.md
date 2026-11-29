# Picarin

JP ピカリン · id `500365` · element Light · tier 3 · race Fantasy, Spirit · role Healing

> Picarin is born in dense forests and can absorb and emit light with its tail. That glow is its most striking feature. Timid and shy, it startles at the slightest noise. It often hides among leaves or blades of grass to enjoy a little peace undisturbed.

[← index](../README.md) · [Kibo Arena version](../arena/Picarin.md)

## Special Skill

### Picarin's Dance — Special Skill

id `50036503` · JP ピカリンの舞 · internal 萤萤之舞 · element Light

Shields and heals all allies, and grants them 1 Light Mark.

> Grants all allies a shield equal to {0} of this Kibo's Max HP for 10s. Then dances for 4s, healing all allies for {1} of this Kibo's Max HP every 1s. When the dance ends, heals an additional {2} of this Kibo's Max HP. Grants all allies 1 Light Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5% | 0.3% | 0.6% |
| 2 | 5% | 0.4% | 0.7% |
| 3 | 5% | 0.5% | 0.8% |
| 4 | 5% | 0.6% | 1% |
| 5 | 5% | 0.7% | 1.1% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500365001` | Damage | 专属1-恢复 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#30\|2#0\|7#10000` | `1#40\|2#0\|7#10000` | `1#50\|2#0\|7#10000` | `1#60\|2#0\|7#10000` | `1#70\|2#0\|7#10000` |
| `500365002` | Damage | 专属1-最终恢复 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#60\|2#0\|7#10000` | `1#70\|2#0\|7#10000` | `1#80\|2#0\|7#10000` | `1#100\|2#0\|7#10000` | `1#110\|2#0\|7#10000` |
| `500365003` | Shield | 【正式】护盾 | n/a | combineType Cover, elementType ShieldElement | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` | `1#500\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Homing Light Orb — Skill

id `508028` · JP 追尾光体 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Gathers light and fires 3 homing light orbs at enemies, dealing {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50802801` | Damage |  【正式】- 宠物伤害 -光球 | n/a | combineType Cover, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50812301` | Damage | 【正式版】浮游炮 - 光矛 - L1 | n/a | combineType Cover, elementType DamageElement | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Picarin's Attack — Co-op Attack

id `50036501` · JP ピカリンの攻撃 · internal 萤萤击 · element Light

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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500365000` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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

id `50036502`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Healing Glimmer — Trait

id `5101403` · JP 癒しの微光 · internal 治愈微光

After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

> After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510140302` | Damage | 恢复全队20%自身攻击力的生命值 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2700\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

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
