# Camereus — Kibo Arena

JP カメレウス · id `500035` · element Wood Attribute · tier 2 · race Common · role Support

[← Camereus](../kibo/Camereus.md) · [arena index](README.md)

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

## Stalwart Protection — Arena Special Skill

id `500035105` · JP 厚い守護 · internal 厚实守护 · element Wood Attribute

Taunts nearby enemies and increases DEF of allied Kibo on the field. Also grants those Kibo a buff that restores their this Kibo's Energy every second while off-field.

> Taunts nearby enemies and increases the DEF of allied Kibo on the field by 30% for 6s. Also grants those allies 1 stack of a buff that restores 10 Energy to them every second while off-field. Max 3 stacks.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500035027` **Control** — 专属-嘲讽 (10s) · combineType Cover, elementType ControlElement
  - duration ms: formula 5 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | 6 s |  | `1#6000\|2#0\|7#10000` |

- `500035029` **ChangeProperty** — 6秒物理防御上升38% (叶冠驼专属1) · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 6 s | `3000/10000` | `1#3000\|2#0\|7#10000` |

- `500035034` **ChangeProperty** — 【擂台】叶冠驼-提升后台回能 · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `10` | `1#10\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020035` · JP 特性 · internal 叶甲

Increases nearby allies' ATK. Wood allies also gain Healing Received.

> Increases nearby allies' ATK by 10%. Wood allies also gain 15% Healing Received.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200352` **ChangeProperty** — 团结-加攻效果 (攻击力提升6%) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000/10000` | `1#1000\|2#0\|7#10000` |

- `510200354` **ChangeProperty** — 团结-加受治疗效果 (受治疗效果提升10%) · combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1500` | `1#1500\|2#0\|7#10000` |
