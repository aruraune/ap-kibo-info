# Reidos — Kibo Arena

JP レイドス · id `500751` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

[← Reidos](../kibo/Reidos.md) · [arena index](README.md)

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

## Forest Guardian's Bind — Arena Special Skill

id `50075105` · JP 森の守護者の拘束 · internal 森境束缚 · element Wood Attribute

Attacks enemies, dealing Wood DMG and inflicting "Bind". "Bind": The target cannot move.

> Summons a thicket. Its vines extend to deal Wood DMG equal to 460% of ATK to enemies and inflict "Bind" for 6s. "Bind": The target cannot move.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500751007` **Damage** — 【擂台】宠物 拉缇亚 森境束缚 伤害 (246%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*46000)/10000` | `1#46000\|2#0\|7#10000` |

- `500751008` **Control** — 【擂台】宠物 拉缇亚 森境束缚 控制效果 (6s) · combineType Cover, elementType ControlElement
  - duration ms: formula 11 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | 5 s |  | `1#5000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020751` · JP 特性 · internal 鹿茸生长

When using a Special Skill, grants shields to allied Kibo on the field and heals them. While off-field, continuously restores this Kibo's Energy.

> Using a Kibo Special Skill shields allied Kibo on the field for 5% of their respective Max HP and restores 0.5% of their respective Max HP every second for 10s. While off-field, restores 25 Energy to self every second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510207513` **Shield** — 【擂台】拉缇亚-特性护盾 (5%护盾) · combineType Coexist, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(target.MAXHP[0]*500)/10000` | `1#500\|2#10000\|7#10000` |

- `510207514` **Damage** — 【擂台】拉缇亚-特性恢复 (回复1%最大生命值) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*50)/10000` | `1#50\|2#0\|7#10000` |
