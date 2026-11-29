# Firel — Kibo Arena

JP ファイエル · id `500006` · element Fire Attribute · tier 1 · race Fantasy, Elemental · role Support

[← Firel](../kibo/Firel.md) · [arena index](README.md)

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

## Fire Spirit's Flame Ring — Arena Special Skill

id `50000605` · JP 火霊の炎環 · internal 灵偶火环 · element Fire Attribute

Creates a ring of fire around self to deal Fire DMG to enemies, then changes the weather to "Scorching Sun". "Scorching Sun": All on-field Fire Kibo deal more Fire DMG. Kibo of other elements take continuous Fire DMG.

> Creates a ring of flame, dealing Fire DMG equal to 100% of ATK to nearby enemies. Then resonates with a Star Vessel to change the weather to "Scorching Sun" for 30s. "Scorching Sun": All Fire Kibo on the field deal 30% more Fire DMG. All other Kibo on the field take Fire DMG equal to 1% of their own Max HP every second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500006076` **Damage** — 【擂台】火灵偶-专属2-热情如火伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(10000*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#10000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020007` · JP 特性 · internal 爆炎

While on-field, increases allied Fire Kibo's Energy Recovery Efficiency. When near death, restores Energy to allied Fire Kibo. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Fire Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Fire Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200072` **ChangeProperty** — 【擂台】焰灵偶-能量充盈-加回能效果 (回能效率提升43%) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 2 s | `2000` | `1#2000\|2#0\|7#10000` |

- `510200075` **Sp** — 【擂台】焰灵偶-能量充盈-死亡回能 (立即加232点能量) · combineType Cover, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#300\|2#0\|7#10000` |
