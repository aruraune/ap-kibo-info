# Kinoka — Kibo Arena

JP キノカ · id `500207` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

[← Kinoka](../kibo/Kinoka.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Power of the Forest — Arena Special Skill

id `50020705` · JP 森林の力 · internal 林木之力 · element Wood Attribute

Attacks enemies, dealing Wood DMG and inflicting "Bind". "Bind": The target cannot move.

> Summons a patch of grass and extends vines, dealing Wood DMG equal to 331% of ATK and inflicting "Bind" on enemies for 5s. "Bind": The target cannot move.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500207005` **Damage** — 【擂台】宠物 棕木鹿 森境束缚 伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*33100)/10000` | `1#33100\|2#0\|7#10000` |

- `500209009` **Control** — 【擂台】宠物 森境鹿 森境束缚 控制效果 (5s) · combineType Cover, elementType ControlElement
  - duration ms: formula 11 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | 5 s |  | `1#5000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020209` · JP 特性 · internal 鹿茸生长

Using a Special Skill shields and heals allied Kibo on the field and grants them a buff that restores their Energy every second while off-field. The buff stacks. Continuously restores this Kibo's Energy while off-field.

> Using a Kibo Special Skill shields allied Kibo on the field for 5% of this Kibo's Max HP and restores 0.5% of each target's Max HP every second for 10s. Also grants those allies 1 stack of a buff that restores 10 Energy to them every second while off-field. Max 3 stacks. While off-field, restores 25 Energy to self every second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510202092` **Damage** — 【擂台】森境鹿-恢复 (回复1%最大生命值) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*50)/10000` | `1#50\|2#0\|7#10000` |

- `510202093` **Shield** — 【擂台】森境鹿-特性-大招触发护盾 (5%最大生命值) · combineType Coexist, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(self.MAXHP[0]*500)/10000` | `1#500\|2#10000\|7#10000` |

- `510202095` **ChangeProperty** — 【擂台】森境鹿-提升后台回能 · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `10` | `1#10\|2#0\|7#10000` |
