# Grinmask — Kibo Arena

JP 笑般若 · id `500319` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role Attack

[← Grinmask](../kibo/Grinmask.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Will-o'-the-Wisp Breath — Arena Special Skill

id `50031904` · JP 鬼火の息 · internal 【擂台】专属1 · element Dark

Releases a burst of power that deals Dark DMG to nearby enemies and increases the Dark DMG they take.

> Detonates energy around self and breathes flames ahead, dealing up to 257% of ATK as Dark DMG. Enemies hit take 20% more Dark DMG for 16s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500319009` **Damage** — 【擂台】笑般若火焰吐息-基础伤害 (35%-暗属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(6800*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#6800\|2#0\|7#10000` |

- `500319010` **Damage** — 【擂台】笑般若火圈 爆第一下 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(12100*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#12100\|2#0\|7#10000` |

- `500319011` **ChangeProperty** — 【擂台】抗性-暗属性抗性增加-20% · maxCount 999, combineType Cover, combineNumber 1, frequency 1, attributeID DARK_DEFENSE, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `-2000/10000` | `1#-2000\|2#0\|7#10000` |

## Trait — Arena Trait

id `510200639` · JP 特性 · internal 薄金鬼特性

When an attack hits an enemy, has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> On hit, has a 30% chance to inflict 1 stack of "Corrosion" on enemies. While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).
