# Billiver — Kibo Arena

JP ビリバー · id `500261` · element Water Attribute · tier 5 · race Unique, Beast · role One Hit

[← Billiver](../kibo/Billiver.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Water Strike — Arena Special Skill

id `50026105` · JP 水の一撃 · internal 狸仔击 · element Water Attribute

Deals Water DMG to enemies multiple times.

> Attacks enemies ahead repeatedly, dealing up to 552% of ATK as Water DMG.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500261029` **Damage** — 【擂台】贝弗大师-专属2-奔流连击-前两击 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12000)/10000` | `1#12000\|2#0\|7#10000` |

- `500261030` **Damage** — 【擂台】贝弗大师-专属2-奔流连击-砸地攻击伤害 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*15500)/10000` | `1#15500\|2#0\|7#10000` |

- `500261031` **Damage** — 【擂台】贝弗大师-专属2-奔流连击最后一击伤害 · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*15700)/10000` | `1#15700\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020263` · JP 特性 · internal 涟漪

When dealing DMG while "Soaked" is active, consumes "Soaked" and creates 1 ring of water at its location, dealing Water DMG to enemies and healing allied Kibo. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

> When dealing DMG while "Soaked", consumes "Soaked" to create 1 expanding ring of water at its location. It deals Water DMG equal to 120% of ATK to enemies hit and restores HP to allied Kibo equal to 60% of this Kibo's ATK. Healing is 2 times as effective on itself. This effect can trigger up to 1 time every 4s. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510202632` **Damage** — 【擂台】河狸大师-涟漪水环-伤害 (216%伤害) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*12000)/10000` | `1#12000\|2#0\|7#10000` |

- `510202633` **Damage** — 【擂台】河狸大师-涟漪水环-治疗 (39%攻击力) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*6000)/10000` | `1#6000\|2#0\|7#10000` |
