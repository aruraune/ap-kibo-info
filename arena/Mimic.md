# Mimic — Kibo Arena

JP ミミック · id `500602` · element Dark · tier 3 · race Fantasy, Elemental · role Support

[← Mimic](../kibo/Mimic.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Gloomy Mist — Arena Special Skill

id `50060204` · JP 仄暗い霧 · internal 幽幽雾气 · element Dark

Breathes mist ahead. Enemies inside take continuous Dark DMG and increased Dark DMG Taken, and are inflicted with "Slow". "Slow": Reduces the target's Movement Speed.

> Continuously breathes mist forward, dealing up to 164% of ATK as Dark DMG to enemies inside and increasing the Dark DMG they take by 20%. Also inflicts "Slow" for 10s. When the mist clears, deals Dark DMG equal to 357% of ATK to enemies still inside. "Slow": Reduces the bearer's Movement Speed by 20%.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500602021` **Damage** — 雾气-伤害 (45.4%，一共五次，共227) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*8200)/10000` | `1#8200\|2#0\|7#10000` |

- `500602023` **Damage** — 【擂台】雾气-爆发伤害 (143%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(35700*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35700\|2#0\|7#10000` |

- `500602034` **ChangeProperty** — 【擂台】宝箱怪 雾气 降暗抗 · combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `-2000/10000` | `1#-2000\|2#0\|7#10000` |

## Trait — Arena Trait

id `510200602` · JP 特性 · internal 宝藏

While on-field, increases the DEF of allied Kibo on the field. When near death, restores Energy to allied Kibo.

> While on-field, increases DEF of on-field allied Kibo by 15%. When near defeat, restores 100 Energy to allied Kibo.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510468029` **ChangeProperty** — 【擂台】宝箱怪-范围内友方防御力增加 (10%) · combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 1 s | `1500/10000` | `1#1500\|2#0\|7#10000` |

- `510602014` **Sp** — 【擂台】宝箱怪-死亡回能 (立即加200点能量) · combineType Cover, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#100\|2#0\|7#10000` |
