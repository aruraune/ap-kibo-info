# Scarleck — Kibo Arena

JP スカーレック · id `500158` · element Fire Attribute · tier 3 · race Unique, Feather · role Attack

[← Scarleck](../kibo/Scarleck.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Tornado of Crimson Blaze — Arena Special Skill

id `50015810` · JP 紅蓮の竜巻 · internal 烈火龙卷 · element Fire Attribute

Attacks enemies for Fire DMG.

> Creates a fire tornado and moves forward with it, dealing up to 589% of ATK as Fire DMG to enemies.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500158014` **Damage** — 【擂台】火烈鹰-专属2-烈火龙卷突进伤害 (228%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*26300)/10000` | `1#26300\|2#0\|7#10000` |

- `500158015` **Damage** — 【擂台】火烈鹰-专属2-烈火龙卷龙卷风伤害 (40%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*32600)/10000` | `1#32600\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020158` · JP 特性 · internal 燃喙

Increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Increases own ATK by 20%. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510201581` **ChangeProperty** — 【擂台】火烈鹰-加攻 (上场10秒内，攻击力上升27%。) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000/10000` | `1#2000\|2#0\|7#10000` |
