# Draforg — Kibo Arena

JP ドラフォルグ · id `500765` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

[← Draforg](../kibo/Draforg.md) · [arena index](README.md)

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

## Draforg's Blaze — Arena Special Skill

id `50076510` · JP ドラフォルグの烈火 · internal 炽焰煌煌 · element Fire Attribute

Hits enemies repeatedly, dealing Fire DMG. Enhances this skill once "Ragefire" reaches the required amount. "Ragefire": Increases the target's Max HP.

> Breathes scorching dragonfire across the enemy's area, dealing up to 14.4% of this Kibo's Max HP as Fire DMG. "Ragefire" enhances this skill at the following stack thresholds: 60 stacks: Adds an effect. Dragonfire leaves embers along its path. After the sweep, they explode, dealing additional Fire DMG equal to 16% of this Kibo's Max HP to enemies in the area. 120 stacks: The additional effect deals Fire DMG that ignores DEF. 180 stacks: All DMG becomes Fire DMG that ignores DEF. "Ragefire": Increases the bearer's Max HP by 1.5% per 1 stack.

**Cooldown in the Kibo Arena:** 5.26 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500765076` **Damage** — 【擂台】喷射火焰伤害 (10%最大生命) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*720)/10000` | `1#720\|2#0` |

- `500765077` **Damage** — 【擂台】喷射火焰伤害（强化真伤） (真伤由于功能限制吃不到部分增伤，先用100%防御穿透的方式做真伤) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*720)/10000` | `1#720\|2#0` |

- `500765080` **Damage** — 【擂台】爆炸-伤害 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*1600)/10000` | `1#1600\|2#0` |

- `500765081` **Damage** — 【擂台】爆炸-伤害（强化真伤） (真伤由于功能限制吃不到部分增伤，先用100%防御穿透的方式做真伤) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*1600)/10000` | `1#1600\|2#0` |

## Trait — Arena Trait

id `51020765` · JP 特性 · internal 龙怒

Accumulates "Smoldering Ragefire" whenever it takes DMG. Using a Kibo Special Skill consumes all accumulated "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP.

> Gains 1 stack of "Smoldering Ragefire" each time it takes DMG. Using a Kibo Special Skill consumes all "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP by 1.5% per 1 stack.
