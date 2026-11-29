# Salamand — Kibo Arena

JP サラマンド · id `500058` · element Fire Attribute · tier 4 · race Unique, Feather · role Attack

[← Salamand](../kibo/Salamand.md) · [arena index](README.md)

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

## Flamefeather Arrow — Arena Special Skill

id `500058004` · JP 焔羽の鋭矢 · internal 焰翎利箭 · element Fire Attribute

Increases own Fire DMG dealt. Then fires a spread of flame feathers, dealing Fire DMG to enemies. After using the Special Skill, increases own Energy recovery rate. Can stack.

> Increases own Fire DMG by 20% for 8s. Then fires 7 flame feathers in a spread, dealing Fire DMG equal to 70% of ATK per 1 feather to enemies. After using a Kibo Special Skill, increases own Energy Recovery Efficiency by 20%. Max 3 stacks.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500058009` **Damage** — 焰翎龙-专属1-火羽利箭 (54%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*7000)/10000` | `1#7000\|2#0\|7#10000` |

- `500058011` **ChangeProperty** — 加回能效果 (回能效率提升40%) · combineType Overlying, combineNumber 3, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0\|7#10000` |

- `500058012` **ChangeProperty** — 火元素增伤提升2 (火元素伤害提升【18%】，持续8秒) · combineType Cover, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `2000` | `1#2000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020058` · JP 特性 · internal 焰翎

Reduces this Kibo's DEF and increases DMG dealt by its Kibo Special Skill.

> Reduces own DEF by 10% and increases DMG dealt by own Kibo Special Skill by 20%.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200582` **ChangeProperty** — 焰翎龙-被动 (防御力降低10%) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0\|7#10000` |

- `510200583` **ChangeProperty** — 焰翎龙-被动 (技能伤害提升) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0\|7#10000` |
