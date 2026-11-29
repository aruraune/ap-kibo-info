# Icel — Kibo Arena

JP アイシエル · id `500115` · element Ice · tier 1 · race Fantasy, Elemental · role Attack

[← Icel](../kibo/Icel.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Ice Spirit Chill — Arena Special Skill

id `50011505` · JP 氷霊の冷気 · internal 冰灵寒气 · element Ice

Creates a field of frost, dealing Ice DMG to enemies and inflicting "Freeze". "Freeze": The target cannot act.

> Creates a frost field, dealing Ice DMG equal to 263% of ATK to enemies and inflicting "Freeze" for 3s. "Freeze": The bearer cannot act.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500115049` **Damage** — 【擂台】冰灵偶-专属2 (70%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(26300*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#26300\|2#0\|7#10000` |

- `500116055` **Control** — 【擂台】冰灵偶-冰冻效果2秒 · combineType Cover, combineNumber 1, elementType ControlElement
  - duration ms: formula 5 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | 2 s |  | `1#2000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020116` · JP 特性 · internal 冰冻身躯

While on-field, increases the Energy Recovery Efficiency of allied Ice Kibo on the field. When near death, restores Energy to allied Ice Kibo. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases Energy Recovery Efficiency of allied Ice Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Ice Kibo. While off-field, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510201164` **ChangeProperty** — 【擂台】霜灵偶-能量充盈-加回能效果 (回能效率提升20%) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 2 s | `2000` | `1#2000\|2#0\|7#10000` |

- `510201166` **Sp** — 【擂台】霜灵偶-能量充盈-死亡回能 (立即加232点能量) · combineType Cover, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#300\|2#0\|7#10000` |
