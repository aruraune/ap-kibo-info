# Schnelf — Kibo Arena

JP シュネルフ · id `500001` · element Wind · tier 3 · race Unique, Beast · role Attack

[← Schnelf](../kibo/Schnelf.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Swiftwind Blade — Arena Special Skill

id `50000114` · JP 瞬風の刃 · internal 迅风刃 · element Wind

Fires 3 Spiral Wind Blades that repeatedly attack the same enemy, dealing Wind DMG.

> Swings its tail to fire 3 Spiral Wind Blades that repeatedly hit the same enemy. Each 1 blade deals Wind DMG equal to 53% of ATK every 0.5s for 3s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500001038` **Damage** — 【擂台】迅狼-专属2-狼之风刃 (伤害基板) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(5300*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5300\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020001` · JP 特性 · internal 狼群

After an allied Kibo uses a Kibo Special Skill, this Kibo's next Kibo Special Skill fires 1 additional Spiral Wind Blade, dealing Wind DMG to enemies.

> When an allied Kibo uses a Kibo Special Skill, this Kibo fires 1 additional Spiral Wind Blade the next time it uses a Kibo Special Skill. Stacks up to 3 times. The count resets when this Kibo uses its Special Skill. Each blade deals Wind DMG equal to 30% of ATK every 0.5s for 3s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200014` **Damage** — 【擂台】迅狼-狼群-风刃伤害 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(3000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3000\|2#0\|7#10000` |
