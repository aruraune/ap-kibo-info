# Starmy of the Perishing Light — Kibo Arena

JP 滅びゆく光のスターミィ · id `500753` · element Dark, Fire Attribute · tier 4 · race Unique, Beast · role Support

[← Starmy of the Perishing Light](../kibo/Starmy_of_the_Perishing_Light.md) · [arena index](README.md)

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

## Falling Light — Arena Special Skill

id `50075304` · JP 滅びゆく光 · internal 流光烬灭 · element Dark

Fires a barrage of starlight projectiles, dealing Dark DMG to enemies. Deals additional DMG based on the number of "Corrosion" stacks on the target. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Releases all stored starlight energy and fires starlight shots at enemies, dealing up to 542% of ATK as Dark DMG. If an enemy hit has "Corrosion", deals additional Dark DMG equal to 24% of ATK per 1 stack of "Corrosion". "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown in the Kibo Arena:** 8.833 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500753058` **Damage** — 【擂台】落星猫专属技能伤害（小） (6%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(2500*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2500\|2#0\|7#10000` |

- `500753059` **Damage** — 【擂台】落星猫专属技能伤害（大） (40%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(9200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#9200\|2#0\|7#10000` |

- `500753061` **Damage** — 【擂台】夜喵专属-根据敌人身上【腐蚀】层数额外加伤害（大） (每一层腐蚀，额外加自身10%物理攻击力的伤害) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `500360317/10000` | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2400/10000` | `1#2400\|2#0\|7#500360317\|9#2400` |

- `500753062` **Damage** — 【擂台】夜喵专属-根据敌人身上【腐蚀】层数额外加伤害（小） (每一层腐蚀，额外加自身5%物理攻击力的伤害) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `500360317/10000` | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2400/10000` | `1#2400\|2#0\|7#500360317\|9#2400` |

## Trait — Arena Trait

id `51020753` · JP 特性 · internal 星落

Dealing DMG to an enemy has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Dealing DMG to an enemy has a 30% chance to inflict "Corrosion". While off-field, restores 25 Energy to self every second. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.
