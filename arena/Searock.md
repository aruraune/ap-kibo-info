# Searock — Kibo Arena

JP シーロック · id `500098` · element Water Attribute · tier 5 · race Fantasy, Elemental · role Support

[← Searock](../kibo/Searock.md) · [arena index](README.md)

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

## Stream Attack — Arena Special Skill

id `50009805` · JP ストリームアタック · internal 水波奔涌 · element Water Attribute

Attacks enemies for Water DMG and inflicts Taunt.

> Charges forward, dealing up to 267% of ATK as Water DMG to enemies hit. Taunts enemies in the area for 6s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500098009` **Damage** — 【擂台】专属1-岩流旋风-伤害 (103.33%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*26700)/10000` | `1#26700\|2#0\|7#10000` |

- `500098010` **Control** — 【擂台】水岩卫嘲讽 (6s) · combineType Cover, elementType ControlElement
  - duration ms: formula 5 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | 6 s |  | `1#6000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020098` · JP 特性 · internal 水岩

When dealing DMG while "Soaked", consumes "Soaked" to shield allied Kibo on the field. When taking DMG, applies "Soaked" to nearby allied Kibo. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

> When dealing DMG while "Soaked" is active, consumes "Soaked" to grant on-field allied Kibo a shield equal to 10% of this Kibo's Max HP for 10s. Can trigger up to 1 time every 5s. When taking DMG, grants "Soaked" to nearby allied Kibo. Can trigger up to 1 time every 8s. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200985` **Shield** — 【正式】护盾 (5%护盾) · combineType Coexist, combineNumber 1, elementType ShieldElement
  - duration ms: formula 12 `B`
  - baseIntParams[0]: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | baseIntParams[0] | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `(self.MAXHP[0]*1000)/10000` | `1#1000\|2#10000\|7#10000` |
