# Inky & Chalky — Kibo Arena

JP 小黒小白 · id `500557` · element Dark · tier 4 · race Fantasy, Spirit · role Support

[← Inky & Chalky](../kibo/Inky__Chalky.md) · [arena index](README.md)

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

## Evil Spirit Absorption — Arena Special Skill

id `50055704` · JP 悪霊吸収 · internal 恶念汲取 · element Dark

Absorbs evil spirits, dealing Dark DMG multiple times and healing allied Kibo.

> Creates a field and absorbs evil spirits from enemies, dealing Dark DMG equal to 42% of ATK 5 times. Also heals allied Kibo 5 times, restoring HP equal to 25% of this Kibo's ATK per 1 heal.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500557005` **Damage** — 【擂台】小黑小白-默认治疗-特效版 (25%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(2500*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2500\|2#0\|7#10000` |

- `500557006` **Damage** — 【擂台】小黑小白伤害-子弹伤害 · maxCount -1, combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(4200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4200\|2#0\|7#10000` |

## Trait — Arena Trait

id `510200750` · JP 特性 · internal 恶灵转换

While on-field, grants a shield when an allied Kibo at full HP receives healing. While off-field, continuously restores this Kibo's Energy.

> While on-field, when an allied Kibo at full HP receives healing, grants a shield equal to 7% of that Kibo's Max HP. The shield lasts 10s. Can trigger up to 1 time every 5s. While off-field, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510468027` **Shield** — 【擂台】大白大黑-治疗溢出护盾 (3%护盾) · combineType Cover, combineNumber -1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(self.MAXHP[0]*700)/10000` | `1#700\|2#10000\|7#10000` |
