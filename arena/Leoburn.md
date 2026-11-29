# Leoburn — Kibo Arena

JP レオバーンド · id `500216` · element Fire Attribute · tier 5 · race Unique, Beast · role Attack

[← Leoburn](../kibo/Leoburn.md) · [arena index](README.md)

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

## Explosive Claws — Arena Special Skill

id `50021605` · JP 爆破の爪 · internal 爆破爪 · element Fire Attribute

Attacks enemies for Fire DMG.

> Strikes forward with sharp claws, dealing up to 676% of ATK as Fire DMG to enemies.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500216012` **Damage** — 【擂台】烈豹-专属1-爆破爪小伤害 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*8131)/10000` | `1#8131\|2#0\|7#10000` |

- `500216013` **Damage** — 【擂台】烈豹-专属1-爆破爪小伤害-大音效 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*67600)/10000` | `1#67600\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020216` · JP 特性 · internal 烈焰爪

Increases this Kibo's ATK and reduces this Kibo's DEF. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> Increases own ATK by 20% and reduces own DEF by 10%. While off-field, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510202161` **ChangeProperty** — 【擂台】烈豹-攻击力提升 (攻击力上升30%) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000/10000` | `1#2000\|2#0\|7#10000` |

- `510202162` **ChangeProperty** — 【擂台】烈豹-防御力下降 (防御力下降10%。) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0\|7#10000` |
