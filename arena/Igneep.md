# Igneep — Kibo Arena

JP イグニープ · id `500038` · element Fire Attribute · tier 4 · race Unique, Beast · role Attack

[← Igneep](../kibo/Igneep.md) · [arena index](README.md)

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

## Blazing Stomp — Arena Special Skill

id `50003805` · JP 火焔の踏破 · internal 火焰踏击 · element Fire Attribute

Attacks enemies and triggers an explosion, dealing Fire DMG.

> Stomps on enemies and triggers an explosion, dealing up to 590% of ATK as Fire DMG.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500038010` **Damage** — 【擂台】尾火羊-专属1-火焰踏击第一段 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*28000)/10000` | `1#28000\|2#0\|7#10000` |

- `500038011` **Damage** — 【擂台】尾火羊-专属1-火焰踏击第二段击飞 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*31000)/10000` | `1#31000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020039` · JP 特性 · internal 燃角

Increases this Kibo's ATK and CRIT Rate and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Increases own ATK by 10% and CRIT Rate by 5%, and reduces own Max HP by 10%. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200391` **ChangeProperty** — 【擂台】炎灼角羊-生命值下降20% · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0\|7#10000` |

- `510200392` **ChangeProperty** — 【擂台】炎灼角羊-攻击力提升30% · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `510200393` **ChangeProperty** — 【擂台】炎灼角羊-暴击率上升 (13%。) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0\|7#10000` |
